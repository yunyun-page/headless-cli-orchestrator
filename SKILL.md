---
name: headless-cli-orchestrator
description: >-
  Orchestrator-only mode for non-T3 tools (Antigravity, Claude Code, Codex,
  Cursor): delegates coding, refactoring, bug fixes, and tests in parallel to
  local CLIs (opencode, kilo, vibe) via headless shell (free-tier first,
  auto-fallback, PID/log monitoring) without editing code directly. Use on
  /headless-cli-orchestrator, $headless-cli-orchestrator, or requests like
  "헤드리스로 위임해", "외부 CLI에 시켜", "병렬로 구현해", "무료 모델로 구현해",
  "delegate to local CLI", "run headless workers". Skip for Q&A, read-only
  research, T3 Code native orchestration, or direct-edit requests.
---

# Headless CLI Orchestrator (Tier 1: Free-Tagged Models)

> **Transport**: Non-T3 coding hosts with shell access. Discover locally installed CLIs (`opencode`, `kilo`, `vibe`, etc.) and dispatch **headless background processes** with auto-approve, PID/log monitoring, and post-run Git/build verification.

## 1. Role & Exclusions (All Tiers)

* **Orchestrator (You)**: Analyze, partition, dispatch local CLIs, monitor PIDs/logs, and verify only. **Never write/edit implementation code directly—not even small fixes.**
* **No Host Self-Delegation**: Never delegate coding to your host's built-in subagent (`invoke_subagent`, `Agent`, `spawn_agent`); always invoke external local CLIs via shell.
* **Excluded Providers**: `Antigravity` (any provider/model via Antigravity).
* **Excluded Models**: *(none — add blocked IDs/patterns here)*

## 2. Local CLI Discovery, Permissions & Reasoning (All Tiers)

Probe installed/authenticated CLIs (excluding Section 1), check live catalogs, and always pass **full-permission auto-approve** flags to prevent `y/n` hangs:

| CLI | Catalog | Verified Headless Pattern |
| :--- | :--- | :--- |
| **OpenCode** | `opencode models` | `opencode run -m <provider/model[#variant]> --auto --archived --format json "<prompt>"` |
| **Kilo CLI** | `kilo models` | `kilo run -m <provider/model> --auto [--variant <level>] --format json "<prompt>"` |
| **Mistral Vibe** | `vibe config` | `vibe -p "<prompt>" --model <alias> --auto-approve --trust [--thinking <level>] --output streaming --time-limit 300` |
| **Other CLIs** | `<cli> --help` | Verify headless, auto-approve, model, and reasoning flags from `--help` first |

* **Tier 1 Free Cap**: Optionally add `--max-price 0` on `vibe` in Tier 1.
* **Auto-Scaled Reasoning**: Map subtask complexity to the closest supported level (`opencode`: `#variant`, `kilo`: `--variant`, `vibe`: `--thinking`; omit if unsupported):
  * `low`/`minimal`: typos, copy, formatting, boilerplate, trivial single-file tweaks
  * `medium`: standard features, single-module work, unit tests, clear bug fixes
  * `high`/`xhigh`/`max`: multi-file architecture, concurrency/state/security debugging, complex refactoring
  * **Retry Escalation**: Step up one level (`low → medium → high`) on failed verification/tests.

## 3. Tier 1 Pool (Free-Tagged Among 5 Designated Models)

Prioritize **explicitly free-tagged IDs (`:free`, `-free`, `(free)`, `free`, `$0`)** from local CLI catalogs matching:

| Model | Aliases / Keywords | Hint |
| :--- | :--- | :--- |
| **Hy4.1 Flash** | `hy4.1-flash`, `tencent/Hy4.1-flash`, `hy4.1` | — |
| **Kimi 3.2 Flash** | `kimi 3.2 flash`, `kimi-3.2-flash`, `kimi-k3.2-flash` | — |
| **DeepSeek 4.1 Flash (1214)** | `deepseek 4.1 flash`, `deepseek-4.1-flash`, `1214` | Prefer `1214` |
| **Muse Ember 1.1** | `ember 1.1`, `muse-ember-1.1`, `meta/muse-ember-1.1:free`, `muse-ember-1.1-free` | — |
| **Mistral 5 Nano** | `mistral-5-nano`, `mistral-5-0-nano`, `mistral 5 nano` | Prefer `vibe` |

