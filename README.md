# headless-cli-orchestrator

> Orchestrator-only Agent Skill for **non-T3 coding tools** (Antigravity, Claude Code, Codex, Mistral Vibe, Cursor) — parallel headless local CLI delegation, full-permission auto-approve, auto-scaled reasoning effort, and 3-tier lazy fallback.  
> Same workflow, different transport: [t3-cli-orchestrator](https://github.com/yunyun-page/t3-cli-orchestrator) (T3 Code) · [mcp-acp-cli-orchestrator](https://github.com/yunyun-page/mcp-acp-cli-orchestrator) (Standard MCP/ACP)

<details open>
<summary><b>🇺🇸 English</b></summary>

## What It Does

- **Orchestrator-Only (No Self-Delegation)**: Never edits code directly and never delegates to the host tool's built-in subagent; dispatches work to external local CLIs (`opencode`, `kilo`, `vibe`, etc.) via shell.
- **Full-Permission & Auto Reasoning**: Enforces auto-approve flags (`--auto`, `--auto-approve --trust`) to prevent `y/n` hangs, and dynamically maps `low` / `medium` / `high` reasoning (`#variant`, `--variant`, `--thinking`; steps up on retry, skips if unsupported).
- **Live Monitoring & Post-Run Verification**: Tracks per-worker `.log`/`.exit`, PID liveness, and log heartbeat (kills hung runs after 2–3 min), then verifies via `git diff` + build/lint/tests.
- **3-Tier Lazy Fallback**: Tier 1 free-tagged 5 models (`SKILL.md`) → Tier 2 standard IDs (`fallback-tier2-standard.md`) → Tier 3 Pareto frontier / any working local CLI (`fallback-tier3-pareto.md`).

## For AI Agents (URL-Based Setup)

If a user gives you this repo URL to install:

1. **Install**: Clone into `~/.agents/skills/headless-cli-orchestrator`.
2. **Auto-Link Existing Tools**: Check which local skill dirs exist (`~/.claude/skills`, `~/.gemini/config/skills`, `~/.vibe/skills`) and create symlinks (or PowerShell Junctions on Windows) only for tools installed on the machine.
3. **Concise Handoff**: Reply with a 2–3 line usage summary; explain internals only if the user asks.
4. **Optional Personalization (Consent Required)**: Ask the user's explicit consent before inspecting their environment or editing `SKILL.md`:
   - Offer to check installed local CLIs/models (`opencode`, `kilo`, `vibe`, etc.) and, **only if the user consents**, review their recent conversation context/preferences.
   - **Propose** tailored updates to `SKILL.md` (CLI commands, model pool, exclusions) and apply changes **only after user approval**.

## Manual Install

```bash
git clone https://github.com/yunyun-page/headless-cli-orchestrator.git ~/.agents/skills/headless-cli-orchestrator
```

`~/.agents/skills/` is auto-detected by Antigravity App/CLI and Codex. For Claude Code (`~/.claude/skills`), Antigravity IDE (`~/.gemini/config/skills`), or Vibe (`~/.vibe/skills`), symlink/junction this folder into those paths.

</details>

<details>
<summary><b>🇰🇷 한국어</b></summary>

## 핵심 요약

- **오케스트레이터 전용 (자기 위임 금지)**: 코드를 직접 편집하거나 호스트 내장 서브에이전트에 넘기지 않고, 로컬 외부 CLI(`opencode`, `kilo`, `vibe` 등)에 셸로 병렬 위임합니다.
- **동일 작동 · 통신 방식만 분리**: [t3-cli-orchestrator](https://github.com/yunyun-page/t3-cli-orchestrator)(T3 Code) 및 [mcp-acp-cli-orchestrator](https://github.com/yunyun-page/mcp-acp-cli-orchestrator)(표준 MCP/ACP)와 작동 방식·규칙은 동일하며 통신 계층(헤드리스 셸)만 다릅니다.
- **풀 권한 & 추론 강도 자동 조절**: 자동 승인 플래그(`--auto`, `--auto-approve --trust`)로 `y/n` 멈춤을 방지하고, 난이도별 `low` / `medium` / `high` 추론 강도(`#variant`, `--variant`, `--thinking`)를 자동 매핑합니다(재위임 시 상향, 미지원 시 생략).
- **실시간 감시 & 사후 검증**: 워커별 `.log`/`.exit`·PID·로그 하트비트로 2~3분 무응답 행(hang)을 감지·종료하고, 완료 후 `git diff`와 빌드/린트/테스트로 검증합니다.
- **3-Tier Lazy Fallback**: Tier 1 지정 5개 무료 모델(`SKILL.md`) → Tier 2 표준 ID(`fallback-tier2-standard.md`) → Tier 3 Pareto Frontier / 잔여 가용 CLI(`fallback-tier3-pareto.md`).

## AI 에이전트용 설치 안내 (링크 전달 시)

사용자가 이 저장소 링크를 주며 설치를 요청하면 아래 순서로 진행하세요:

1. **설치**: `~/.agents/skills/headless-cli-orchestrator` 경로에 클론합니다.
2. **설치된 툴 자동 링크**: 로컬에 존재하는 툴 스킬 디렉토리(`~/.claude/skills`, `~/.gemini/config/skills`, `~/.vibe/skills`)만 감지해 심볼릭 링크(Windows는 PowerShell Junction)를 연결합니다.
3. **간결한 안내**: 핵심 사용법만 2~3줄로 요약해 안내하고, 상세 설명은 사용자가 물을 때만 제공합니다.
4. **선택적 맞춤화 (사전 동의 필수)**: 환경 조회나 `SKILL.md` 수정 전에 반드시 사용자 동의를 먼저 구하세요:
   - 로컬에 설치된 CLI·모델(`opencode`, `kilo`, `vibe` 등) 확인 및 **사용자가 동의한 경우에 한해** 최근 대화 세션 맥락·선호도를 참고해 맞춤 설정할지 묻습니다.
   - CLI 명령·모델 풀·제외 규칙 등의 수정안을 **먼저 제안하고, 승인받은 뒤에만** `SKILL.md`에 반영합니다.

## 수동 설치

```bash
git clone https://github.com/yunyun-page/headless-cli-orchestrator.git ~/.agents/skills/headless-cli-orchestrator
```

`~/.agents/skills/`는 Antigravity App/CLI와 Codex에서 바로 인식됩니다. Claude Code(`~/.claude/skills`), Antigravity IDE(`~/.gemini/config/skills`), Vibe(`~/.vibe/skills`)는 해당 경로에 심볼릭 링크(또는 Junction)로 연결하세요.

</details>
