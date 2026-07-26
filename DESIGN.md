# Technical Design Document: Google `zx` Architecture

## 1. System Architecture Overview

`zx` is structured as a light abstraction layer sitting directly between Node.js script runtimes and the underlying operating system shell.

┌─────────────────────────────────────────────────────────┐
│                      User Script                        │
│          (await $git status, cd(), fetch())             │
└──────────────────────────┬──────────────────────────────┘
│
┌──────────────────────────▼──────────────────────────────┐
│                    zx Global API                        │
│   (Global bindings, Context State, Configuration $)     │
└───────┬──────────────────┬──────────────────┬───────────┘
│                  │                  │
┌───────▼────────┐  ┌──────▼─────────┐  ┌─────▼───────────┐
│ Argument Quote │  │ ProcessPromise │  │ Built-in Utilities│
│   & Escaper    │  │   & Pipeline   │  │ (fetch, cd, etc)│
└───────┬────────┘  └──────┬─────────┘  └─────────────────┘
│                  │
┌───────▼──────────────────▼──────────────────────────────┐
│             Node.js child_process.spawn                 │
└──────────────────────────┬──────────────────────────────┘
│
┌──────────────────────────▼──────────────────────────────┐
│                 Target Shell Environment                │
│             (/bin/bash, sh, powershell.exe)             │
└─────────────────────────────────────────────────────────┘


---

## 2. Core Modules & Subsystems

### 2.1. Template Tag Parser & Argument Escaper (`core.ts` / `quote.ts`)
When a script executes a tagged template literal `$`, `zx` intercepts the string fragments and substitution parameters.

#### Substitution Logic:
1. **String / Number Escaping:** Any primitive parameter interpolated inside `${var}` is passed through a shell quote escaping function (e.g., `shquote` or custom `$.quote`).
2. **Array Expansion:** Arrays passed into template strings are recursively resolved, individual elements are shell-escaped, and joined using space delimiters (`" "`).
3. **Nested Process Promises:** If another `ProcessPromise` (e.g., `const sub = $`echo 1``) or `ProcessOutput` is passed inside `${sub}`, `zx` evaluates or awaits the inner process output prior to outer process execution.

