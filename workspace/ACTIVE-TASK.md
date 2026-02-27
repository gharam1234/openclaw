# ACTIVE-TASK.md

status: done
current step: 디시 기초생활수급자 팁 조사 최종 보고 전송 완료(report)
percent complete: 100%
ETA remaining: 0
blockers: none

## Usage

- Set `status: active` when starting a long task.
- Split work into clear phases (plan → collect → verify → report).
- Update the 4 fields every time a phase/progress changes.
- Set `status: done` when final report is sent.
- Auto-close allowed only when all are true: `percent complete: 100%`, `blockers: none`, and `current step` includes `최종 보고 전송 완료`.
- If `current step` includes `최종 보고 전송만 남음`, do not create additional artifacts repeatedly; send final report first.
- If final delivery target is unavailable, set blocker once and wait (no fake micro-steps).
- Turn off the minute reporting cron once done.
