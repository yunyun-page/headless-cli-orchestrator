# headless-cli-orchestrator

> Orchestrator-only Agent Skill for **non-T3 coding tools** (Antigravity, Claude Code, Codex, Mistral Vibe, Cursor, etc.) — parallel headless local CLI delegation, full-permission execution, auto-scaled reasoning effort, live PID/log monitoring, and 3-tier lazy fallback.

<details open>
<summary><b>🇺🇸 English</b></summary>

## Overview

`headless-cli-orchestrator` lets any Agent-Skills-compatible coding tool outside T3 Code act as a strict orchestrator that delegates implementation, refactoring, tests, and bug fixes in parallel to **locally installed coding CLIs** (`opencode`, `kilo`, `vibe`, etc.) via **headless (non-interactive) background shell processes**—without ever editing code directly or self-delegating to the host's built-in subagent.

> Running inside **T3 Code** with built-in orchestration (`orchestrator_capabilities`, `delegate_task`)? Use [t3-cli-orchestrator](https://github.com/yunyun-page/t3-cli-orchestrator) instead.

## Key Features

- **Strict Role Separation & Anti-Loop Guard**: Host agent handles analysis, task decomposition, CLI dispatch, monitoring, and review only — never writes code directly and never self-delegates to host subagents.
- **Full-Permission Headless Execution**: Enforces verified non-interactive auto-approve flags (`opencode run --auto`, `kilo run --auto`, `vibe -p --auto-approve --trust`) so headless workers never hang on `y/n` prompts.
- **Automatic Reasoning Effort Scaling**: Dynamically matches subtask complexity to `low` / `medium` / `high` using each CLI's native flag (`opencode`: `-m provider/model#variant`, `kilo`: `--variant`, `vibe`: `--thinking`), automatically stepping up by one tier on retry/verification failure, while omitting flags cleanly for models that do not support them.
- **3-Signal Live Progress & Hang Detection**: Per-worker `.log` / `.exit` isolation + PID liveness checks + log heartbeat (size/mtime/tail) to detect and terminate stalled runs after 2–3 minutes of inactivity.
- **Objective Post-Run Verification Loop**: Runs `git status` / `git diff` scope checks plus build, typecheck, lint, and tests; re-delegates only the failure details when fixes are needed.
- **3-Tier Lazy Fallback**:
  1. `SKILL.md` — Free-tagged models (`:free`, `-free`, `$0`, etc.) among the 5 designated models
  2. `fallback-tier2-standard.md` — Standard/untagged IDs for the same 5 designated models
  3. `fallback-tier3-pareto.md` — Pareto-frontier ranking (Intelligence Index vs. Cost per Task) → any remaining working local CLI model

## Cross-Tool Installation & Symlinks

Keep a single source of truth in `~/.agents/skills/headless-cli-orchestrator` and symlink tools that read a separate skills path:

| Coding Tool | Global Skills Path | Reads `~/.agents/skills/` Directly? |
| :--- | :--- | :--- |
| **Google Antigravity (App / CLI)** | `~/.agents/skills/` or `~/.gemini/config/skills/` | Yes (`/headless-cli-orchestrator`) |
| **Google Antigravity (Standalone IDE)** | `~/.gemini/config/skills/` | Symlink recommended |
| **OpenAI Codex** | `~/.agents/skills/` | Yes |
| **Claude Code** | `~/.claude/skills/` | Symlink required |
| **Mistral Vibe CLI** | `~/.vibe/skills/` (or `skill_paths` in `config.toml`) | Symlink or add `skill_paths` |

### Clone

```bash
git clone https://github.com/yunyun-page/headless-cli-orchestrator.git ~/.agents/skills/headless-cli-orchestrator
```

### Symlink

**macOS / Linux:**
```bash
mkdir -p ~/.claude/skills ~/.gemini/config/skills ~/.vibe/skills
ln -s ~/.agents/skills/headless-cli-orchestrator ~/.claude/skills/headless-cli-orchestrator
ln -s ~/.agents/skills/headless-cli-orchestrator ~/.gemini/config/skills/headless-cli-orchestrator
ln -s ~/.agents/skills/headless-cli-orchestrator ~/.vibe/skills/headless-cli-orchestrator
```

**Windows (PowerShell — Junctions require no admin privileges):**
```powershell
$src = "$HOME\.agents\skills\headless-cli-orchestrator"
foreach ($dir in @("$HOME\.claude\skills", "$HOME\.gemini\config\skills", "$HOME\.vibe\skills")) {
  New-Item -ItemType Directory -Force -Path $dir | Out-Null
  New-Item -ItemType Junction -Path "$dir\headless-cli-orchestrator" -Target $src
}
```

## Files

- `SKILL.md` — Tier 1 orchestration rules, verified headless CLI patterns, full-permission & auto-scaled reasoning policy, PID/log heartbeat monitoring, post-run verification loop
- `fallback-tier2-standard.md` — Tier 2 fallback (standard/untagged designated models)
- `fallback-tier3-pareto.md` — Tier 3 fallback (Pareto frontier → catch-all working local CLI model)

</details>

<details>
<summary><b>🇰🇷 한국어</b></summary>

## 개요

`headless-cli-orchestrator`는 T3 Code 이외의 코딩 에이전트(Google Antigravity, Claude Code, OpenAI Codex, Mistral Vibe, Cursor 등)에서 **직접 코드를 작성하지 않고 로컬에 설치된 외부 코딩 CLI(`opencode`, `kilo`, `vibe` 등)를 비대화형(headless) 셸 프로세스로 병렬 위임·감시·검증**하는 오케스트레이터 전용 Agent Skill입니다.

> T3 Code 내부에서 내장 위임 도구(`orchestrator_capabilities`, `delegate_task`)를 사용할 때는 [t3-cli-orchestrator](https://github.com/yunyun-page/t3-cli-orchestrator)를 사용하세요.

## 핵심 특징

- **엄격한 역할 분리 & 자기 위임 금지**: 호스트 에이전트는 분석·분할·CLI 호출·모니터링·검수만 수행하며, 구현/수정/테스트 작성은 외부 CLI 워커가 전담합니다(호스트 내장 서브에이전트 자기 위임 금지).
- **비대화형 풀 권한 실행**: `opencode run --auto`, `kilo run --auto`, `vibe -p --auto-approve --trust` 등 검증된 자동 승인 플래그를 강제해 `y/n` 대기 멈춤(hang)을 방지합니다.
- **작업 난이도별 추론 강도 자동 조절**: 하위 태스크 난이도에 따라 `low` / `medium` / `high`를 각 CLI 옵션(`opencode`: `-m provider/model#variant`, `kilo`: `--variant`, `vibe`: `--thinking`)에 동적 매핑하고, 검증 실패 후 재위임 시 추론 강도를 한 단계 상향합니다(미지원 모델은 옵션 자동 생략).
- **3신호 실시간 진행 체크 & 행 감지**: 워커별 독립 `.log`/`.exit` 분리 + PID 생존 확인 + 로그 갱신(Heartbeat) 기반 2~3분 무응답 행 감지 및 강제 종료·재시도.
- **객관적 사후 검증 루프**: 작업 완료 후 `git status` / `git diff` 범위 감사 + 빌드/타입체크/린트/테스트 실행 + 실패 시 에러 로그만 담아 워커에 재위임.
- **3-Tier Lazy Fallback**:
  1. `SKILL.md` — 지정 5개 모델의 무료 태그(`:free`, `-free`, `$0` 등) 우선
  2. `fallback-tier2-standard.md` — 지정 5개 모델의 일반/무태그 ID 자동 전환
  3. `fallback-tier3-pareto.md` — Pareto Frontier(가성비 상위) → 가용한 임의 로컬 CLI 모델 연쇄 전환

## 코딩 툴별 설치 및 심볼릭 링크

원본을 공용 표준 경로(`~/.agents/skills/headless-cli-orchestrator`)에 두고, 별도 경로를 쓰는 툴만 심볼릭 링크를 연결하면 한 번의 수정으로 모든 툴에 반영됩니다.

| 코딩 툴 | 전역 스킬 경로 | `~/.agents/skills/` 자동 인식 |
| :--- | :--- | :--- |
| **Google Antigravity (App / CLI)** | `~/.agents/skills/` 또는 `~/.gemini/config/skills/` | 바로 인식 (`/headless-cli-orchestrator`) |
| **Google Antigravity (단독 IDE)** | `~/.gemini/config/skills/` | 심볼릭 링크 권장 |
| **OpenAI Codex** | `~/.agents/skills/` | 바로 인식 |
| **Claude Code** | `~/.claude/skills/` | 심볼릭 링크 필요 |
| **Mistral Vibe CLI** | `~/.vibe/skills/` (또는 `config.toml`의 `skill_paths`) | 링크 또는 `skill_paths` 추가 |

### 설치 예시

```bash
git clone https://github.com/yunyun-page/headless-cli-orchestrator.git ~/.agents/skills/headless-cli-orchestrator
```

### 심볼릭 링크 예시

**macOS / Linux:**
```bash
mkdir -p ~/.claude/skills ~/.gemini/config/skills ~/.vibe/skills
ln -s ~/.agents/skills/headless-cli-orchestrator ~/.claude/skills/headless-cli-orchestrator
ln -s ~/.agents/skills/headless-cli-orchestrator ~/.gemini/config/skills/headless-cli-orchestrator
ln -s ~/.agents/skills/headless-cli-orchestrator ~/.vibe/skills/headless-cli-orchestrator
```

**Windows (PowerShell — Junction 사용 시 관리자 권한 불필요):**
```powershell
$src = "$HOME\.agents\skills\headless-cli-orchestrator"
foreach ($dir in @("$HOME\.claude\skills", "$HOME\.gemini\config\skills", "$HOME\.vibe\skills")) {
  New-Item -ItemType Directory -Force -Path $dir | Out-Null
  New-Item -ItemType Junction -Path "$dir\headless-cli-orchestrator" -Target $src
}
```

## 파일 구성

- `SKILL.md` — Tier 1 오케스트레이션 규칙, 검증된 헤드리스 CLI 패턴, 풀 권한 및 추론 강도 자동 조절 정책, PID/로그 하트비트 모니터링, 사후 검증 루프
- `fallback-tier2-standard.md` — Tier 2 폴백 (지정 5개 모델 표준 ID)
- `fallback-tier3-pareto.md` — Tier 3 폴백 (Pareto Frontier → 잔여 가용 로컬 CLI 모델)

</details>