```typescript
// Conceptual Escaping Logic
export function quote(arg: string): string {
  if (/^[a-zA-Z0-9_.-]+$/.test(arg)) return arg;
  return `'` + arg.replace(/'/g, "'\\''") + `'`;
}
```

### 2.2. Process Execution Lifecycle (ProcessPromise & ProcessOutput)

   +$`cmd` Called
   │
   ├── 1. Resolve Interpolated Promises & Escape Variables
   ├── 2. Merge Configuration ($.env, $.cwd, $.shell, $.prefix)
   ├── 3. Log Command Event (if $.verbose or $.log configured)
   ├── 4. Spawn Subprocess (child_process.spawn)
   │      │
   │      ├── Stream Stdout/Stderr ──> Terminal / Buffer
   │      └── Attach Timeout / Signal Listeners
   │
   ├── 5. On Process Exit
   │      │
   │      ├── Exit Code 0 ──> Resolve ProcessOutput Promise
   │      └── Exit Code >0 ─┬─> $.nothrow == true  ──> Resolve ProcessOutput Promise
   │                        └─> $.nothrow == false ──> Reject ProcessOutput Promise

#### ProcessPromise Implementation
ProcessPromise extends the standard JavaScript Promise<ProcessOutput>:

Lazy vs Eager Execution: Execution begins immediately on creation, but standard stream listeners (stdout, stderr) and pipe bindings can be chained prior to the event loop tick.

Piping Mechanism (.pipe()):

.pipe(destination) supports piping process output directly into a writable Node stream, another ProcessPromise, or a destination file path.

Execution Modifiers:

.quiet(): Dynamically sets quiet mode for the specific process instance.

.verbose(): Dynamically forces verbose mode for the specific process instance.

.nothrow(): Suppresses rejection on non-zero exit codes.

.timeout(ms, signal): Configures a setTimeout timer to emit a SIGTERM/SIGKILL to the child process tree if execution exceeds the limit.

#### ProcessOutput Data Class
Extends Error (to allow throwing on rejections) and exposes:

stdout: string: Standard output stream buffer.

stderr: string: Standard error stream buffer.

exitCode: number | null: Process exit status code.

signal: NodeJS.Signals | null: Termination signal.

Methods: toString() returns stdout/stderr combined; valueOf() returns trimmed text.

### 2.3. Global State & Context Management

The global $ function acts as both the command generator and the context storage engine.

```TypeScript
export interface ShellConfig {
  shell: string;
  prefix: string;
  postfix: string;
  cwd: string;
  env: Record<string, string>;
  verbose: boolean;
  quiet: boolean;
  nothrow: boolean;
  timeout?: number;
  timeoutSignal?: string;
  preferLocal: boolean | string | string[];
  spawn: typeof spawn;
  spawnSync: typeof spawnSync;
  log: LogFunction;
  kill: KillFunction;
}
```

#### Scope Isolation:

To prevent dynamic state bleed in concurrent asynchronous tasks, zx utilizes AsyncLocalStorage (when available) or functional cloning ($.bind(...) / within(...)) to isolate working directory ($.cwd) or configuration modifications to specific execution blocks.

### 2.4. Logging & Telemetry Architecture ($.log)

zx routes command execution events through a custom logger pipeline:

Log Entry Types: cmd, stdout, stderr, fetch, cd, retry, custom.

Stream Redirection: Outputs to process.stderr by default to preserve standard output stream purity for unix piping.

### 2.5. CLI Engine (bin/zx.js)

#### Bootstrapping Sequence:
Argument Parsing: Evaluates CLI flags (--verbose, --quiet, --shell, --install, -e).

Script Acquisition:

Local File: Loads .mjs, .js, or .ts file path.

Remote File: Fetches script contents via HTTP/HTTPS if arguments match a URL string.

Stdin: Reads standard input stream if no file parameter is passed.

Global Injection: Binds $ and all global utilities (cd, fetch, chalk, etc.) to globalThis.

Execution Sandbox: Runs the script via dynamic ESM import() or Node.js vm module execution.

## 3. Security Architecture: Injection Prevention

A critical security responsibility of zx is preventing accidental shell command injection vulnerabilities when passing user inputs to scripts.

Vulnerability Example (Native Bash):
``` Bash
# Danger in standard Bash
FILENAME="file.txt; rm -rf /"
cat $FILENAME # Executes: cat file.txt; rm -rf /
```

Protection Mechanism in zx:

```JavaScript
// Safe in zx
const filename = "file.txt; rm -rf /"
await $`cat ${filename}`
// Executed shell command string:
// bash -c "set -euo pipefail; cat 'file.txt; rm -rf /'"
```

The interpolation parser treats all ${...} values as explicit data arguments rather than raw executable shell syntax, escaping single quotes, double quotes, subshell triggers ($()), and pipeline separators (|, ;, &).

## 4. Cross-Platform Resolution Strategies

Platform	Default Shell ($.shell)	Default Prefix ($.prefix)	Path Separators
Linux / macOS	which bash or /bin/bash	set -euo pipefail;	POSIX (/)
Windows (Git Bash / WSL)	bash.exe	set -euo pipefail;	POSIX / Windows
Windows (PowerShell)	powershell.exe / pwsh	$ErrorActionPreference='Stop';	Windows (\)

## 5. Performance Considerations
Subprocess Overhead: Spawning native shell processes via child_process.spawn incurs OS-level process creation overhead (~5-10ms per command). For micro-operations, standard JavaScript utilities (fs module calls) are encouraged over spawning subshells ($ls``).

Buffer Management: Standard output/error capture buffers process output in memory. For commands producing large data streams (e.g., gigabyte log dumps), users are routed to use direct stream piping ($.pipe()) to avoid Node.js buffer memory exhaustion.