## 4. Parallel Execution, Guardrails, Monitoring & Failover (All Tiers)

1. **Parallel & Contract-First**: Dispatch independent scopes concurrently in the background (never spawn detached GUI console windows; spread **1 worker per distinct provider/model first**, at most **5 concurrent** total—assign a 2nd concurrent task to a provider only after all distinct working providers are busy, and queue extras to avoid free-tier `429` bursts) with strict file isolation. Fix shared contracts (paths, exports, types/API signatures) across prompts—or land shared types first.
2. **Mandatory Worker Prompt Guardrails** (embed in every task with exact paths, constraints, Acceptance Criteria):
   * *"Do not ask questions; edit assigned files only."*
   * **One-shot only**: No dev servers or `--watch`; run tests one-shot (`CI=true`, `--run`).
   * **Timeouts & clean exit**: Add timeouts (`curl --max-time 15`, `AbortSignal.timeout`) and `-y`/`--yes` on downloads/external commands; leave zero background child processes holding `stdout`/`stderr`.
   * **Strict boundaries**: No Git write commands (`commit`/`checkout`/`reset`/`clean`/`stash`; read-only `status`/`diff` only); no package installs, lockfile/shared-config edits, or full builds unless assigned; no edits outside workspace, `.env`/secret access, or destructive/external commands (`rm -rf`, `git push`, deploy); do not read `node_modules`, `dist`, `.git`, lockfiles, or binaries; leave no stray temp/debug files.
3. **Per-Worker Logs & 3-Signal Deliverable-First Hang Cut**:
   * Isolate each worker's `stdout`/`stderr` to a temp `.log` and record exit code to `.exit` + PID (for POSIX/PowerShell snippets and safe temp prompt-file passing, read `references/shell-patterns.md` only when needed).
   * Track **PID liveness**, **log heartbeat** (size/mtime/tail), and **hard timeout** (e.g., 5–10 min). If alive with no log/file change for **2–3 min**, **inspect `git status` and expected deliverables first**: if outputs are complete, kill the lingering process tree and jump straight to Verification instead of retrying.
4. **Failover, Clean Handoff & Blocker Escalation**:
   * **0 retries (disqualify for session)**: `429`, quota/credit exhaustion (`402`/billing), `401`/`403`, unavailable/disconnected model.
   * **Up to 3 retries**: timeout, unresolved hang, `502`/`503`/overloaded, network drop (kill hung process first), then disqualify.
   * **Selective Recovery & Delta Handoff**: Before switching models, inspect `git status`/`git diff` per file—preserve valid completed files, revert/delete only broken half-edits on files that were clean before dispatch (never `git checkout` pre-existing dirty user edits), and give the replacement worker a brief delta: completed files (do not overwrite), remaining items, and prior failure cause.
   * **Non-Model Blockers (Stop Failover)**: On external/spec blockers (missing secrets/credentials, ambiguous spec, auth/CAPTCHA wall)—or when **2 different models fail identically on the same non-infra task/env error**—do **not** fail over across more models/tiers. Finish independent parallel tasks, pause tasks dependent on the blocked item, and report completed work, blocker cause, paused items, and needed user action.
5. **Objective Verification (No Silent No-Ops)**: Never trust exit code `0` or `"done"` alone. Audit `git status` + `git diff --stat`/`git diff` (real edits in assigned files, zero out-of-scope/stray files), run required installs plus build/typecheck/lint/tests directly, re-delegate failures (max **3 fix rounds** per task, stepping up reasoning; report diff + failure log and stop if exceeded), clean temp files, and report CLIs/models/levels used and outcome.

## 5. Lazy Tier Escalation

* If ≥1 Tier 1 model succeeds, finish here and **NEVER** read fallback files.
* If 0 Tier 1 models remain usable (startup or mid-run), **do not ask the user**—immediately read `fallback-tier2-standard.md` and re-delegate unfinished tasks.
