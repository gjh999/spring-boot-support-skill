---
name: spring-boot-project
description: >-
  Spring Boot 프로젝트를 처음부터 시작하고 골격을 잡을 때 사용한다. 프로젝트 생성(start.spring.io/스타터 선택),
  표준 디렉터리·패키지 구조(package-by-feature), 빌드 설정(Maven/Gradle), application.yml·프로파일(dev/prod)·외부화 설정,
  레이어드 아키텍처(controller·service·repository), 실행·패키징·로깅·.gitignore 를 포함한다.
  "새 스프링 프로젝트 시작/골격/구조/설정/빌드" 요청 시 사용.
---

# Spring Boot 프로젝트 시작 & 골격 잡기

대상 스택: **Spring Boot 3.5.x / Java 17 / Jakarta EE(`jakarta.*`)**, Maven·Gradle 양쪽.
아래 예시의 `com.example.app`, 아티팩트명, 포트 등은 실제 프로젝트에 맞게 바꿔 쓴다.

> 핵심 원칙: (1) start.spring.io로 시작한다, (2) package-by-feature로 나눈다,
> (3) 설정은 프로파일로 나누고 시크릿은 환경변수로 뺀다, (4) 트랜잭션은 서비스에 둔다.

---

## 1. 프로젝트 생성

### 권장 방법: Spring Initializr (start.spring.io)

직접 `pom.xml`/`build.gradle`을 손으로 쓰지 말고 Initializr로 부트스트랩한다. BOM/버전 정합성을 자동으로 맞춰준다.

**권장 시작 의존성 세트**

| 의존성 | starter 이름 | 용도 |
| --- | --- | --- |
| Spring Web | `spring-boot-starter-web` | REST/MVC, 내장 Tomcat |
| Validation | `spring-boot-starter-validation` | `jakarta.validation` (Bean Validation) |
| Spring Data JPA | `spring-boot-starter-data-jpa` | ORM/Repository |
| Spring Security | `spring-boot-starter-security` | 인증·인가 |
| Actuator | `spring-boot-starter-actuator` | health/metrics/운영 엔드포인트 |
| Lombok | `org.projectlombok:lombok` | 보일러플레이트 축소 (optional, annotationProcessor) |
| DevTools | `spring-boot-devtools` | 자동 재시작(개발 전용, runtime/optional) |
| Test | `spring-boot-starter-test` | JUnit5·Mockito·AssertJ (test scope) |

DB 드라이버는 목적에 맞게 별도 추가: 개발/테스트 `com.h2database:h2`(runtime), 운영 `org.postgresql:postgresql` 또는 `com.mysql:mysql-connector-j`(runtime).

### curl로 생성하는 예시 (Maven)

```bash
curl https://start.spring.io/starter.zip \
  -d type=maven-project \
  -d language=java \
  -d bootVersion=3.5.4 \
  -d javaVersion=17 \
  -d groupId=com.example \
  -d artifactId=app \
  -d name=app \
  -d packageName=com.example.app \
  -d packaging=jar \
  -d dependencies=web,validation,data-jpa,security,actuator,lombok,devtools \
  -o app.zip
unzip app.zip -d app
```

Gradle 프로젝트는 `type=gradle-project`(Groovy DSL) 또는 `type=gradle-project-kotlin`(Kotlin DSL)으로 바꾼다.
사용 가능한 옵션/버전은 `curl https://start.spring.io` 로 확인한다.

---

## 2. 표준 디렉터리·패키지 구조

### package-by-feature (권장)

기능(도메인) 단위로 최상위 패키지를 나누고, 그 안에서 레이어를 둔다. 응집도가 높고 기능 단위로 이동/삭제가 쉽다.

```
com.example.app
├── AppApplication.java          # @SpringBootApplication (루트 패키지 — 모든 하위를 컴포넌트 스캔)
├── order/
│   ├── web/        OrderController.java, dto/OrderRequest.java, dto/OrderResponse.java
│   ├── service/    OrderService.java
│   ├── domain/     Order.java (엔티티), OrderStatus.java
│   └── repository/ OrderRepository.java
├── member/
│   ├── web/ …  service/ …  domain/ …  repository/ …
└── common/                      # 여러 기능이 공유 (교차 관심사)
    ├── config/     SecurityConfig.java, JpaConfig.java, WebConfig.java
    ├── exception/  GlobalExceptionHandler.java, BusinessException.java
    └── support/    공용 유틸/응답 래퍼 등
```

```
src/main/java/com/example/app/...   # 위 트리
src/main/resources/
├── application.yml
├── application-dev.yml
├── application-prod.yml
├── static/                          # 정적 리소스
├── templates/                       # 서버 렌더링(Thymeleaf 등) 사용 시
└── db/migration/                    # Flyway 사용 시 (V1__init.sql ...)
src/test/java/com/example/app/...
```

