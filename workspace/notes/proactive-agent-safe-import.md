# proactive-agent 안전 병합 노트

설치 링크: https://clawhub.ai/halthelobster/proactive-agent  
설치 경로: `/Users/gharam12/Desktop/team/openclaw/openclaw_repo/workspace/skills/proactive-agent`

## 충돌 회피 원칙

- `assets/*.md`를 workspace 루트에 **자동 복사하지 않음**
- 기존 `AGENTS.md`, `SOUL.md`, `USER.md`, `TOOLS.md`, `HEARTBEAT.md`, `MEMORY.md`는 그대로 유지
- 필요한 패턴만 선택 반영

## 선택 반영 패턴 (현재 적용)

1. **Verify Before Reporting (VBR)**
   - 완료 보고 전 결과를 실제로 검증
2. **WAL 성격의 즉시 기록**
   - 중요한 선호/결정/수정사항은 바로 `memory/YYYY-MM-DD.md` 또는 `.learnings/*`에 기록
3. **60%+ 컨텍스트 주의 운영**
   - 컨텍스트 상승 구간에서는 누락 방지 위해 파일 기록 우선

## 미적용 항목 (의도적)

- proactive-agent의 `assets/*.md` 전체 덮어쓰기 템플릿
- 기존 heartbeat 규칙을 대체하는 강제 루프

## 비고

- 이 방식은 기존 사용자 맞춤 규칙(최종보고, 링크 포함, 메모리 저장 명시)을 보존하기 위한 안전 병합 전략임.
