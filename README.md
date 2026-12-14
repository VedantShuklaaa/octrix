# octrix

A single-binary Rust CLI that turns a vague request ("create a dashboard app for my shop") into working, verified code. It uses one model, asks a few clarifying questions, generates code, and checks it by running it in a sandbox.

Design goals: low memory use, deterministic control flow, and no trust in the model's claim that its code works.

## v1 scope

1. **Intake.** One model turns the request into a structured brief by asking 3-5 questions.
2. **Verify loop.** The agent generates code, runs checks, feeds real errors back, and retries until the checks pass or a limit is hit.
3. **Sandbox.** All generated code is built and run inside a restricted environment, never directly on the host.

Not in v1: multiple models or teams, routing, parallel agents, git worktrees, benchmarking, a separate `/plan` mode. The trait boundaries below leave room for them.

## Flow

```
request
  -> intake (extract brief, find gaps)
  -> 3-5 questions (one round)
  -> brief.json (user approves)
  -> file manifest (user approves)
  -> per-task generation (write_file / run_command tool calls)
  -> sandbox checks (build, test, lint)
  -> fix loop (trimmed errors back to model)
  -> diff preview
  -> copy to real project
```

## Who does what

| Model | Rust code |
|---|---|
| Parses the request into brief fields | Decides which fields are blocking |
| Phrases questions and options | Enforces 3-5 questions, one round |
| Writes code via tool calls | Builds prompts from templates |
| Writes fixes from error output | Executes tools, enforces paths and limits |
| | Runs the sandbox, judges pass/fail by exit code |

The model extracts facts and writes code. It does not rewrite its own prompts or decide whether code is correct.

## 1. Intake

**Brief schema** (fields are filled or null): purpose, users, core features, data entities, auth, platform/stack, integrations, scale, design, deploy target.

**Steps**

1. Read the existing project (`Cargo.toml`, `package.json`, file tree) so nothing visible is asked.
2. One model call fills the brief as JSON.
3. Plain Rust classifies each null field as `blocking`, `defaultable` or `optional`.
4. Ask **at least 3 and at most 5** multiple-choice questions, each with a recommended default and a "you decide" option. One round only.
5. Unanswered and defaultable fields become a visible **assumptions list**.
6. Save `brief.json` plus a readable view. The user approves. Every later call receives the brief, never the raw chat.

**Archetypes.** Templates for common projects (dashboard, CRUD app, REST API, CLI tool, landing page) define default stacks and question sets. The model only picks the archetype and fills in details.

## 2. Prompt compilation

Prompts are versioned template files in `prompts/`. Rust assembles each task prompt in this order:

1. Role and project conventions (static, first, so the provider can cache it).
2. The brief slice relevant to this task.
3. The task contract: description, acceptance criteria, expected output.
4. Relevant files only, selected via a repo map.
5. Constraints, and prior failure diagnostics on retries.

Token savings come from: a static prefix for caching, task slices instead of full history, trimmed tool output, and terse structured outputs.

## 3. File and folder creation

* The model proposes a **file manifest** (path, purpose, owning task) based on the brief and archetype. The user approves it.
* The model never touches the disk. It emits tool calls; the Rust tool runtime executes them.
* Tools in v1: `write_file(path, content)` and `run_command(cmd)`.
* Path rules: no absolute paths, no `..`, writes only inside the workspace, and paths must be in the manifest (additions are logged and need approval).
* Parent directories are created with `create_dir_all`.
* Work happens in a scratch workspace. The user reviews a diff before anything is copied into the real project.

## 4. Verify loop

Checks are deterministic and chosen by project type, for example:

* Rust: `cargo fmt --check`, `cargo check`, `cargo test`, `cargo clippy`
* TypeScript: `tsc --noEmit`, the project's test and lint scripts

Loop rules:

* Max 3-4 attempts per task.
* Stop if the same error repeats twice.
* Per-task token budget and timeout.
* Feed back only trimmed diagnostics (first N errors with file and line), and drop old retry history.
* Exit code 0 from the checks is the only success signal.

