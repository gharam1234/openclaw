---
name: skill-creator-lite
description: Create or refine OpenClaw-compatible skills. Use when users ask to make a new skill, improve an existing SKILL.md, define trigger descriptions, add test prompts, or build an iteration checklist without Claude Code-specific tooling.
---

# Skill Creator Lite (OpenClaw-native)

OpenClaw용 스킬 제작 보조 스킬입니다.
Claude Code 전용 의존(`claude -p`, `.claude/commands`) 없이, `SKILL.md` 중심으로 안전하게 스킬을 만들고 개선합니다.

## 언제 사용할지

- “스킬 만들어줘”, “이걸 스킬로 바꿔줘” 요청
- 기존 스킬의 설명/트리거 품질 개선
- 스킬 테스트 프롬프트 설계
- 스킬 버전 반복 개선(초안 → 테스트 → 수정)

## 작업 원칙

1. **OpenClaw 호환 우선**
   - OpenClaw 도구명(`read`, `write`, `edit`, `exec`, `browser` 등)만 사용
   - Claude Code 전용 명령/경로 금지
2. **SKILL.md 우선**
   - 가능한 코드 없는 스킬로 설계
   - 스크립트는 필요할 때만 추가
3. **트리거 설명은 구체적으로**
   - description에 “무엇을/언제”를 명확히 작성
4. **안전 범위 최소화**
   - 불필요한 네트워크, 인증정보 접근, 시스템 변경 금지

## 제작 절차

### 1) 의도 캡처

아래를 먼저 확정:

- 스킬 목적(무엇을 자동화/보조하는지)
- 트리거 문장(언제 불러야 하는지)
- 출력 형식(요약/체크리스트/파일 생성 등)
- 성공 기준(정확성, 속도, 형식)

### 2) 초안 작성

기본 구조:

```text
skills/<skill-name>/
└── SKILL.md
```

필요 시:

```text
skills/<skill-name>/references/*.md
skills/<skill-name>/scripts/*
```

### 3) 테스트 프롬프트 3개 생성

현실적인 사용자 입력으로 준비:

- 기본 시나리오 1개
- 엣지케이스 1개
- 실패/모호 입력 1개

### 4) 반복 개선

- 결과를 사용자와 함께 평가
- description(트리거)와 출력 형식을 먼저 개선
- 필요 시 references 분리로 길이/가독성 관리

## SKILL.md 템플릿

```markdown
---
name: <skill-name>
description: <when + what>
---

# <Skill Title>

## Purpose

<무엇을 하는지>

## When to use

- <트리거1>
- <트리거2>

## Inputs

- <입력 형식>

## Output

- <출력 형식>

## Workflow

1. <step1>
2. <step2>
3. <step3>

## Constraints

- <안전/범위 제한>
```

## 품질 체크리스트

- [ ] description에 트리거 조건이 충분히 구체적
- [ ] OpenClaw 도구/환경과 충돌 없음
- [ ] 과도한 약속(무조건/항상) 표현 없음
- [ ] 출력 형식이 재현 가능
- [ ] 불필요한 외부 의존 없음

## 금지 항목

- `claude -p` 전제 워크플로
- `.claude/commands` 경로 의존
- 비밀정보/쿠키/토큰 수집 지시
- 사용 목적과 무관한 시스템 변경
