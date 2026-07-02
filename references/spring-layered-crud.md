# Spring Boot 3.5 계층형 CRUD — 완전 참조 (한 도메인 전체 코드)

대상 스택: **Spring Boot 3.5.x · Java 17 · Jakarta EE(`jakarta.*`) · Spring Data JPA · Maven/Gradle**.
이 문서는 `spring-boot-component` 스킬의 딥 레퍼런스다. 아래 코드는 **그대로 붙여 컴파일**된다(도메인 = `Article`).

---

## 1. package-by-feature 트리 (전체)

```
com.example.app
├── Application.java                       @SpringBootApplication + @EnableJpaAuditing
└── article/
    ├── web/ArticleController.java          @RestController
    ├── service/
    │   ├── ArticleService.java             interface
    │   └── ArticleServiceImpl.java         @Service
    ├── domain/Article.java                 @Entity
    ├── repository/ArticleRepository.java   JpaRepository
    ├── dto/
    │   ├── ArticleRequest.java             record + Bean Validation
    │   └── ArticleResponse.java            record
    ├── mapper/ArticleMapper.java           수동 매핑(@Component)  ── 또는 MapStruct(§9)
    └── exception/ArticleNotFoundException.java
```

package-by-feature 를 쓰는 이유:
- 한 기능의 모든 파일이 한 폴더 → 읽기/이동/삭제가 원자적.
- 계층별(`controller/`, `service/`) 로 흩어지면 기능 하나 파악에 여러 폴더를 오간다.
- 기능 간 결합을 패키지 경계로 눈에 보이게 만든다(다른 feature 의 `domain` 을 직접 참조하면 냄새).

---

## 2. 의존성

### Maven `pom.xml` (발췌)

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.0</version>
    <relativePath/>
</parent>

<properties>
    <java.version>17</java.version>
</properties>

<dependencies>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-validation</artifactId></dependency>
    <dependency><groupId>com.h2database</groupId><artifactId>h2</artifactId><scope>runtime</scope></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope></dependency>
</dependencies>
```

### Gradle `build.gradle` (발췌)

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.0'
    id 'io.spring.dependency-management' version '1.1.6'
}
java { sourceCompatibility = '17' }

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    runtimeOnly    'com.h2database:h2'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

### `application.yml` (개발용 H2)

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:appdb;DB_CLOSE_DELAY=-1
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: update      # 운영은 none + Flyway/Liquibase 권장
    open-in-view: false     # 지연로딩 함정 방지 위해 꺼두는 것을 권장
    properties:
      hibernate.format_sql: true
```

---

## 3. Application

```java
package com.example.app;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@SpringBootApplication
@EnableJpaAuditing            // @CreatedDate / @LastModifiedDate 활성화에 필수
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

---

## 4. Entity

```java
package com.example.app.article.domain;

import jakarta.persistence.*;
import java.time.Instant;
import java.util.Objects;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

@Entity
@Table(name = "articles",
       indexes = @Index(name = "idx_articles_author", columnList = "author"))
@EntityListeners(AuditingEntityListener.class)
public class Article {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String title;

    @Lob
    @Column(nullable = false)
    private String content;

    @Column(nullable = false, length = 100)
    private String author;

    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    @Version                 // 낙관적 락(동시수정 충돌 감지). 선택
    private Long version;

    protected Article() { }  // JPA: 인자 없는 기본 생성자 필요

    public Article(String title, String content, String author) {
        this.title = title;
        this.content = content;
        this.author = author;
    }

    public void update(String title, String content) {  // 도메인 행위
        this.title = title;
        this.content = content;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public String getContent() { return content; }
    public String getAuthor() { return author; }
    public Instant getCreatedAt() { return createdAt; }
    public Instant getUpdatedAt() { return updatedAt; }

    // equals/hashCode 는 식별자 기반(영속 후). 미영속 시 id=null 주의
    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Article other)) return false;
        return id != null && id.equals(other.id);
    }
    @Override public int hashCode() { return Objects.hashCode(id); }
}
```

**감사 필드 주의**: `@EnableJpaAuditing`(설정) + `@EntityListeners(AuditingEntityListener.class)`(엔티티) **둘 다** 필요.
하나라도 없으면 `createdAt`/`updatedAt` 이 채워지지 않아 `nullable=false` 제약에서 INSERT 가 실패한다.

---

## 5. Repository

```java
package com.example.app.article.repository;

