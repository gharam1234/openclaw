# LEARNINGS.md

## [LRN-20260226-001] correction

**Logged**: 2026-02-26T14:13:36+09:00
**Priority**: high
**Status**: pending
**Area**: config

### Summary

Heartbeat 진행 보고는 "heartbeat poll 시점에 active task가 있을 때만" 출력되며, `HEARTBEAT_OK` 응답은 사용자 화면에서 보이지 않을 수 있다.

### Details

사용자가 "작업을 시켰고 heartbeat를 켰는데 왜 진행/완료 보고가 없었냐"고 피드백함. 기존 동작은 heartbeat poll 기반이어서, 폴링 타이밍에 활성 작업이 없거나 빠르게 끝난 경우 보고가 남지 않음. 또한 `HEARTBEAT_OK`는 시스템 ack로 처리되어 표시가 생략될 수 있음.

### Suggested Action

- 장시간/다단계 작업 시작 시 active task 상태를 유지하고 heartbeat마다 진행률 보고
- 완료 시 heartbeat와 별개로 최종 결과 메시지를 1회 명시적으로 전송
- 필요시 cron 기반 중간 리마인더/상태 알림 병행

### Metadata

- Source: conversation
- Related Files: HEARTBEAT.md, AGENTS.md
- Tags: heartbeat, progress-report, correction

---

## [LRN-20260226-002] correction

**Logged**: 2026-02-26T14:15:00+09:00
**Priority**: high
**Status**: pending
**Area**: config

### Summary

사용자 고정 선호: 어떤 작업이든 종료 시점에 heartbeat와 별개로 완료 보고를 반드시 보낸다.

### Details

사용자 피드백: "에이전트 임프로브먼트 스킬사용해서 기억해", "꼭 작업끝나고 보고하라고". 진행 중 보고 여부와 상관없이 최종 완료 보고를 명시적으로 남기는 것이 핵심 요구사항임.

### Suggested Action

- 모든 작업 플로우에 `완료 보고` 단계를 필수로 포함
- 완료 보고 형식: 결과 요약 + 근거/산출물 + 남은 이슈(있으면)
- heartbeat는 진행률 용도로만 사용하고, 완료 통지는 별도 메시지로 항상 수행

### Metadata

- Source: conversation
- Related Files: USER.md, HEARTBEAT.md
- Tags: user_preference, completion_report, correction

---

## [LRN-20260226-003] correction

**Logged**: 2026-02-26T15:49:39+09:00
**Priority**: medium
**Status**: pending
**Area**: config

### Summary

사용자는 결과 보고 시 클릭 가능한 링크(URL)를 함께 제공하길 선호한다.

### Details

사용자 피드백: "다음부터는 링크랑 같이 가져올래? 클릭하면 바로 연결되도록". 단순 텍스트 요약만 제공하면 재확인 동선이 길어져 불편함.

### Suggested Action

- 결과 보고 템플릿에 `관련 링크` 섹션을 기본 포함
- 가능한 경우 각 항목별 URL을 줄마다 함께 제공
- 링크는 복사 없이 클릭 가능한 원문 URL 형태로 표기

### Metadata

- Source: conversation
- Related Files: USER.md, memory/2026-02-26.md
- Tags: user_preference, links, reporting

---

## [LRN-20260226-004] correction

**Logged**: 2026-02-26T16:00:00+09:00
**Priority**: medium
**Status**: pending
**Area**: config

### Summary

메모리 저장 작업을 수행한 경우 완료 보고에 "스킬 이용해 메모리에 저장" 사실을 명시해야 한다.

### Details

사용자 피드백: "앞으로 스킬이용해서 메모리에 저장했으면 스킬이용해서 메모리에 저장했다고 보고할것". 결과만 전달하면 저장 여부가 불명확해 신뢰 확인이 어려움.

### Suggested Action

- 메모리 갱신 작업이 포함된 턴의 완료 보고 템플릿에 `메모리 저장 방식/대상 파일` 항목 추가
- 최소 문구: "self-improvement 스킬 이용해 메모리에 저장 완료"

### Metadata

- Source: conversation
- Related Files: USER.md, memory/2026-02-26.md
- Tags: user_preference, reporting, memory

---
