# CLAUDE.md — spring-boot-support-skill

이 저장소는 **Spring Boot 3.x + Java 17** 개발용 **AI 코딩 에이전트 스킬 배포 저장소**입니다.
동일 스킬을 **Claude Code · OpenAI Codex · Cursor** 형식으로 제공합니다.
(크로스툴 표준 버전은 [`AGENTS.md`](AGENTS.md) — 내용 동일)

## 성격

- 빌드/실행할 애플리케이션 코드가 없는 **스킬 배포 저장소**입니다.
- `claude/` · `codex/` · `cursor/` 세 폴더는 **서로 미러(동일 내용)** 입니다. `references/` 는 심화 가이드입니다.
- eGovFramework 등 특정 구조가 아닌 **Spring Boot 3.x 전용**입니다. 순수 Spring(비-Boot)은 별도 저장소 spring-support-skill 참고.

## 스킬 (7종)

| 스킬 | 용도 |
|------|------|
| `spring-boot-project` | 프로젝트 시작·골격(구조·빌드·설정·프로파일·실행) |
| `spring-boot-component` | 신규 기능 스캐폴딩(Controller·Service·Repository·Entity·DTO·검증·예외) |
| `spring-boot-data-jpa` | 영속성(Entity·연관관계·Repository·페이징·트랜잭션·Auditing·Flyway) |
| `spring-boot-security` | 인증·인가(Security 6·BCrypt·폼/JWT·메서드 보안·CORS/CSRF) |
| `spring-boot-rest-api` | REST(DTO·검증·ProblemDetail·페이지네이션·OpenAPI) |
| `spring-boot-testing` | 테스트(JUnit5·Mockito·슬라이스·@SpringBootTest·Testcontainers) |
| `karpathy-guidelines` | LLM 코딩 실수 방지 가이드(MIT) |

> Claude Code는 `claude/<skill>/SKILL.md` 프런트매터(name·description)로 스킬을 자동 인식합니다.
> 다른 프로젝트에서 쓰려면 `cp -r claude/* <project>/.claude/skills/` (전역은 `~/.claude/skills/`).

## 이 저장소에서 작업할 때 (필수 규약)

1. **3개 도구 폴더 동기화** — 스킬을 고치면 `claude/`·`codex/`·`cursor/` 를 **함께** 갱신(도구별 부가파일만 예외).
2. **일반 Spring Boot·최신 API 유지** — 프로젝트명/포트/프레임워크 구조 하드코딩 금지.
   (Spring Security 6 `SecurityFilterChain`, `requestMatchers`, `jakarta.*`, Spring 6 `ProblemDetail`, `@ServiceConnection` 등 최신 API)
3. **커밋 전 민감정보 스캔** — 토큰·키·비밀번호·개인정보 확인.
4. **문서 동기화** — 스킬 추가/삭제 시 [`README.md`](README.md)·[`AGENTS.md`](AGENTS.md) 도 함께 갱신.

## 라이선스

Apache-2.0 (저장소) / `karpathy-guidelines` 는 MIT. 자세한 내용은 [`README.md`](README.md).