## 5. Sandbox

All commands run through a `Sandbox` trait:

```rust
trait Sandbox {
    async fn run(&self, cmd: Command, policy: &Policy) -> Result<Output>;
}
```

`Policy` holds the writable paths, readable paths, network rules, timeout, memory cap and output cap.

**v1 backend (macOS): Seatbelt**

* Spawn via `sandbox-exec -p '<profile>' <cmd>`, using an SBPL profile that starts from `(deny default)`.
* Read: system dirs, `~/.cargo`, `~/.rustup`, the workspace.
* Write: the workspace, its `target/`, a temp dir.
* Exec: toolchain binaries only.
* Network: denied, except through the allowlist proxy.
* Rust adds the timeout (kill the whole process group), output caps, `setrlimit`, and an RSS poller that kills the child above the memory cap (macOS has no cgroups).
* `sandbox-exec` is deprecated by Apple but still works.

**Network policy.** Dependency installs need the network. Direct access stays blocked; traffic goes through a small local proxy that allows only approved domains (crates.io, npm registry, etc.).

**Later backends**

* Linux: bubblewrap, or native namespaces + Landlock + seccomp. Develop and test in a Linux VM.
* Docker: a fallback for Windows and anyone without a native backend.

**Escape tests (from day one).** Each of these must fail inside the sandbox: read `~/.ssh`, write outside the workspace, open a network socket, fork bomb, allocate 10 GB.

## 6. Provider layer

* `Provider` trait with one implementation: DeepSeek (OpenAI-compatible API), through a plain HTTP client or Rig wrapped behind the trait.
* Streaming responses, structured JSON output for the brief and manifest, and token usage recorded per call.
* A cost and token meter is shown in the CLI.

## 7. CLI

* Inline terminal UI (no alternate screen), so scrollback works.
* A status line (model, tokens, cost), streamed output, question prompts, and approval prompts.
* Commands: `octrix` (start), `/resume`, `/cost`.
* Ctrl-C cancels the current task cleanly and leaves the workspace consistent.
* Session state is persisted so interrupted runs can resume.

## 8. Memory and performance goals

* Stream everything; never buffer whole responses or outputs.
* Cap tool output before it enters history.
* Few dependencies; consider tokio's `current_thread` runtime.
* Release profile: `opt-level = "s"` or `3`, `lto = true`, `codegen-units = 1`, `strip = true`, `panic = "abort"`.
* Measure peak RSS in CI (`/usr/bin/time -l` on macOS) and treat regressions as bugs.
* Note: the sandboxed build (`cargo build`, `npm install`) will use more memory than the agent itself.

## 9. Suggested layout

```
src/
  main.rs
  cli/          # prompts, status line, approvals
  intake/       # brief schema, gap detection, questions
  prompts/      # template loader and compiler (templates in /prompts)
  provider/     # Provider trait + DeepSeek impl
  tools/        # write_file, run_command, path guard
  sandbox/      # Sandbox trait, seatbelt, policy, net proxy
  verify/       # check runners, error trimming, loop control
  state/        # session + brief persistence
prompts/        # versioned template files
archetypes/     # per-project-type defaults and question sets
```

## 10. Build order

1. `Provider` trait + DeepSeek call with streaming.
2. Brief schema, gap detection, question flow, `brief.json`.
3. Prompt compiler and templates.
4. Tool runtime with path guard.
5. Seatbelt sandbox + escape tests.
6. Verify loop with limits.
7. Diff preview and copy-out.
8. Session persistence and resume.
9. Domain-allowlist proxy.

## 11. Later (not v1)

Multiple models and engineering teams, capability-based routing, DAG scheduler with parallel tasks, git-worktree isolation, Linux and Docker backends, benchmarking and per-model metrics, a separate planning mode.

## 12. Open decisions

* Rig vs plain HTTP for the provider layer.
* Which archetypes ship first.
* How the host toolchain is exposed inside the sandbox (bind `~/.cargo` and `~/.rustup` read-only is the simplest).
* Session storage format (JSON files vs SQLite).