import com.example.app.article.domain.Article;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface ArticleRepository extends JpaRepository<Article, Long> {

    List<Article> findByAuthor(String author);                       // 파생 쿼리
    Page<Article> findByAuthor(String author, Pageable pageable);    // 파생 + 페이징
    Optional<Article> findByTitle(String title);
    boolean existsByTitle(String title);

    @Query("select a from Article a where lower(a.title) like lower(concat('%', :kw, '%'))")
    Page<Article> searchByTitle(@Param("kw") String keyword, Pageable pageable);

    // 네이티브 쿼리가 필요하면:
    @Query(value = "select * from articles where author = :author", nativeQuery = true)
    List<Article> findByAuthorNative(@Param("author") String author);
}
```

파생 쿼리 키워드: `findBy`, `And`/`Or`, `Between`, `LessThan`/`GreaterThan`, `Like`/`Containing`,
`In`, `OrderBy...Desc`, `IgnoreCase`, `existsBy`, `countBy`, `deleteBy`.

---

## 6. Service

```java
package com.example.app.article.service;

import com.example.app.article.dto.ArticleRequest;
import com.example.app.article.dto.ArticleResponse;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

public interface ArticleService {
    ArticleResponse create(ArticleRequest request);
    ArticleResponse get(Long id);
    Page<ArticleResponse> list(Pageable pageable);
    Page<ArticleResponse> search(String keyword, Pageable pageable);
    ArticleResponse update(Long id, ArticleRequest request);
    void delete(Long id);
}
```

```java
package com.example.app.article.service;

import com.example.app.article.domain.Article;
import com.example.app.article.dto.ArticleRequest;
import com.example.app.article.dto.ArticleResponse;
import com.example.app.article.exception.ArticleNotFoundException;
import com.example.app.article.mapper.ArticleMapper;
import com.example.app.article.repository.ArticleRepository;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional(readOnly = true)
public class ArticleServiceImpl implements ArticleService {

    private final ArticleRepository repository;
    private final ArticleMapper mapper;

    public ArticleServiceImpl(ArticleRepository repository, ArticleMapper mapper) {
        this.repository = repository;
        this.mapper = mapper;
    }

    @Override
    @Transactional
    public ArticleResponse create(ArticleRequest request) {
        Article saved = repository.save(mapper.toEntity(request));
        return mapper.toResponse(saved);
    }

    @Override
    public ArticleResponse get(Long id) {
        return mapper.toResponse(findOrThrow(id));
    }

    @Override
    public Page<ArticleResponse> list(Pageable pageable) {
        return repository.findAll(pageable).map(mapper::toResponse);
    }

    @Override
    public Page<ArticleResponse> search(String keyword, Pageable pageable) {
        return repository.searchByTitle(keyword, pageable).map(mapper::toResponse);
    }

    @Override
    @Transactional
    public ArticleResponse update(Long id, ArticleRequest request) {
        Article article = findOrThrow(id);
        article.update(request.title(), request.content()); // 더티체킹 → flush 시 UPDATE
        return mapper.toResponse(article);
    }

    @Override
    @Transactional
    public void delete(Long id) {
        if (!repository.existsById(id)) throw new ArticleNotFoundException(id);
        repository.deleteById(id);
    }

