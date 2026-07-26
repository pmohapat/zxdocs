# Product Requirements Document (PRD): Google `zx`

## 1. Executive Summary
`zx` is a tool and library designed to eliminate the friction of writing shell scripts in JavaScript/TypeScript. While traditional Bash scripts are ideal for simple terminal commands, they lack readability, strong data structures, and cross-platform reliability when scaling. Standard Node.js, while powerful, requires verbose boilerplate (`child_process`, manual argument escaping, streams handling, and multi-file imports) to execute basic terminal commands.

`zx` bridges this gap by providing a lightweight wrapper around Node.js `child_process` with automatically escaped template literals, built-in CLI options, and a pre-packaged suite of utilities.

---

## 2. Target Audience & User Personas
* **DevOps Engineers & SREs:** Need to write maintainable CI/CD pipelines, deployment automations, and infrastructure glue code without falling into Bash escaping traps.
* **Full-Stack & Backend JavaScript/TypeScript Engineers:** Prefer using familiar JS syntax, async/await, npm packages, and standard JSON manipulation over complex shell utilities like `awk` or `jq`.
* **CLI Utility Developers:** Seek a zero-config scripting engine that works out of the box across macOS, Linux, and Windows.

---

## 3. Goals & Non-Goals

### Goals
1. **Developer Ergonomics:** Allow running shell commands directly inside JavaScript/TypeScript using standard tagged template literals (`$`).
2. **Built-in Command Injection Safety:** Automatically escape and quote all interpolated variables in command execution by default.
3. **Batteries-Included Scripting Environment:** Provide pre-bound globals for common tasks (`cd`, `fetch`, `sleep`, `retry`, `spinner`, `echo`, `fs`, `chalk`, `glob`, `yaml`) without extra import overhead.
4. **Cross-Platform Consistency:** Support execution on Linux, macOS, and Windows (via Bash, PowerShell, or WSL).
5. **Flexible Execution Engine:** Support file execution (`.mjs`, `.js`, `.ts`), inline strings (`zx -e`), remote HTTP scripts, and standard input piping.

### Non-Goals
* Re-implementing a new shell (e.g., replacing Bash or Zsh).
* Serving as a replacement for full-fledged build systems (like Bazel or Webpack).
* Implementing custom JS runtimes (relies on Node.js, Bun, or Deno).

---

## 4. Key Functional Requirements

### 4.1. Core Command Execution Engine (`$`)
* **Tagged Template Literal Interface:** The global `$` function must accept template literals to execute commands (e.g., `await $`ls -la``).
* **Automatic Escaping:** Interpolated strings, numbers, and arrays passed into `$` must be safely shell-escaped to prevent command injection.
* **Array Argument Concatenation:** Arrays passed to template literals must expand into space-separated, individually escaped arguments.
* **Promise & Process Chaining:** `$` calls must return a `ProcessPromise` object supporting standard `.then()`, `.catch()`, `.pipe()`, `.kill()`, `.timeout()`, and `.quiet()` modifiers.
* **Synchronous Execution:** Support synchronous process execution via `$.sync`.

### 4.2. Output & Error Handling
* **Process Output Capture:** Returning objects (`ProcessOutput`) must contain `stdout`, `stderr`, `exitCode`, and `signal`.
* **Implicit Output Formatting:** Calling `.toString()` or string interpolating a `ProcessOutput` object must yield combined `stdout` and `stderr` with trimmed trailing whitespace.
* **Non-Zero Exit Handling:** Non-zero exit codes must throw a rejected `ProcessOutput` promise by default, unless silenced via `$.nothrow` or `.nothrow()`.

### 4.3. Standard Global Utilities
The following tools must be globally accessible or importable from `zx`:
* `cd(path)`: Changes the current working directory for subsequent process calls and `process.cwd()`.
* `fetch(url, init)`: Built-in HTTP client wrapper.
* `question(prompt, options)`: Interactively prompts for user input via terminal standard input.
* `sleep(duration)`: Promisified timer accepting milliseconds or time string representations.
* `retry(count, delay, callback)`: Automatic retry mechanism for flaky async commands.
* `spinner(title, callback)`: Displays terminal loading indicators during long-running tasks.
* `stdin()`: Reads full contents from standard input into a promise.
* `which(command)`: Locates the binary path of an executable in the current system `PATH`.

### 4.4. Bundled Third-Party Ecosystem
To minimize boilerplate, `zx` must bundle and expose common ecosystem packages globally or via modular imports:
* `chalk`: Terminal string styling and color formatting.
* `fs`: Extended file system operations (`fs-extra` or native node `fs/promises`).
* `glob` / `globby`: File path globbing utilities.
* `yaml`: Parsing and stringifying YAML documents.
* `argv` / `minimist`: Command-line argument parsing.

### 4.5. CLI Driver (`zx`)
The executable command-line interface must support:
1. **Direct Script Execution:** `zx script.mjs` or executable files with `#!/usr/bin/env zx`.
2. **TypeScript Runtime Invocation:** Automatic or pluggable execution of `.ts` files via loaders like `tsx` or `ts-node`.
3. **Inline Script Evaluation:** `zx -e 'await $`ls -la`'`.
4. **Remote Script Execution:** Executing scripts directly over HTTP/HTTPS URLs (e.g., `zx https://example.com/script.mjs`).
5. **Stdin Script Execution:** Piping scripts into `zx` via standard input (`cat script.js | zx`).
6. **Package Auto-Installation:** `--install` flag to detect and auto-install missing npm packages referenced in the script.

### 4.6. Runtime Configuration Settings
The `$` function double-functions as a global configuration store with configurable overrides:
* `$.shell`: Path to the default shell executable (defaults to `which bash` or platform equivalent).
* `$.prefix`: Command string prepended to all shell invocations (default: `set -euo pipefail;`).
* `$.postfix`: Command string appended to shell invocations (e.g., for PowerShell).
* `$.verbose`: Boolean/function controlling execution logging to standard error.
* `$.quiet`: Boolean flag to suppress command output logging.
* `$.cwd`: Explicit working directory setting for child processes.
* `$.env`: Custom environment variable key-value pairs (defaults to `process.env`).
* `$.timeout` / `$.timeoutSignal`: Execution timeout limits and signal specifications.
* `$.preferLocal`: Option to prioritize `node_modules/.bin` executables over global system `PATH`.

---

## 5. Non-Functional Requirements
* **Performance Overhead:** Less than 15ms startup latency introduced over native Node.js process spawning.
* **Security:** Guaranteed escaping of interpolated parameters to prevent shell injection vulnerabilities.
* **Environment Compatibility:**
  * Operating Systems: Linux, macOS, Windows (native PowerShell / Git Bash / WSL).
  * JS Runtimes: Node.js (>=18), Bun, Deno.
* **Test Coverage:** Maintain >= 98% unit and integration test coverage across all supported platforms.
