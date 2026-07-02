---
name: spring-boot-component
description: >-
  Spring Boot 에 신규 기능(도메인) 컴포넌트를 스캐폴딩할 때 사용한다. Controller(REST)·Service(인터페이스+구현)·
  Repository(Spring Data JPA)·Entity·DTO·Mapper·검증(Bean Validation)·예외처리까지 레이어별로 일괄 생성하는
  표준 패턴을 제공한다. CRUD end-to-end. "새 기능/CRUD/엔티티/컨트롤러/서비스/리포지토리 만들기" 요청 시 사용.
---

# spring-boot-component — Spring Boot 도메인 컴포넌트 스캐폴딩

대상: Spring Boot 3.5.x · Java 17 · Jakarta EE(`jakarta.*`) · Spring Data JPA · Maven/Gradle.
아래 예제 도메인은 `Article`(게시글)이며, 그대로 복사해 도메인명만 바꾸면 컴파일된다.

전체 코드(모든 파일 한 세트)와 MapStruct 비교는 `references/spring-layered-crud.md` 참조.

---

## 0. 레이어 한눈에

```
  HTTP 요청/응답 (JSON)
        │
        ▼
┌──────────────────────┐   경계 DTO(record): 요청은 *Request, 응답은 *Response
│  Controller (@RestController)      @Valid 로 요청 검증, ResponseEntity 로 상태코드
└──────────┬───────────┘
           │  DTO ↔ (Mapper) ↔ Entity
           ▼
┌──────────────────────┐   비즈니스 규칙, 트랜잭션 경계(@Transactional)
│  Service (interface + @Service impl)   도메인 예외 던짐
└──────────┬───────────┘
           │  Entity
           ▼
┌──────────────────────┐   Spring Data JPA. 파생 쿼리/@Query
│  Repository (JpaRepository)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐   @Entity. DB 매핑 + 감사필드
│  Entity (JPA)
└──────────────────────┘
```

핵심 규칙:
- **Entity 는 절대 Controller 밖(HTTP 응답)으로 내보내지 않는다.** 항상 DTO 로 변환한다.
- **DTO ↔ Entity 변환은 Mapper 에 모은다.** Service 는 도메인 로직에 집중.
- **트랜잭션 경계는 Service.** 조회 메서드는 `@Transactional(readOnly = true)`.
- **컨트롤러는 얇게.** 검증·변환·상태코드만. 규칙 판단 금지.

---

## 1. 파일 위치·명명 — package-by-feature

기술 계층(controller/, service/, ...)이 아니라 **기능(도메인)별**로 묶는다. 응집도가 높고 이동/삭제가 쉽다.

```
com.example.app
└── article/                         ← feature 루트
    ├── web/
    │   └── ArticleController.java    @RestController
    ├── service/
    │   ├── ArticleService.java       interface
    │   └── ArticleServiceImpl.java   @Service 구현
    ├── domain/
    │   └── Article.java              @Entity
    ├── repository/
    │   └── ArticleRepository.java    JpaRepository
    ├── dto/
    │   ├── ArticleRequest.java       record (생성/수정 요청)
    │   └── ArticleResponse.java      record (응답)
    ├── mapper/
    │   └── ArticleMapper.java        DTO ↔ Entity
    └── exception/
        └── ArticleNotFoundException.java
```

명명 규칙:
- Entity = 단수 도메인명(`Article`). 테이블은 복수/스네이크(`articles`).
- Repository = `<Entity>Repository`, Service = `<Feature>Service`(+`Impl`).
- 요청 DTO = `<Feature>Request`, 응답 DTO = `<Feature>Response` (record).
- 컨트롤러 base path = 복수형 kebab(`/api/articles`).

---

## 2. 코드 패턴

### 2.1 Entity (JPA + 감사필드)

감사필드(`createdAt`/`updatedAt`)는 `@CreatedDate`/`@LastModifiedDate`. 활성화하려면
**메인 클래스(또는 @Configuration)에 `@EnableJpaAuditing` 필요**하고 Entity 에 `@EntityListeners(AuditingEntityListener.class)`.

```java
package com.example.app.article.domain;

import jakarta.persistence.*;
import java.time.Instant;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

@Entity
@Table(name = "articles")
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

    protected Article() { } // JPA 요구: 기본 생성자(protected)

    public Article(String title, String content, String author) {
        this.title = title;
        this.content = content;
        this.author = author;
    }

    // 도메인 행위: 수정 로직을 엔티티 안에 둔다(setter 남발 금지)
    public void update(String title, String content) {
        this.title = title;
        this.content = content;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public String getContent() { return content; }
    public String getAuthor() { return author; }
    public Instant getCreatedAt() { return createdAt; }
    public Instant getUpdatedAt() { return updatedAt; }
}
```

