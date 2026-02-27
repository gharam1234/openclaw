# HEARTBEAT.md

If an active task is running, report in this exact format:

- current step: one-line summary
- percent complete: 0-100%
- ETA remaining: minutes
- blockers: none or short list

Heartbeat behavior:

1. Read `ACTIVE-TASK.md` at workspace root.
2. Treat task as active only when `status: active`.
3. Use fields from `ACTIVE-TASK.md` for the 4-line report.
4. If `status` is missing or not `active`, reply exactly `HEARTBEAT_OK`.
5. Never combine interim update with final report in one message.

If no active task, reply exactly HEARTBEAT_OK.
