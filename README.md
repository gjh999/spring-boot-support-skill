# spring-boot-support-skill

![java](https://img.shields.io/badge/Java-17-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![springboot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![license](https://img.shields.io/badge/License-Apache--2.0-D22128?style=for-the-badge)

> **Spring Boot 3.x** 프로젝트를 처음부터 골격을 잡고 시작·개발할 수 있게 돕는
> **AI 코딩 에이전트 스킬 모음**입니다. 동일 스킬을 **Claude Code · OpenAI Codex · Cursor** 세 가지 도구 형식으로 제공합니다.

**기준: Spring Boot 3.x + Java 17** — 프로젝트 생성(start.spring.io)·자동설정·스타터·`application.yml`·`@SpringBootTest`·Testcontainers 등
**Spring Boot 전제**의 편의와 관례를 다룹니다. eGovFramework 등 특정 표준 구조에 종속되지 않습니다.

> 🔗 자동설정 없는 **순수 Spring Framework(비-Boot)** — 컨테이너·JavaConfig/XML·DispatcherServlet 수동 구성·AOP·트랜잭션·JDBC/ORM —
> 는 별도 저장소 **[spring-support-skill](https://github.com/gjh999/spring-support-skill)** 를 참고하세요.

---

## 포함된 스킬 (7종)

| 스킬 | 설명 |
|------|------|
| **spring-boot-project** | Spring Boot 프로젝트 시작·골격 — 생성·구조(package-by-feature)·빌드(Maven/Gradle)·설정(yml·프로파일)·실행 |
| **spring-boot-component** | 신규 기능 스캐폴딩 — Controller·Service·Repository·Entity·DTO·검증·예외처리 CRUD end-to-end |
| **spring-boot-data-jpa** | 영속성 — Entity·연관관계·Repository·페이징·트랜잭션·Auditing·N+1 회피·Flyway |
| **spring-boot-security** | 인증·인가 — Spring Security 6 SecurityFilterChain·BCrypt·폼/JWT·메서드 보안·CORS/CSRF |
| **spring-boot-rest-api** | REST API — DTO·Bean Validation·전역 예외(ProblemDetail RFC7807)·페이지네이션·OpenAPI |
| **spring-boot-testing** | 테스트 — JUnit5·Mockito·슬라이스(@WebMvcTest/@DataJpaTest)·@SpringBootTest·Testcontainers |
| **karpathy-guidelines** | LLM 코딩 실수를 줄이는 행동 가이드 (MIT, Andrej Karpathy) |

---

## 저장소 구조

```
spring-boot-support-skill/
├─ claude/        # Claude Code   : <skill>/SKILL.md
├─ codex/         # OpenAI Codex  : <skill>/SKILL.md + agents/openai.yaml
├─ cursor/        # Cursor        : <skill>/SKILL.md
└─ references/    # 스킬이 참조하는 심화 가이드
   ├─ spring-boot-project-structure.md · spring-layered-crud.md
   ├─ jpa-persistence-guide.md · security-guide.md
   └─ rest-api-guide.md · testing-guide.md
```

세 도구 폴더는 각 도구의 스킬 형식을 그대로 담고 있어, 원하는 도구 폴더를 그대로 복사해 쓰면 됩니다.

---

## 설치 (도구별)

### Claude Code
```bash
cp -r claude/* <your-project>/.claude/skills/    # 프로젝트별
cp -r claude/* ~/.claude/skills/                 # 전역
```

### OpenAI Codex
```bash
cp -r codex/* <your-project>/.codex/skills/
```

### Cursor
```bash
cp -r cursor/* <your-project>/.cursor/skills/
```

> 스킬은 특정 프로젝트명·포트에 종속되지 않는 일반 Spring Boot 기준으로 작성했습니다.
> Maven/Gradle, 프로파일 등 환경별 값은 사용하는 프로젝트에 맞게 조정하세요.

---

## 사용 예

- "Spring Boot 프로젝트 골격 잡아줘" → **spring-boot-project**
- "Article CRUD 기능 만들어줘" → **spring-boot-component** (+ **spring-boot-data-jpa**, **spring-boot-rest-api**)
- "JWT 로그인 붙여줘" → **spring-boot-security**
- "이 컨트롤러 테스트 짜줘" → **spring-boot-testing**
- 코드 작성·리팩터링 전반 → **karpathy-guidelines**

---

## 라이선스

- 본 저장소: **Apache License 2.0** ([LICENSE](LICENSE))
- `karpathy-guidelines` 스킬: **MIT** (Andrej Karpathy 커뮤니티 가이드라인 기반)

## 기여

이슈·PR 환영합니다. 새 스킬(예: 캐시·메시징·배치·옵저버빌리티), 예제 보강 등 기여해 주세요.
자세한 규약은 [CONTRIBUTING.md](CONTRIBUTING.md) 참고.