### package-by-layer (소규모/간단할 때만)

```
com.example.app
├── controller/  OrderController, MemberController
├── service/     OrderService, MemberService
├── domain/      Order, Member
└── repository/  OrderRepository, MemberRepository
```

- 장점: 시작이 단순, 파일 위치 예측 쉬움.
- 단점: 기능 하나 손대려면 여러 패키지를 오가야 함(응집도↓), 커질수록 controller/service 패키지가 비대해짐.
- **결론:** 실무 규모는 package-by-feature 권장. 아주 작은 예제/PoC만 by-layer.

### main 클래스 위치 (중요)

`@SpringBootApplication`이 붙은 클래스는 **루트 패키지(`com.example.app`)에 둔다.**
컴포넌트 스캔은 이 클래스 패키지 이하를 대상으로 하므로, 하위에 모든 기능 패키지가 있어야 자동 스캔된다.
루트보다 위로 올리거나 형제 패키지에 두면 빈이 스캔되지 않는다.

```java
package com.example.app;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class AppApplication {
    public static void main(String[] args) {
        SpringApplication.run(AppApplication.class, args);
    }
}
```

---

## 3. 빌드 설정

### Maven `pom.xml` 핵심 스니펫

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.4</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>app</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-boot-security-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

버전은 `spring-boot-starter-parent`가 BOM으로 관리하므로 starter마다 `<version>`을 쓰지 않는다.

### Gradle `build.gradle` (Groovy DSL) 핵심 스니펫

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.4'
    id 'io.spring.dependency-management' version '1.1.6'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'

    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    developmentOnly 'org.springframework.boot:spring-boot-devtools'
    runtimeOnly 'com.h2database:h2'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.springframework.security:spring-boot-security-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

Kotlin DSK(`build.gradle.kts`)를 쓸 경우 문법만 다르고 의존성 좌표는 동일하다.

---

## 4. 설정·프로파일

### `application.yml` 기본 구조 (공통)

```yaml
spring:
  application:
    name: app
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}   # 미지정 시 dev
  jpa:
    open-in-view: false                      # 권장: OSIV 끄기
    properties:
      hibernate:
        format_sql: true

server:
  port: 8080

management:
  endpoints:
    web:
      exposure:
        include: health,info                 # 필요한 것만 노출

logging:
  level:
    root: INFO
    com.example.app: DEBUG
```

### `application-dev.yml` (개발)

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:appdb;MODE=PostgreSQL;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: create-drop     # 개발 편의 (운영 금지)
    show-sql: true
  h2:
    console:
      enabled: true

logging:
  level:
    org.hibernate.SQL: DEBUG
```

### `application-prod.yml` (운영)

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}     # 반드시 환경변수 — 파일에 평문 금지
  jpa:
    hibernate:
      ddl-auto: validate         # 운영은 validate 또는 none (스키마는 Flyway/Liquibase로)
    show-sql: false

server:
  port: ${SERVER_PORT:8080}

logging:
  level:
    root: WARN
    com.example.app: INFO
```

### 프로파일 활성화 방법

```bash
# 실행 시 (권장)
java -jar app.jar --spring.profiles.active=prod
# 환경변수
export SPRING_PROFILES_ACTIVE=prod
# Maven/Gradle 개발 실행
mvn spring-boot:run -Dspring-boot.run.profiles=dev
./gradlew bootRun --args='--spring.profiles.active=dev'
```

### 외부화 설정 — `@ConfigurationProperties`

문자열 상수를 코드에 박지 말고 타입 세이프하게 바인딩한다.

```yaml
app:
  storage:
    bucket: my-bucket
    max-size-mb: 10
```

```java
@ConfigurationProperties(prefix = "app.storage")
public record StorageProperties(String bucket, int maxSizeMb) {}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan   // @ConfigurationProperties 자동 등록
public class AppApplication { ... }
```

**민감정보(비밀번호·API 키·토큰)는 yml에 평문으로 쓰지 않는다.** `${ENV_VAR}` 플레이스홀더로 환경변수/시크릿 매니저에서 주입하고, yml에는 placeholder만 남긴다.

---

## 5. 레이어드 아키텍처

의존 방향: **Controller → Service → Repository** (단방향, 역방향 금지).

| 레이어 | 책임 | 하면 안 되는 것 |
| --- | --- | --- |
| Controller (`web`) | HTTP 매핑, 요청 검증(`@Valid`), DTO ↔ 응답 변환 | 비즈니스 로직·트랜잭션·엔티티 직접 노출 |
| Service | 비즈니스 로직, **트랜잭션 경계(`@Transactional`)**, 여러 repository 조율 | HTTP/서블릿 개념 참조 |
| Repository | 영속성(CRUD·쿼리) | 비즈니스 규칙 |

