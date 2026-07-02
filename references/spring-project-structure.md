# Reference: Spring Boot 프로젝트 구조·설정 외부화·로깅·멀티모듈

대상: Spring Boot 3.5.x / Java 17 / Jakarta EE(`jakarta.*`). Maven·Gradle 공통.
`SKILL.md`(spring-boot-project)의 심화 참고 문서. 패키지 구성·설정 외부화·로깅·멀티모듈을 상세 예시와 함께 다룬다.

---

## 1. package-by-feature vs package-by-layer 상세 비교

### 1.1 package-by-layer (레이어 우선)

레이어(controller/service/repository/domain)를 최상위로 두고, 그 안에 모든 기능 클래스를 모은다.

```
com.example.app
├── controller
│   ├── OrderController.java
│   ├── MemberController.java
│   └── PaymentController.java
├── service
│   ├── OrderService.java
│   ├── MemberService.java
│   └── PaymentService.java
├── repository
│   ├── OrderRepository.java
│   ├── MemberRepository.java
│   └── PaymentRepository.java
└── domain
    ├── Order.java
    ├── Member.java
    └── Payment.java
```

**장점**
- 구조가 단순하고 익숙하다. "컨트롤러는 어디?" → `controller` 패키지.
- 예제·튜토리얼·소규모 PoC에 충분하다.

**단점**
- 기능 하나(주문)를 수정하려면 4개 패키지를 오간다 → 응집도 낮음.
- 프로젝트가 커지면 `service` 패키지에 수십 개 클래스가 쌓여 탐색성이 떨어진다.
- 접근제어가 어렵다: 모든 것이 서로 다른 패키지에 흩어져 `public`을 남발하게 된다.
- 기능 삭제/이동 시 여러 패키지를 헤집어야 한다.

### 1.2 package-by-feature (기능 우선, 권장)

기능(도메인) 경계를 최상위로 두고, 그 내부에서 레이어를 둔다.

```
com.example.app
├── AppApplication.java
├── order
│   ├── web
│   │   ├── OrderController.java
│   │   └── dto
│   │       ├── OrderRequest.java
│   │       └── OrderResponse.java
│   ├── service
│   │   └── OrderService.java
│   ├── domain
│   │   ├── Order.java
│   │   └── OrderStatus.java
│   └── repository
│       └── OrderRepository.java
├── member
│   ├── web │   service │   domain │   repository
├── payment
│   ├── web │   service │   domain │   repository
└── common
    ├── config
    │   ├── SecurityConfig.java
    │   ├── JpaConfig.java
    │   └── WebConfig.java
    ├── exception
    │   ├── GlobalExceptionHandler.java
    │   └── BusinessException.java
    └── support
        └── ApiResponse.java
```

**장점**
- 높은 응집도: 한 기능의 모든 코드가 한 곳에. 기능 단위로 읽고, 수정하고, 삭제·이동하기 쉽다.
- 캡슐화 용이: 기능 내부 클래스를 package-private으로 숨기고, 외부에는 필요한 것만 `public`으로 노출 → 기능 간 결합을 강제로 낮출 수 있다.
- 확장성: 기능이 늘어도 최상위 목록만 늘어나고 각 폴더는 작게 유지된다.
- 향후 마이크로서비스/멀티모듈로 분리할 때 경계가 이미 그어져 있어 잘라내기 쉽다.

**단점/주의**
- 초반 결정 비용(어디까지가 한 기능인가)이 있다.
- 여러 기능이 공유하는 코드는 `common`으로 빼되, `common`이 잡동사니 창고가 되지 않게 주기적으로 정리한다.
- 기능 간 직접 참조가 늘면 결합이 생긴다. 기능 간 통신은 서비스 인터페이스나 이벤트로 최소화한다.

### 1.3 선택 가이드

| 상황 | 권장 |
| --- | --- |
| 튜토리얼·PoC·클래스 5~10개 | by-layer도 무방 |
| 실무 서비스, 기능이 계속 늘어남 | **by-feature** |
| 여러 팀/향후 모듈 분리 예상 | **by-feature** (+ 멀티모듈, 4장) |

> 핵심: 컴포넌트 스캔 루트(`@SpringBootApplication`)는 항상 최상위 패키지에 둔다. 두 방식 모두 이 제약은 동일하다.

---

## 2. 설정 외부화 전략

Spring Boot는 여러 소스에서 설정을 읽고 우선순위대로 덮어쓴다(높을수록 우선):
커맨드라인 인자 > `SPRING_APPLICATION_JSON` > OS 환경변수/시스템 프로퍼티 > `application-{profile}.yml` > `application.yml` > `@ConfigurationProperties` 기본값 등.

### 2.1 `@ConfigurationProperties` — 타입 세이프 바인딩

관련 설정을 하나의 타입으로 묶어 바인딩한다. `@Value` 산발 사용보다 유지보수·검증·IDE 지원에 유리하다.

