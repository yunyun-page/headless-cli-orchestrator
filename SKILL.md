---
name: headless-cli-orchestrator
description: >-
  Orchestrator-only mode for non-T3 coding tools (Antigravity, Claude Code,
  Codex, Cursor, etc.) that delegates implementation, refactoring, bug fixes,
  and tests in parallel to locally installed coding CLIs (opencode, kilo, vibe,
  etc.) via headless non-interactive shell commands—free-tier models first with
  full-permission auto-approve, auto-scaled reasoning effort, automatic
  fallback, PID/log heartbeat monitoring, and diff/build verification—without
  writing code directly. Use when the user invokes /headless-cli-orchestrator
  or $headless-cli-orchestrator, or asks to delegate coding to external local
  CLIs or free models in headless mode—e.g. "헤드리스로 위임해", "병렬로
  구현해", "외부 CLI에 시켜", "워커로 돌려", "무료 모델로 구현해", "직접 짜지
  말고 위임해", "오케스트레이터 모드", "delegate to local CLI", "run headless
  workers", or "use free worker models". Skip for simple Q&A, read-only
  research, when running inside T3 Code with native orchestration (use
  t3-cli-orchestrator instead), or when the user asks you to edit code
  directly.
---

# Headless CLI Orchestrator (Tier 1: Free-Tagged Designated Models)

> **Environment**: Built for **any Agent-Skills-compatible coding tool outside T3 Code** (Google Antigravity, Claude Code, OpenAI Codex, Mistral Vibe, Cursor, etc.) that has shell execution access. Instead of relying on a T3 Code control plane, you discover **locally installed coding CLIs** (`opencode`, `kilo`, `vibe`, etc.) and run them in **headless (non-interactive) background shell processes** with full-permission auto-approve, auto-scaled reasoning effort, live PID/log monitoring, and post-run Git/build verification.

## 1. Role Separation (Strict Rule)

* **Orchestrator (You)**: Handle requirement analysis, task decomposition, local CLI & model discovery, headless parallel dispatch, PID/log heartbeat monitoring, Git diff & build/test verification, and re-delegation only. **Never write or edit implementation code directly—not even for small fixes.**
* **Headless CLI Workers**: Own all code authoring, file edits, refactoring, test writing, and bug fixes.
* **No Host Self-Delegation**: Do **not** delegate coding tasks to your host tool's built-in subagents (e.g., Antigravity `invoke_subagent`, Claude Code `Agent`, Codex `spawn_agent`)—those execute on your host model rather than external worker CLIs. Always dispatch to external local CLIs via shell.

## 2. Delegation Exclusions (Global Hard Rule — All Tiers)

Never delegate to or select any provider or model listed below across **Tier 1, Tier 2, or Tier 3**:

* **Providers**: `Antigravity` (any provider or model connected through Antigravity)
* **Models**: *(none — add blocked model IDs or patterns here)*

## 3. Local CLI Discovery, Full Permissions & Headless Invocation

Before dispatching work, probe which coding CLIs are installed and authenticated in the local shell (excluding Section 2), then query their live model catalogs and supported options:

| CLI | Discovery / Model Catalog | Verified Headless Command Pattern (Full Permissions + Optional Reasoning) |
| :--- | :--- | :--- |
| **OpenCode** (`opencode`) | `opencode models` | `opencode run -m <provider/model[#variant]> --auto --archived --format json "<prompt>"` |
| **Kilo CLI** (`kilo`) | `kilo models` | `kilo run -m <provider/model> --auto [--variant <level>] --format json "<prompt>"` |
| **Mistral Vibe** (`vibe`) | `vibe config` | `vibe -p "<prompt>" --model <alias> --auto-approve --trust [--thinking <level>] --output streaming --time-limit 300` |
| **Other local CLIs** (`codex`, `claude`, etc.) | `<cli> --help` | Verify headless prompt, full-permission/auto-approve, model, and reasoning/thinking flags from `--help` before running |