    private Article findOrThrow(Long id) {
        return repository.findById(id).orElseThrow(() -> new ArticleNotFoundException(id));
    }
}
```

트랜잭션 규칙:
- 클래스 기본 `readOnly = true`, 쓰기 메서드만 `@Transactional` 로 덮어쓴다.
- 프록시 기반이라 **같은 빈 내부의 `this.method()` 호출은 트랜잭션이 안 걸린다**(self-invocation 함정).
- `RuntimeException`/`Error` 는 기본 롤백, **체크 예외는 기본 롤백 안 됨** → 필요 시 `rollbackFor` 지정.

---

## 7. DTO + 검증

```java
package com.example.app.article.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record ArticleRequest(
        @NotBlank(message = "제목은 필수입니다")
        @Size(max = 200, message = "제목은 200자 이하")
        String title,

        @NotBlank(message = "본문은 필수입니다")
        String content,

        @NotBlank(message = "작성자는 필수입니다")
        @Size(max = 100)
        String author
) { }
```

```java
package com.example.app.article.dto;

import java.time.Instant;

public record ArticleResponse(
        Long id, String title, String content, String author,
        Instant createdAt, Instant updatedAt
) { }
```

---

## 8. Mapper (수동)

```java
package com.example.app.article.mapper;

import com.example.app.article.domain.Article;
import com.example.app.article.dto.ArticleRequest;
import com.example.app.article.dto.ArticleResponse;
import org.springframework.stereotype.Component;

@Component
public class ArticleMapper {

    public Article toEntity(ArticleRequest req) {
        return new Article(req.title(), req.content(), req.author());
    }

    public ArticleResponse toResponse(Article a) {
        return new ArticleResponse(
                a.getId(), a.getTitle(), a.getContent(), a.getAuthor(),
                a.getCreatedAt(), a.getUpdatedAt());
    }
}
```

---

## 9. MapStruct vs 수동 매핑

MapStruct 는 컴파일 타임에 매퍼 구현을 생성한다(리플렉션 없음, 타입 안전).

```java
// build: annotationProcessor 'org.mapstruct:mapstruct-processor:1.6.3'
//        implementation      'org.mapstruct:mapstruct:1.6.3'
package com.example.app.article.mapper;

import com.example.app.article.domain.Article;
import com.example.app.article.dto.ArticleRequest;
import com.example.app.article.dto.ArticleResponse;
import org.mapstruct.Mapper;

@Mapper(componentModel = "spring")   // 스프링 빈으로 등록 → 주입 가능
public interface ArticleMapper {
    ArticleResponse toResponse(Article article);      // 이름 같은 필드 자동 매핑
    // record 생성자 매핑: MapStruct 1.6+ 은 @Mapping 으로 필드 지정 가능
}
```

| 항목 | 수동 매핑(@Component) | MapStruct |
| --- | --- | --- |
| 추가 의존성 | 없음 | mapstruct + processor |
| 코드량 | 필드 많으면 장황 | 인터페이스만, 구현 자동생성 |
| 성능 | 직접 호출(빠름) | 생성 코드=직접 호출(동일하게 빠름) |
| 타입 안전 | 수동 보장 | 컴파일 타임 검증(누락 필드 경고) |
| 디버깅 | 코드 그대로 | 생성 파일(`target/generated-sources`) 확인 |
| 커스텀 로직 | 자유 | `@Mapping`/`default` 메서드/`@AfterMapping` |
| 권장 상황 | 필드 적음, 의존성 최소화 | 필드 많음/DTO 다양/변환 반복 |

기본 지침: **작은 도메인은 수동, 필드가 많거나 매퍼가 여러 개면 MapStruct.** 프로젝트 내 혼용은 피한다.

---

## 10. Controller

```java
package com.example.app.article.web;

import com.example.app.article.dto.ArticleRequest;
import com.example.app.article.dto.ArticleResponse;
import com.example.app.article.service.ArticleService;
import jakarta.validation.Valid;
import java.net.URI;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.util.UriComponentsBuilder;

@RestController
@RequestMapping("/api/articles")
public class ArticleController {

    private final ArticleService service;

