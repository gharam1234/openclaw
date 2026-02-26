# ERRORS.md

## [ERR-20260226-001] clawhub_install_command

**Logged**: 2026-02-26T10:37:00+09:00
**Priority**: medium
**Status**: resolved
**Area**: config

### Summary

`clawhub install ontology` failed because `clawhub` is not installed or not in PATH.

### Error

```bash
zsh:1: command not found: clawhub

Command exited with code 127
```

### Context

- Command attempted: `clawhub install ontology`
- Working directory: `/Users/gharam12/Desktop/team/MoCha`
- Shell: zsh on macOS (arm64)

### Suggested Fix

- Confirm whether ClawHub CLI should be `clawhub` or `clawdhub` in this environment.
- Install the correct CLI and ensure it is in `PATH`.
- Re-run install command after verification.

### Metadata

- Reproducible: yes
- Related Files: none

### Resolution

- **Resolved**: 2026-02-26T10:39:00+09:00
- **Commit/PR**: 7445248
- **Notes**: Installed `clawhub` globally via npm and retried. `clawhub install ontology` completed successfully.

---

## [ERR-20260226-002] memory_search_tool

**Logged**: 2026-02-26T14:13:36+09:00
**Priority**: medium
**Status**: pending
**Area**: config

### Summary

`memory_search` 호출이 인증/키 미설정으로 비활성화되어 prior-work 회고를 자동 조회하지 못함.

### Error

```text
No API key found for provider "openai" ...
No API key found for provider "google" ...
No API key found for provider "voyage" ...
```

### Context

- Operation attempted: `memory_search` before answering prior-work question
- Query: "heartbeat 보고가 없었던 이유, heartbeat 동작 방식, HEARTBEAT_OK"
- Workspace: `/Users/gharam12/Desktop/team/MoCha`

### Suggested Fix

- Configure an available embedding/search provider for `memory_search` in this agent profile
- If intentionally disabled, document fallback behavior in AGENTS/TOOLS

### Metadata

- Reproducible: yes
- Related Files: MEMORY.md, memory/\*.md

---

## [ERR-20260226-003] trend-watcher_node_module_mode

**Logged**: 2026-02-26T15:46:50+09:00
**Priority**: medium
**Status**: pending
**Area**: config

### Summary

`trend-watcher/index.js`가 CommonJS(`require`) 문법인데, repo 루트가 ESM(`"type": "module"`)이라 `node index.js` 직접 실행 시 실패.

### Error

```text
ReferenceError: require is not defined in ES module scope
```

### Context

- Command attempted: `node index.js --report standard --limit 10`
- Working directory: `/Users/gharam12/Desktop/team/openclaw/openclaw_repo/workspace/skills/trend-watcher`
- Workaround used: `index.js`를 `.cjs`로 복사 실행 + `OPENCLAW_WORKSPACE` 지정

### Suggested Fix

- `index.js`를 `index.cjs`로 변경하거나
- ESM(`import`)으로 코드 변환
- 혹은 해당 스킬 폴더에 module type을 명시해 런타임 해석 일관화

### Metadata

- Reproducible: yes
- Related Files: workspace/skills/trend-watcher/index.js

---