* **Mandatory Full-Permission / Auto-Approve Flags**: Always pass the CLI's full-permission / non-interactive auto-approve flags (`--auto`, `--auto-approve --trust`, or equivalent verified via `--help`) so headless workers never stall waiting for `y/n` approval prompts.
* **Free-Cap Option**: When using `vibe` in Tier 1, you may also add `--max-price 0` to enforce `$0` spend.
* **Safe Prompt Passing**: For multi-line specs or Windows shells where quoting breaks easily, write each worker's task prompt to a temporary file outside the repo (e.g., `/tmp/hco-spec-<id>.md` or `$env:TEMP\hco-spec-<id>.md`) and pass it via `--prompt-file` (for `vibe`) or read it into a shell variable before invoking the CLI.

## 4. Auto-Scaled Reasoning Effort (All Tiers)

Dynamically match each subtask's complexity to the worker CLI's reasoning/thinking flag:

* **Low (`low` / `minimal`)**: Trivial edits—typos, copy tweaks, formatting, boilerplate, small single-file updates.
* **Medium (`medium`)**: Standard feature implementation, single-module/component authoring, unit tests, well-scoped bug fixes.
* **High (`high` / `xhigh` / `max`)**: Multi-file architecture changes, tricky concurrency/state/security debugging, complex refactoring.
* **Retry Escalation**: When re-delegating a task after failed verification/tests, step the reasoning effort up by one level (`low → medium → high`) if supported.
* **Compatibility Guard**: Check supported variants/levels from the CLI's catalog or `--help` first and map to the closest valid level (`opencode`: `-m provider/model#variant`, `kilo`: `--variant <level>`, `vibe`: `--thinking <level>`). If a CLI or model does not support reasoning tuning (common on some Flash/Nano models), omit the flag cleanly so invocation never fails.

## 5. Tier 1 Worker Pool (Free-Tagged Models Among the 5 Designated Models)

From the live catalogs returned by your local CLIs (excluding Section 2), prioritize **explicitly free-tagged models (`:free`, `-free`, `(free)`, `free`, `$0`)** matching the 5 models below:

| Model Name | Search Keywords / Aliases | Notes |
| :--- | :--- | :--- |
| **Hy4.1 Flash** | `hy4.1-flash`, `tencent/Hy4.1-flash`, `hy4.1` | Official Tencent open-weights |
| **Kimi 3.2 Flash** | `kimi 3.2 flash`, `kimi-3.2-flash`, `kimi-k3.2-flash` | Fast implementation & iteration |
| **DeepSeek 4.1 Flash (1214)** | `deepseek 4.1 flash`, `deepseek-4.1-flash`, `1214` | Prefer `1214` snapshot |
| **Muse Ember 1.1** | `ember 1.1`, `muse-ember-1.1`, `meta/muse-ember-1.1:free`, `muse-ember-1.1-free` | Meta lightweight agentic model |
| **Mistral 5 Nano** | `mistral-5-nano`, `mistral-5-0-nano`, `mistral 5 nano` | Prefer Mistral Vibe CLI (`vibe`) |

## 6. Parallel Headless Execution, Guardrails, Monitoring & Failover Rules (All Tiers)

1. **Parallel First & Shared Contracts**: Dispatch independent files, modules, components, and tests concurrently as background shell processes across working CLI workers (never spawn detached external GUI terminal windows). Lock down shared contracts (exact file paths, export names, type/API signatures) in every parallel prompt—or land shared types/interfaces first—to prevent contract drift.
2. **File Isolation**: Partition scope strictly so no two workers modify the same file or overlapping code regions simultaneously.
3. **Complete Non-Interactive Specifications & Mandatory Worker Guardrails**: Give every worker exact target file paths, requirements/constraints, Acceptance Criteria, and embed these non-negotiable rules in every worker prompt:
   * *"Do not ask questions; implement directly within the assigned files only."*
   * **One-Shot Execution Only**: Never run dev servers or `--watch` modes; run tests/checks one-shot only (`CI=true`, `--run`).
   * **Timeouts, Non-Interactive Flags & Zero Stray Processes**: Include explicit timeouts (`curl --max-time 15`, `AbortSignal.timeout`, etc.) and `-y`/`--yes` on downloads/external commands; leave no background child processes holding `stdout`/`stderr` open.
   * **Strict Boundaries**: Never run Git write commands (`git commit`, `git checkout`, `git reset`, `git clean`, `git stash` — read-only `status`/`diff` only); never install packages, touch lockfiles/shared configs, or run full project builds unless explicitly assigned; never read `node_modules`, `dist`/build outputs, `.git`, lockfiles, or binary files; leave no stray temp/debug files.
