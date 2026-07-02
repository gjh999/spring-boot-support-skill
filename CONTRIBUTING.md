# 기여 가이드 (Contributing)

spring-boot-support-skill 에 기여해 주셔서 감사합니다. 이 저장소는 순수 Spring Boot 개발용
AI 코딩 에이전트 스킬을 **Claude Code · OpenAI Codex · Cursor** 형식으로 배포합니다.

## 기여할 수 있는 것

- 기존 스킬 개선(패턴·예제·체크리스트 보강, 오류·낡은 API 수정)
- 새 스킬 추가(예: 캐시, 메시징/Kafka, 배치, 옵저버빌리티/Actuator, 스케줄링, WebFlux)
- `references/` 심화 가이드 보강
- 문서(README·AGENTS·CLAUDE) 개선

## 필수 규약

1. **3개 도구 폴더 동기화** — 스킬을 고치면 `claude/` · `codex/` · `cursor/` 의 해당 스킬을 **함께** 갱신합니다.
   세 폴더는 동일 내용을 유지합니다(도구별 부가파일 — Codex `agents/openai.yaml` — 만 예외).
2. **일반 Spring Boot·최신 API 유지** — 특정 프로젝트명·포트·회사·프레임워크 구조를 하드코딩하지 않습니다.
   최신 API를 사용합니다: Spring Boot 3.x, Java 17, Jakarta(`jakarta.*`), Spring Security 6(`SecurityFilterChain`·`requestMatchers`),
   Spring 6 `ProblemDetail`, Testcontainers `@ServiceConnection` 등. (구식 `WebSecurityConfigurerAdapter`·`antMatchers`·`javax.*` 금지)
3. **민감정보 금지** — 토큰·키·비밀번호·개인정보를 포함하지 않습니다. **커밋 전 스캔**하세요.
4. **문서 동기화** — 스킬을 추가/삭제하면 [`README.md`](README.md)·[`AGENTS.md`](AGENTS.md)·[`CLAUDE.md`](CLAUDE.md) 도 함께 갱신합니다.

## 스킬 형식

각 스킬은 `<tool>/<skill-name>/SKILL.md` 이며, 상단에 프런트매터를 둡니다.

```markdown
---
name: <skill-name>
description: >-
  이 스킬이 무엇을 언제 하는지 한두 문장으로. (에이전트가 호출 여부를 판단하는 기준)
---

# <스킬 제목>
... 본문(실제 컴파일 가능한 코드 스니펫 권장) ...
```

- Codex 용에는 `<skill>/agents/openai.yaml`(표시명·기본 프롬프트)을 함께 둡니다.

## PR 절차

1. 저장소를 포크하고 브랜치를 만듭니다: `add-<skill>` / `update-<skill>` / `fix-<something>`
2. 위 **필수 규약**을 지켜 수정합니다(특히 3개 폴더 동기화).
3. PR을 보냅니다. 템플릿([.github/pull_request_template.md](.github/pull_request_template.md))을 채워 주세요.

## 라이선스

기여물은 저장소 라이선스(**Apache-2.0**)로 배포됩니다. `karpathy-guidelines` 는 원 출처 라이선스(MIT)를 따릅니다.