```yaml
# application.yml
app:
  mail:
    from: no-reply@example.com
    retry:
      max-attempts: 3
      backoff: 2s          # Duration 자동 파싱
    recipients:            # List 바인딩
      - ops@example.com
      - dev@example.com
```

```java
package com.example.app.common.config;

import java.time.Duration;
import java.util.List;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.Min;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties(prefix = "app.mail")
public record MailProperties(
        @Email String from,
        Retry retry,
        List<String> recipients
) {
    public record Retry(@Min(1) int maxAttempts, Duration backoff) {}
}
```

등록 방법(둘 중 하나):

```java
// 방법 A: 스캔 (권장) — 메인 클래스에 한 번만
@SpringBootApplication
@ConfigurationPropertiesScan
public class AppApplication { ... }
```

```java
// 방법 B: 개별 등록
@EnableConfigurationProperties(MailProperties.class)
@Configuration
public class MailConfig { ... }
```

주입:

```java
@Service
@RequiredArgsConstructor
public class MailService {
    private final MailProperties mailProperties;   // 생성자 주입
}
```

**Record(불변) vs @ConstructorBinding:** Boot 3.x에서는 record나 단일 생성자를 가진 클래스면 `@ConstructorBinding` 어노테이션 없이도 생성자 바인딩이 적용된다. 불변 record를 권장한다.

### 2.2 프로파일별 오버라이드

- 공통값은 `application.yml`, 환경별 차이만 `application-{profile}.yml`에 둔다(전체 복붙 금지, **차이만** 오버라이드).
- 여러 프로파일 동시 활성: `--spring.profiles.active=prod,metrics`.
- 프로파일 그룹으로 묶기:

```yaml
# application.yml
spring:
  profiles:
    group:
      prod: "prod,metrics,cache"   # prod 활성화 시 metrics·cache도 함께
```

- 단일 파일 안에서 문서 분리(`---` + `spring.config.activate.on-profile`)도 가능하나, 파일 분리(`application-dev.yml`)가 더 읽기 쉽다.

```yaml
# 단일 파일 다중 문서 예
spring:
  config:
    activate:
      on-profile: dev
logging:
  level:
    root: DEBUG
---
spring:
  config:
    activate:
      on-profile: prod
logging:
  level:
    root: WARN
```

### 2.3 시크릿 관리

원칙: **저장소에는 시크릿 평문을 절대 넣지 않는다.** yml에는 placeholder만 두고 주입한다.

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
app:
  jwt:
    secret: ${JWT_SECRET}
```

주입 경로(환경에 맞게 택1):
- **환경변수** — 가장 이식성 높음. `DB_PASSWORD`(kebab/dot은 `_`, 대문자로 relaxed binding: `app.jwt.secret` → `APP_JWT_SECRET`).
- **로컬 개발**: `application-local.yml`(gitignore) 또는 `.env` + 실행 스크립트. 커밋 금지.
- **컨테이너/오케스트레이션**: Docker/K8s secret, 클라우드 파라미터/시크릿 매니저(AWS SSM/Secrets Manager, GCP Secret Manager, HashiCorp Vault) → 환경변수나 마운트 파일로 주입.
- **Spring Cloud Config / Vault** 연동도 가능(별도 의존성).

기본 placeholder(예: eGov 샘플키, 빈 비밀번호)와 실제 운영 시크릿을 구분한다. 운영 시크릿은 반드시 외부 주입.

---

## 3. 로깅 전략

### 3.1 기본

- starter는 SLF4J API + Logback 구현을 포함. 추가 의존성 없이 `LoggerFactory` 또는 Lombok `@Slf4j` 사용.
- 코드에서는 항상 SLF4J API에 의존하고 구현(Logback)에 직접 의존하지 않는다.

```java
@Slf4j
@Service
public class OrderService {
    public void cancel(Long id) {
        log.info("cancel order id={}", id);          // 파라미터 플레이스홀더 — 문자열 연결 금지
        log.debug("cancel detail {}", () -> heavy()); // 무거운 계산은 조건부
    }
}
```

### 3.2 레벨·패턴 (application.yml)

```yaml
logging:
  level:
    root: INFO
    com.example.app: DEBUG
    org.springframework.web: INFO
    org.hibernate.SQL: DEBUG
    org.hibernate.orm.jdbc.bind: TRACE   # 바인딩 파라미터 값 (개발용)
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"
  file:
    name: logs/app.log
  logback:
    rollingpolicy:
      max-file-size: 10MB
      max-history: 7
      total-size-cap: 200MB
```

### 3.3 `logback-spring.xml` (프로파일별·구조화 로깅)

세밀한 제어(프로파일별 appender, JSON 로깅 등)가 필요하면 `src/main/resources/logback-spring.xml`을 둔다(`-spring` 접미사여야 Boot 프로파일/프로퍼티 지원).

```xml
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>

    <springProfile name="dev">
        <root level="DEBUG">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>

    <springProfile name="prod">
        <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
            <file>logs/app.log</file>
            <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
                <fileNamePattern>logs/app-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
                <maxFileSize>10MB</maxFileSize>
                <maxHistory>30</maxHistory>
            </rollingPolicy>
            <encoder>
                <pattern>%d{ISO8601} %-5level [%thread] %logger - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="FILE"/>
        </root>
    </springProfile>