**DTO 경계:** 엔티티(`domain`)를 컨트롤러 밖(요청/응답 JSON)으로 직접 노출하지 않는다. 요청은 `XxxRequest`, 응답은 `XxxResponse`로 매핑한다. Bean Validation은 요청 DTO에 붙인다.

```java
// web
@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderController {
    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> create(@Valid @RequestBody OrderRequest req) {
        return ResponseEntity.ok(orderService.create(req));
    }
}

// service — 트랜잭션은 여기
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)   // 클래스 기본: 읽기 전용
public class OrderService {
    private final OrderRepository orderRepository;

    @Transactional                // 쓰기 메서드만 오버라이드
    public OrderResponse create(OrderRequest req) {
        Order saved = orderRepository.save(req.toEntity());
        return OrderResponse.from(saved);
    }
}

// repository
public interface OrderRepository extends JpaRepository<Order, Long> {}
```

트랜잭션은 **서비스 메서드**에 둔다(컨트롤러·리포지토리 아님). 조회는 `readOnly = true`로 최적화한다.

---

## 6. 실행·패키징

```bash
# 개발 실행
mvn spring-boot:run
./gradlew bootRun

# 실행 가능 jar 패키징
mvn clean package                       # target/app-0.0.1-SNAPSHOT.jar
./gradlew clean bootJar                 # build/libs/app-0.0.1-SNAPSHOT.jar

# jar 실행 (프로파일 지정)
java -jar target/app-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod

# 테스트 스킵하고 빌드 (필요 시)
mvn clean package -DskipTests
./gradlew clean bootJar -x test
```

Spring Boot 플러그인이 만드는 jar는 의존성을 포함한 **실행 가능(fat) jar**라 별도 컨테이너 없이 `java -jar`로 뜬다.

---

## 7. 로깅·.gitignore

### 로깅

- 기본 백엔드는 **Logback**(추가 의존성 불필요). starter에 SLF4J + Logback 포함.
- 레벨은 `application.yml`의 `logging.level.<패키지>`로 조정한다(위 4장 참고).
- 파일 출력이 필요하면 `logging.file.name` 또는 `logback-spring.xml`(프로파일별 appender)을 쓴다.
- Lombok 사용 시 `@Slf4j`로 `log` 필드를 얻는다.

```yaml
logging:
  level:
    root: INFO
    com.example.app: DEBUG
    org.hibernate.SQL: DEBUG        # 개발 시 SQL 확인
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"
```

### 표준 `.gitignore`

```gitignore
# Build
target/
build/
!**/src/main/**/build/
!**/src/test/**/build/

# Logs
*.log
logs/

# IDE
.idea/
*.iml
.vscode/
.settings/
.classpath
.project

# OS
.DS_Store
Thumbs.db

# Secrets / local config — 커밋 금지
.env
.env.*
application-local.yml
*-secret*.yml
*.pem
*.key
*.p12
*.jks
```

`gradlew`/`gradle/wrapper/`, `mvnw`/`.mvn/wrapper/`(래퍼)는 **커밋한다**(제외하지 않음).

---

## 8. 체크리스트 (새 프로젝트 시작 시)

- [ ] start.spring.io로 생성했는가(수동 pom/gradle 지양)? Boot 3.5.x / Java 17 / Jakarta(`jakarta.*`) 확인
- [ ] `@SpringBootApplication` 클래스가 루트 패키지에 있는가?
- [ ] package-by-feature로 나눴는가(feature 하위에 web/service/domain/repository)?
- [ ] `application.yml` + `application-dev.yml` + `application-prod.yml` 분리, `spring.profiles.active` 기본값 설정?
- [ ] 시크릿(DB 비밀번호·키·토큰)을 `${ENV}` 로 외부화했는가(yml에 평문 없음)?
- [ ] 트랜잭션이 서비스 레이어에 있는가, 컨트롤러에 엔티티 노출 없이 DTO 경계를 뒀는가?
- [ ] 운영 프로파일 `ddl-auto`가 `validate`/`none`인가(스키마 변경은 Flyway/Liquibase)?
- [ ] Actuator 노출 엔드포인트를 필요한 것만(health/info) 제한했는가?
- [ ] `.gitignore`에 target/build, 로그, 시크릿/`.env` 포함? 래퍼는 커밋?
- [ ] `mvn spring-boot:run`/`bootRun`으로 뜨고, `clean package`/`bootJar`로 실행 가능 jar가 만들어지는가?
