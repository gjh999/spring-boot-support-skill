# AGENTS.md — spring-boot-support-skill

이 저장소는 **Spring Boot 3.x + Java 17** 프로젝트를 골격부터 세우고 개발하는 데 쓰는
**AI 코딩 에이전트 스킬 모음**입니다. 동일 스킬을 **Claude Code · OpenAI Codex · Cursor** 형식으로 배포합니다.
(Claude Code 전용 안내는 [`CLAUDE.md`](CLAUDE.md) — 내용 동일)

## 이 저장소의 성격

- **개발 대상 앱이 아니라 "스킬 배포 저장소"** 입니다. 빌드/실행할 애플리케이션 코드는 없습니다.
- `claude/` · `codex/` · `cursor/` 세 폴더는 **서로 미러(동일 내용)** 입니다. `references/` 는 스킬이 참조하는 심화 가이드입니다.
- 특정 프레임워크(eGovFramework 등)나 프로젝트 구조에 종속되지 않는 **일반 Spring Boot 기준**입니다.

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

## 이 저장소에서 작업할 때 (필수 규약)

1. **3개 도구 폴더 동기화** — 스킬을 고치면 `claude/` · `codex/` · `cursor/` 의 해당 스킬을 **함께** 갱신한다(도구별 부가파일만 예외).
2. **일반 Spring Boot 기준 유지** — 특정 프로젝트명·포트·회사·프레임워크 구조를 하드코딩하지 않는다.
   최신 API를 쓴다(Spring Security 6 `SecurityFilterChain`·`requestMatchers`, Jakarta `jakarta.*`, Spring 6 `ProblemDetail`, Boot 3.1+ `@ServiceConnection`).
3. **커밋 전 민감정보 스캔** — 토큰·키·비밀번호·개인정보가 없는지 확인한다.
4. **문서 동기화** — 스킬을 추가/삭제하면 [`README.md`](README.md) 의 표·설치 안내도 함께 갱신한다.

## 스킬을 "사용"하려면 (다른 프로젝트에 설치)

```bash
cp -r claude/* <your-project>/.claude/skills/    # Claude Code
cp -r codex/*  <your-project>/.codex/skills/     # OpenAI Codex
cp -r cursor/* <your-project>/.cursor/skills/    # Cursor
```

## 라이선스

Apache-2.0 (저장소) / `karpathy-guidelines` 는 MIT. 자세한 내용은 [`README.md`](README.md).