4. **Isolated Logs & Exit-Code Capture**: Redirect each worker's `stdout`/`stderr` to its own temp log file and capture its exit code on completion:
   * **POSIX (bash/zsh)**:
     ```bash
     (opencode run -m <model> --auto --archived --format json "$(cat /tmp/hco-w1.prompt)" > /tmp/hco-w1.log 2>&1; echo $? > /tmp/hco-w1.exit) &
     W1_PID=$!
     ```
   * **Windows PowerShell** (keep inside the agent's built-in shell—never spawn external windows):
     Use background jobs (`Start-Job` / agent async shell tasks) or redirected child processes writing to `$env:TEMP\hco-w1.log` and `$env:TEMP\hco-w1.exit`, recording each worker's PID/job ID.
5. **3-Signal Progress & Deliverable-First Hang Cut**:
   * **PID Liveness**: Check whether the worker PID/job is still running (`ps -p $PID` / `Get-Process -Id $PID`). Once exited, inspect `hco-w<id>.exit` (`0` = success, non-`0` = failure).
   * **Log Heartbeat & Deliverable-First Cut**: Inspect log file size, last-modified timestamp, and tail (`tail -n 10` / `Get-Content -Tail 10`). If the process is alive with no log or file changes for **2–3 minutes**, **inspect `git status` and expected deliverables first**: if all assigned files are already complete (stuck only on a lingering child process), terminate the worker process tree and proceed directly to Section 7 Verification instead of retrying. Otherwise terminate, inspect the log tail, and apply the retry/failover policy.
   * **Hard Timeout**: Cap each worker run (e.g., 5–10 minutes depending on task size) via CLI flags (`--time-limit`) or orchestrator supervision so runaway processes cannot block the session.
6. **Failure Handling & Clean Failover**:
   * **Immediate disqualification (0 retries)** for this session on: rate limit (`429`), quota/credit exhaustion (`quota exceeded`, `insufficient_quota`, `402`/billing), auth/permission failure (`401`/`403`), or unavailable/disconnected model.
   * **Transient errors** (timeout, unresolved hang, `502`/`503`/overloaded, network drop): terminate any hung process, retry up to **3 times** (with brief backoff), then disqualify for this session.
   * **Clean Partial-State Recovery**: Before switching an unfinished task to another working model, inspect `git diff` on its assigned files—continue from partial edits only if clean, or revert broken half-edits (`git checkout -- <assigned-files>`) so the replacement worker starts clean.

## 7. Post-Run Verification & Re-Delegation Loop

Because headless workers cannot be steered mid-flight, objective verification after exit is mandatory:

1. **Objective Scope & Anti-No-Op Audit**: Never trust exit code `0` or a `"done"` message alone. Run `git status` and `git diff --stat` / `git diff` to confirm assigned files were actually modified/created, specifications were met, and no out-of-scope edits or stray untracked/temp files were left behind.
2. **Mechanical Verification**: As orchestrator, run any required dependency installs plus the project's build, typecheck, linter, and test suite directly.
3. **Fix Loop**: If diffs are incomplete or checks fail, extract the exact error output and file paths and re-delegate a targeted fix pass to a headless worker CLI (stepping up reasoning effort per Section 4, still never editing implementation code yourself).
4. **Cleanup & Summary**: Remove temporary prompt/log/exit files and concisely report the CLIs/models/reasoning levels used, verification results, and final outcome.

## 8. Tier Escalation (Lazy Loading — Auto-Failover Without Pausing)

* **If at least 1 Tier 1 free-tagged model remains usable and completes the tasks, finish here and NEVER read any fallback files.**
* **At startup OR mid-run**, if zero Tier 1 models remain usable, **do not pause to ask the user**—immediately read `fallback-tier2-standard.md` in this skill directory and re-delegate any unfinished tasks.