```java
// 메인 클래스에 1회
@SpringBootApplication
@EnableJpaAuditing
public class Application { public static void main(String[] a){ SpringApplication.run(Application.class, a);} }
```

### 2.2 Repository (파생 쿼리 + @Query)

```java
package com.example.app.article.repository;

import com.example.app.article.domain.Article;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface ArticleRepository extends JpaRepository<Article, Long> {

    // 파생 쿼리: 메서드명으로 쿼리 생성
    List<Article> findByAuthor(String author);

    Page<Article> findByAuthor(String author, Pageable pageable);

    boolean existsByTitle(String title);

    // JPQL: 부분검색 (대소문자 무시)
    @Query("select a from Article a where lower(a.title) like lower(concat('%', :kw, '%'))")
    Page<Article> searchByTitle(@Param("kw") String keyword, Pageable pageable);
}
```

### 2.3 Service (인터페이스 + 구현, 트랜잭션)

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
@Transactional(readOnly = true)  // 클래스 기본: 읽기전용. 쓰기 메서드만 override
public class ArticleServiceImpl implements ArticleService {

    private final ArticleRepository repository;
    private final ArticleMapper mapper;

    // 생성자 주입(권장). 단일 생성자면 @Autowired 생략 가능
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
        Article article = repository.findById(id)
                .orElseThrow(() -> new ArticleNotFoundException(id));
        return mapper.toResponse(article);
    }

    @Override
    public Page<ArticleResponse> list(Pageable pageable) {
        return repository.findAll(pageable).map(mapper::toResponse);
    }

    @Override
    @Transactional
    public ArticleResponse update(Long id, ArticleRequest request) {
        Article article = repository.findById(id)
                .orElseThrow(() -> new ArticleNotFoundException(id));
        article.update(request.title(), request.content()); // 더티체킹으로 자동 UPDATE
        return mapper.toResponse(article);
    }

    @Override
    @Transactional
    public void delete(Long id) {
        if (!repository.existsById(id)) {
            throw new ArticleNotFoundException(id);
        }
        repository.deleteById(id);
    }
}
```

### 2.4 DTO (record) + Mapper

```java
package com.example.app.article.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

// 요청: 검증 애너테이션은 요청 DTO 에 붙인다
public record ArticleRequest(
        @NotBlank @Size(max = 200) String title,
        @NotBlank String content,
        @NotBlank @Size(max = 100) String author
) { }
```

```java
package com.example.app.article.dto;

import java.time.Instant;

// 응답: 노출할 필드만. Entity 를 그대로 반환하지 않는다
public record ArticleResponse(
        Long id, String title, String content, String author,
        Instant createdAt, Instant updatedAt
) { }
```

```java
package com.example.app.article.mapper;

import com.example.app.article.domain.Article;
import com.example.app.article.dto.ArticleRequest;
import com.example.app.article.dto.ArticleResponse;
import org.springframework.stereotype.Component;

// 수동 매핑: 의존성 없고 명시적. 필드가 많아지면 MapStruct 로 대체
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

> **MapStruct 대안**: 필드가 많거나 매핑이 반복적이면 `@Mapper(componentModel = "spring")` 인터페이스로 대체.
> 컴파일 타임 코드 생성이라 리플렉션 없음. `references/spring-layered-crud.md` 에 비교 표.

### 2.5 REST Controller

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
                                                   UriComponentsBuilder uriBuilder) {
        ArticleResponse created = service.create(request);
        URI location = uriBuilder.path("/api/articles/{id}")
                .buildAndExpand(created.id()).toUri();
        return ResponseEntity.created(location).body(created); // 201 + Location
    }

    @GetMapping("/{id}")
    public ResponseEntity<ArticleResponse> get(@PathVariable Long id) {
        return ResponseEntity.ok(service.get(id)); // 200
    }

    @GetMapping
    public ResponseEntity<Page<ArticleResponse>> list(
            @PageableDefault(size = 20, sort = "createdAt") Pageable pageable) {
        return ResponseEntity.ok(service.list(pageable)); // 200
    }

    @PutMapping("/{id}")
    public ResponseEntity<ArticleResponse> update(@PathVariable Long id,
                                                  @Valid @RequestBody ArticleRequest request) {
        return ResponseEntity.ok(service.update(id, request)); // 200
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build(); // 204
    }
}
```

의존성(둘 중 하나):

```xml
<!-- Maven -->
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-validation</artifactId></dependency>
```

```groovy
// Gradle
implementation 'org.springframework.boot:spring-boot-starter-web'
implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
implementation 'org.springframework.boot:spring-boot-starter-validation'
```

---

## 3. 검증 (Bean Validation)

- 제약은 **요청 DTO** 에 선언하고, 컨트롤러 파라미터에 `@Valid`. 실패 시 `MethodArgumentNotValidException`(400).
- 자주 쓰는 제약: `@NotNull`(null 금지), `@NotBlank`(문자열 공백 금지), `@NotEmpty`(컬렉션),
  `@Size(min,max)`, `@Min`/`@Max`, `@Positive`, `@Email`, `@Pattern`, `@Past`/`@Future`.
- **중첩 객체**는 필드에 `@Valid` 를 다시 붙여야 재귀 검증된다.

**검증 그룹**(생성 vs 수정에서 규칙이 다를 때):

```java
public interface Create {}
public interface Update {}