    public ArticleController(ArticleService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<ArticleResponse> create(@Valid @RequestBody ArticleRequest request,
                                                   UriComponentsBuilder uri) {
        ArticleResponse created = service.create(request);
        URI location = uri.path("/api/articles/{id}").buildAndExpand(created.id()).toUri();
        return ResponseEntity.created(location).body(created);   // 201
    }

    @GetMapping("/{id}")
    public ResponseEntity<ArticleResponse> get(@PathVariable Long id) {
        return ResponseEntity.ok(service.get(id));               // 200
    }

    @GetMapping
    public ResponseEntity<Page<ArticleResponse>> list(
            @RequestParam(required = false) String keyword,
            @PageableDefault(size = 20, sort = "createdAt") Pageable pageable) {
        Page<ArticleResponse> page = (keyword == null || keyword.isBlank())
                ? service.list(pageable)
                : service.search(keyword, pageable);
        return ResponseEntity.ok(page);                          // 200
    }

    @PutMapping("/{id}")
    public ResponseEntity<ArticleResponse> update(@PathVariable Long id,
                                                  @Valid @RequestBody ArticleRequest request) {
        return ResponseEntity.ok(service.update(id, request));   // 200
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();               // 204
    }
}
```

---

## 11. 예외 + 전역 핸들러 (참고)

```java
package com.example.app.article.exception;

public class ArticleNotFoundException extends RuntimeException {
    public ArticleNotFoundException(Long id) {
        super("Article not found: id=" + id);
    }
}
```

전역 핸들러(RFC 7807 `ProblemDetail`) — 정식 버전은 **spring-boot-rest-api 스킬** 참조. 최소 예시:

```java
package com.example.app.common.web;

import com.example.app.article.exception.ArticleNotFoundException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ArticleNotFoundException.class)
    public ProblemDetail handleNotFound(ArticleNotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException e) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        pd.setDetail("검증 실패");
        pd.setProperty("errors", e.getBindingResult().getFieldErrors().stream()
                .map(fe -> fe.getField() + ": " + fe.getDefaultMessage()).toList());
        return pd;
    }
}
```

---

## 12. 최소 슬라이스 테스트 (참고)

```java
@WebMvcTest(ArticleController.class)
class ArticleControllerTest {

    @Autowired MockMvc mvc;
    @MockitoBean ArticleService service;   // Spring Boot 3.4+ : @MockBean 대체

    @Test
    void create_returns201() throws Exception {
        given(service.create(any())).willReturn(
            new ArticleResponse(1L, "t", "c", "me", Instant.now(), Instant.now()));

        mvc.perform(post("/api/articles").contentType(MediaType.APPLICATION_JSON)
                .content("{\"title\":\"t\",\"content\":\"c\",\"author\":\"me\"}"))
           .andExpect(status().isCreated())
           .andExpect(header().exists("Location"))
           .andExpect(jsonPath("$.id").value(1));
    }

    @Test
    void create_blankTitle_returns400() throws Exception {
        mvc.perform(post("/api/articles").contentType(MediaType.APPLICATION_JSON)
                .content("{\"title\":\"\",\"content\":\"c\",\"author\":\"me\"}"))
           .andExpect(status().isBadRequest());
    }
}
```

> Spring Boot 3.4+ 는 `@MockBean`/`@SpyBean` 이 deprecated → `@MockitoBean`/`@MockitoSpyBean`(org.springframework.test.context.bean.override.mockito) 사용.

---

## 13. 흔한 함정 체크리스트

- `javax.*` import → **`jakarta.*`** (Boot 3 필수).
- 감사필드가 null → `@EnableJpaAuditing` **또는** `@EntityListeners` 누락.
- 트랜잭션이 안 걸림 → self-invocation, 또는 `public` 아닌 메서드, 또는 클래스가 프록시 대상 아님.
- 지연로딩 `LazyInitializationException` → 트랜잭션 밖에서 접근. `open-in-view: false` 로 조기 노출, fetch join/`@EntityGraph` 로 해결.
- Entity 를 JSON 으로 직접 반환 → 순환참조/과다노출. 항상 DTO.
- 정렬 파라미터로 임의 필드 허용 → 화이트리스트로 제한.
- `ddl-auto: update` 를 운영에 사용 → Flyway/Liquibase 로 마이그레이션 관리.
```