</configuration>
```

### 3.4 운영 팁

- 운영 로그 파일(`logs/`, `*.log`)은 `.gitignore`에 넣는다.
- 중앙 로그 수집(ELK/Loki/CloudWatch)을 쓸 땐 JSON 구조화 로깅(`logstash-logback-encoder` 등)을 고려한다.
- 요청 추적을 위해 MDC(traceId/requestId)를 필터에서 심고 패턴에 `%X{traceId}`로 출력한다. Micrometer Tracing으로 자동화 가능.
- 개인정보·시크릿을 로그에 남기지 않는다(마스킹).

---

## 4. 멀티모듈 개요

프로젝트가 커지면 단일 모듈을 여러 Gradle/Maven 모듈로 나눈다. 초반부터 과하게 나누지 말고, 명확한 경계가 생겼을 때 도입한다.

### 4.1 전형적 레이아웃

```
app/                      # 루트 (빌드 애그리게이터)
├── settings.gradle       # (Maven이면 부모 pom의 <modules>)
├── app-domain/           # 엔티티·도메인 로직 (프레임워크 의존 최소)
├── app-core/             # 공용 유틸·공통 예외·설정 프로퍼티
├── app-api/              # 웹/REST 진입점 (@SpringBootApplication 여기)
└── app-batch/            # 배치/스케줄러 (선택, 별도 실행 모듈)
```

### 4.2 Gradle 멀티모듈 뼈대

```groovy
// settings.gradle
rootProject.name = 'app'
include 'app-domain', 'app-core', 'app-api', 'app-batch'
```

```groovy
// 루트 build.gradle — 공통 설정을 subprojects로
plugins {
    id 'org.springframework.boot' version '3.5.4' apply false
    id 'io.spring.dependency-management' version '1.1.6'
}

subprojects {
    apply plugin: 'java'
    apply plugin: 'io.spring.dependency-management'
    group = 'com.example'
    version = '0.0.1-SNAPSHOT'
    java { toolchain { languageVersion = JavaLanguageVersion.of(17) } }
    repositories { mavenCentral() }
    dependencyManagement {
        imports { mavenBom "org.springframework.boot:spring-boot-dependencies:3.5.4" }
    }
}
```

```groovy
// app-api/build.gradle — 실행 가능 모듈만 boot 플러그인 적용
plugins { id 'org.springframework.boot' }
dependencies {
    implementation project(':app-domain')
    implementation project(':app-core')
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```

```groovy
// app-domain/build.gradle — 라이브러리 모듈은 bootJar 비활성, jar 활성
bootJar { enabled = false }
jar { enabled = true }
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
}
```

**포인트**
- **실행되는 모듈(app-api)에만** `org.springframework.boot` 플러그인을 적용해 fat jar를 만든다.
- 라이브러리 모듈(domain/core)은 `bootJar { enabled = false }`, `jar { enabled = true }`로 일반 jar를 만든다.
- 의존 방향은 단방향: `api → core → domain`. 순환 의존 금지.
- 컴포넌트 스캔은 `@SpringBootApplication`이 있는 모듈 패키지 기준이므로, 다른 모듈의 빈은 같은 베이스 패키지 하위에 두거나 `@ComponentScan`/auto-config로 명시적으로 포함시킨다.

### 4.3 Maven 멀티모듈 (요약)

- 부모 `pom.xml`(`<packaging>pom</packaging>`)에 `<modules>`로 자식 모듈 나열.
- 부모는 `spring-boot-starter-parent`를 상속하거나, `dependencyManagement`로 `spring-boot-dependencies` BOM import.
- `spring-boot-maven-plugin`은 실행 모듈(app-api)에서만 `repackage` 실행하도록 구성.

### 4.4 대안: Spring Modulith

물리적으로 모듈을 나누기 전에 논리적 경계만 강제하고 싶다면 **Spring Modulith**를 검토한다. 단일 배포(단일 jar)를 유지하면서 기능 모듈 간 경계·의존 규칙을 테스트로 검증하고 문서화한다. package-by-feature와 잘 어울린다.

---

## 5. 요약 원칙

1. **package-by-feature** — 실무 기본. 기능 내부에 web/service/domain/repository.
2. **설정 외부화** — 공통은 `application.yml`, 차이만 프로파일 파일로, 시크릿은 `${ENV}`로.
3. **`@ConfigurationProperties`(record)** — 관련 설정을 타입 세이프하게 묶고 `@Validated`로 검증.
4. **Logback + SLF4J** — 레벨은 yml, 세밀 제어는 `logback-spring.xml`, 운영 로그는 gitignore.
5. **멀티모듈은 필요할 때** — 실행 모듈에만 boot 플러그인, 단방향 의존. 그 전 단계로 Spring Modulith.
