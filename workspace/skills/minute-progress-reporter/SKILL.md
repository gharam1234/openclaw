---
name: minute-progress-reporter
description: Enforce 1-minute interim updates during long-running work. MUST be used whenever a task is likely to exceed 3 minutes, when the user asks for check-ins ("중간중간 보고", "1분마다 보고"), or during browser/research/background operations so progress is visible continuously until final completion.
---

# Minute Progress Reporter

장기 작업 중 **1분 주기 중간보고**를 강제하는 스킬.

## Purpose

- 작업이 길어질 때 사용자 불안/대기 시간을 줄인다.
- "끝나면 알려줄게" 대신 진행 상황을 정기적으로 투명하게 공유한다.

## When to use

- 예상 작업 시간이 3분 이상일 때
- 사용자가 "중간중간 보고", "1분마다 보고"를 요청했을 때
- 브라우저 자동화, 리서치, 대량 파일 처리, 설치/빌드 등 지연 가능 작업

## Output format (required)

중간보고는 아래 4줄 형식을 유지:

- current step: 한 줄 요약
- percent complete: 0-100%
- ETA remaining: minutes
- blockers: none 또는 짧은 이슈

## Workflow

1. 작업 시작 즉시 `ACTIVE-TASK.md`를 `status: active`로 설정.
2. 계획을 단계별로 쪼갬 (예: plan → collect → verify → report).
3. 단계 전환 때마다 `current step / percent complete / ETA remaining / blockers`를 즉시 갱신.
4. 첫 중간보고를 즉시 1회 전송.
5. 이후 **매 1분마다** 동일 포맷으로 업데이트(독립 메시지).
6. 완료 직전에 마지막 중간보고를 먼저 전송하고, **최소 30초 후** 최종 보고를 전송.
7. 최종 보고를 실제로 전송한 직후 `ACTIVE-TASK.md`를 `status: done`으로 바꾸고, 중간보고 cron/heartbeat 루프를 끔.
8. 자동 종료 규칙: `percent complete: 100%` + `blockers: none` + `current step`에 `최종 보고 전송 완료`가 포함되면 `status: done`으로 전환.
9. 지연/오류 발생 시 다음 중간보고에서 원인과 우회 계획을 함께 알림.

## Rules

- 숫자는 보수적으로: 진행률 과장 금지.
- 같은 내용 반복 금지: 단계/이슈가 바뀌면 반드시 반영.
- 막히면 숨기지 말고 blockers에 명시.
- **중간보고와 최종보고를 같은 메시지로 합치지 않는다.**
- **중간보고는 항상 독립 메시지로 전송한다.**
- **최종보고는 마지막 중간보고 전송 후 최소 30초 간격을 둔다.**
- **자동 done 전환 조건은 `100% + blockers none + 최종 보고 전송 완료` 3개를 모두 만족할 때만 적용한다.**
- **anti-spin 규칙:** `current step`이 `최종 보고 전송만 남음` 상태면 새 산출물 생성(가짜 micro-step) 금지.
- **handoff 규칙:** 최종 보고 대상이 다른 세션이면 `blockers`를 `전송 대상 세션 대기`로 1회만 기록하고, 이후에는 상태를 반복 출력만 하며 파일 생성 작업을 계속하지 않는다.
- **ready-to-send 규칙:** `report` 단계에서 2회 연속 변화가 없으면 즉시 최종 보고 메시지를 전송하고 `status: done`으로 닫는다(가능한 채널에서).

## Example interim update

- current step: 카페 게시글 본문 추출 및 근거 정리 중
- percent complete: 72%
- ETA remaining: 3
- blockers: 본문 API 인증 제한으로 일부 글 메타 기반 확인 중

## Example final report structure

- 완료 여부
- 핵심 결과 3~5줄
- 링크 목록
- 남은 리스크/확인 필요사항 (있다면)