public record ArticleRequest(
        @Null(groups = Create.class)                 // 생성 시 id 는 null 이어야
        @NotNull(groups = Update.class) Long id,     // 수정 시 id 필수
        @NotBlank @Size(max = 200) String title,
        @NotBlank String content,
        @NotBlank String author
) { }

// 컨트롤러: @Validated(그룹) 사용 — @Valid 가 아니라 @Validated
@PostMapping
public ResponseEntity<ArticleResponse> create(
        @Validated(Create.class) @RequestBody ArticleRequest req, ...) { ... }
```

**커스텀 제약**(예: 금칙어):

```java
@Target(ElementType.FIELD) @Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = NoForbiddenWordValidator.class)
public @interface NoForbiddenWord {
    String message() default "금칙어가 포함되어 있습니다";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class NoForbiddenWordValidator implements ConstraintValidator<NoForbiddenWord, String> {
    private static final java.util.Set<String> BAD = java.util.Set.of("금칙1", "금칙2");
    @Override public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value == null || BAD.stream().noneMatch(value::contains);
    }
}
```

---

## 4. 예외처리 연동

Service 에서 **도메인 예외**를 던진다. 전역 `@RestControllerAdvice` 핸들러는 **spring-boot-rest-api 스킬**에서 정의한다.

```java
package com.example.app.article.exception;

public class ArticleNotFoundException extends RuntimeException {
    public ArticleNotFoundException(Long id) {
        super("Article not found: id=" + id);
    }
}
```

전역 핸들러가 없다면 임시로 `@ResponseStatus(HttpStatus.NOT_FOUND)` 를 예외에 붙여 404 로 매핑할 수 있으나,
운영에서는 **RFC 7807 `ProblemDetail`** 을 반환하는 전역 핸들러(spring-boot-rest-api 스킬) 사용을 권장한다.

---

## 5. 페이징·정렬

- 컨트롤러 파라미터로 `Pageable` 을 받으면 `?page=0&size=20&sort=createdAt,desc` 를 자동 바인딩한다.
- `@PageableDefault(size, sort)` 로 기본값 지정.
- Service/Repository 는 `Page<Article>` 을 받아 `.map(mapper::toResponse)` 로 `Page<ArticleResponse>` 반환(엔티티 노출 방지).
- 정렬 필드는 **엔티티 필드명** 기준(`createdAt`). 화이트리스트로 제한하고 싶으면 Service 에서 허용 필드만 매핑.

```java
// 요청 예:  GET /api/articles?page=0&size=10&sort=title,asc
Page<ArticleResponse> page = repository.findAll(pageable).map(mapper::toResponse);
// 응답 JSON: content[], totalElements, totalPages, number, size, first, last ...
```

---

## 6. 생성 후 정합성 점검 체크리스트

- [ ] **컴파일**: `mvn -q compile` / `./gradlew compileJava` 통과. import 는 `jakarta.*`(javax 아님).
- [ ] **감사필드**: 메인에 `@EnableJpaAuditing`, 엔티티에 `@EntityListeners(AuditingEntityListener.class)` 둘 다 있는지.
- [ ] **트랜잭션**: 쓰기 메서드(create/update/delete)에 `@Transactional`, 클래스는 `readOnly=true` 기본.
- [ ] **엔티티 비노출**: 컨트롤러 반환 타입이 DTO(`*Response`)인지. Entity 직접 반환 금지.
- [ ] **검증**: 요청 DTO 에 제약 + 컨트롤러에 `@Valid`. `spring-boot-starter-validation` 의존성 존재.
- [ ] **상태코드**: 생성 201(+Location), 조회/수정 200, 삭제 204, 없음 404.
- [ ] **엔드포인트 동작**: `curl`로 create→get→list→update→delete 순환 확인(201→200→200→200→204).
- [ ] **N+1**: 연관 로딩이 있으면 `@EntityGraph`/fetch join 확인.
- [ ] **DTO 매핑 누락**: 새 필드 추가 시 Mapper 양방향 반영했는지.

```bash
# 스모크 테스트
curl -sS -XPOST localhost:8080/api/articles -H 'Content-Type: application/json' \
  -d '{"title":"t","content":"c","author":"me"}' -i           # 201 + Location
curl -sS localhost:8080/api/articles/1                          # 200
curl -sS 'localhost:8080/api/articles?page=0&size=10'           # 200 Page
curl -sS -XDELETE localhost:8080/api/articles/1 -i              # 204
```
