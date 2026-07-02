# Spring Boot REST API — 심화 레퍼런스

`SKILL.md`(spring-boot-rest-api)의 보조 자료. Spring Boot 3.5.x / Java 17 / Jakarta / springdoc-openapi 기준의 **완전한 코드**.

---

## 1. 완전한 전역 예외 처리 어드바이스

`ResponseEntityExceptionHandler` 를 상속해 스프링 내부 예외까지 `ProblemDetail` 로 통일한다.

```java
package com.example.api.error;

import jakarta.validation.ConstraintViolationException;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

import java.net.URI;
import java.time.Instant;
import java.util.List;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    private static final String PROBLEM_BASE = "https://api.example.com/problems/";
    private static final org.slf4j.Logger log =
            org.slf4j.LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // ---- 커스텀 도메인 예외 ---------------------------------------------

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Resource Not Found");
        pd.setType(URI.create(PROBLEM_BASE + "not-found"));
        pd.setProperty("timestamp", Instant.now());
        return pd;
    }

    @ExceptionHandler(BusinessRuleException.class)
    public ProblemDetail handleBusinessRule(BusinessRuleException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
        pd.setTitle("Business Rule Violation");
        pd.setType(URI.create(PROBLEM_BASE + "business-rule"));
        pd.setProperty("code", ex.getCode());
        return pd;
    }

    // ---- 충돌(409) : 중복 키 / 낙관적 락 --------------------------------

    @ExceptionHandler({DataIntegrityViolationException.class, OptimisticLockingFailureException.class})
    public ProblemDetail handleConflict(Exception ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT,
                "요청이 현재 리소스 상태와 충돌합니다.");
        pd.setTitle("Conflict");
        pd.setType(URI.create(PROBLEM_BASE + "conflict"));
        return pd; // 원본 DB 메시지는 노출하지 않는다
    }

    // ---- @Validated 쿼리/패스 파라미터 검증 실패(400) -------------------

    @ExceptionHandler(ConstraintViolationException.class)
    public ProblemDetail handleConstraintViolation(ConstraintViolationException ex) {
        List<Map<String, String>> errors = ex.getConstraintViolations().stream()
                .map(v -> Map.of(
                        "field", v.getPropertyPath().toString(),
                        "message", v.getMessage()))
                .toList();
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        pd.setTitle("Validation Failed");
        pd.setType(URI.create(PROBLEM_BASE + "validation-error"));
        pd.setDetail("요청 파라미터 검증에 실패했습니다.");
        pd.setProperty("errors", errors);
        return pd;
    }

    // ---- 마지막 안전망: 예상 못한 예외(500) ----------------------------

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleUnexpected(Exception ex) {
        log.error("Unhandled exception", ex); // 스택트레이스는 로그로만
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR, "서버 오류가 발생했습니다.");
        pd.setTitle("Internal Server Error");
        pd.setType(URI.create(PROBLEM_BASE + "internal-error"));
        return pd; // 내부 메시지 비노출
    }

    // ---- 스프링 내부 예외 오버라이드 : @RequestBody @Valid 실패 --------

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers,
            HttpStatusCode status, WebRequest request) {

        List<Map<String, String>> errors = ex.getBindingResult().getFieldErrors().stream()
                .map(fe -> Map.of(
                        "field", fe.getField(),
                        "message", fe.getDefaultMessage() == null ? "invalid" : fe.getDefaultMessage(),
                        "rejectedValue", String.valueOf(fe.getRejectedValue())))
                .toList();

        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        pd.setTitle("Validation Failed");
        pd.setType(URI.create(PROBLEM_BASE + "validation-error"));
        pd.setDetail("요청 본문 검증에 실패했습니다.");
        pd.setProperty("errors", errors);
        pd.setProperty("timestamp", Instant.now());
        return handleExceptionInternal(ex, pd, headers, HttpStatus.BAD_REQUEST, request);
    }

    // ---- 파라미터 타입 불일치 / 필수 파라미터 누락 / 파싱 실패(400) ----

    @Override
    protected ResponseEntity<Object> handleMissingServletRequestParameter(
            MissingServletRequestParameterException ex, HttpHeaders headers,
            HttpStatusCode status, WebRequest request) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST,
                "필수 파라미터 누락: " + ex.getParameterName());
        pd.setTitle("Bad Request");
        return handleExceptionInternal(ex, pd, headers, HttpStatus.BAD_REQUEST, request);
    }

    @Override
    protected ResponseEntity<Object> handleHttpMessageNotReadable(
            HttpMessageNotReadableException ex, HttpHeaders headers,
            HttpStatusCode status, WebRequest request) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST,
                "요청 본문을 해석할 수 없습니다(JSON 형식 확인).");
        pd.setTitle("Malformed Request Body");
        return handleExceptionInternal(ex, pd, headers, HttpStatus.BAD_REQUEST, request);
    }

    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ProblemDetail handleTypeMismatch(MethodArgumentTypeMismatchException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST,
                "파라미터 '%s' 의 값 '%s' 을(를) 변환할 수 없습니다."
                        .formatted(ex.getName(), ex.getValue()));
        pd.setTitle("Type Mismatch");
        return pd;
    }
}
```

### 관련 커스텀 예외
```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String resource, Object id) {
        super("%s(id=%s) 을(를) 찾을 수 없습니다.".formatted(resource, id));
    }
}

public class BusinessRuleException extends RuntimeException {
    private final String code;
    public BusinessRuleException(String code, String message) {
        super(message);
        this.code = code;
    }
    public String getCode() { return code; }
}
```

> 참고: 컨트롤러/서비스에서 던지는 대신 예외에 직접 상태코드를 붙이려면
> `@ResponseStatus(HttpStatus.NOT_FOUND)` 를 예외 클래스에 달거나, Spring 6 의
> `ErrorResponseException` / `ResponseStatusException` 을 사용할 수도 있다.

---

## 2. 검증 예제

### 2.1 그룹 검증 (생성 vs 수정)
```java
public interface OnCreate {}
public interface OnUpdate {}

public record UserRequest(
        @Null(groups = OnCreate.class)                    // 생성 시 id 는 없어야
        @NotNull(groups = OnUpdate.class)                 // 수정 시 id 필수
        Long id,
        @NotBlank(groups = {OnCreate.class, OnUpdate.class}) String name,
        @Email @NotBlank(groups = OnCreate.class) String email
) {}

@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    @PostMapping
    public ResponseEntity<Void> create(@Validated(OnCreate.class) @RequestBody UserRequest req) { ... }

    @PutMapping("/{id}")
    public ResponseEntity<Void> update(@PathVariable Long id,
                                       @Validated(OnUpdate.class) @RequestBody UserRequest req) { ... }
}
```

### 2.2 커스텀 제약 애노테이션 (교차 필드 검증)
```java
@Documented
@Constraint(validatedBy = DateRangeValidator.class)
@Target(ElementType.TYPE)          // 클래스 레벨(여러 필드 비교)
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidDateRange {
    String message() default "시작일은 종료일보다 이전이어야 합니다.";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class DateRangeValidator implements ConstraintValidator<ValidDateRange, PeriodRequest> {
    @Override
    public boolean isValid(PeriodRequest v, ConstraintValidatorContext ctx) {
        if (v == null || v.start() == null || v.end() == null) return true; // null 은 @NotNull 이 담당
        return !v.start().isAfter(v.end());
    }
}

@ValidDateRange
public record PeriodRequest(@NotNull LocalDate start, @NotNull LocalDate end) {}
```

### 2.3 쿼리 파라미터 검증
```java
@Validated
@RestController
@RequestMapping("/api/v1/search")
public class SearchController {
    @GetMapping
    public List<ItemResponse> search(
            @RequestParam @NotBlank String keyword,
            @RequestParam(defaultValue = "0") @Min(0) int page,
            @RequestParam(defaultValue = "20") @Min(1) @Max(100) int size) { ... }
}
```

---

## 3. springdoc-openapi 설정·커스터마이즈

### 3.1 의존성
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.6.0</version>
</dependency>
```

### 3.2 application.yml
```yaml
springdoc:
  api-docs:
    path: /v3/api-docs          # OpenAPI JSON
  swagger-ui:
    path: /swagger-ui.html      # Swagger UI 진입 경로
    operations-sorter: method
    tags-sorter: alpha
    display-request-duration: true
  packages-to-scan: com.example.api
  default-produces-media-type: application/json
```

### 3.3 전역 정보 + JWT 보안 스킴
```java
@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI apiInfo() {
        final String scheme = "bearerAuth";
        return new OpenAPI()
                .info(new Info()
                        .title("Example REST API")
                        .version("v1")
                        .description("주문/사용자 관리 API")
                        .contact(new Contact().name("API Team").email("api@example.com"))
                        .license(new License().name("Apache 2.0")))
                .addSecurityItem(new SecurityRequirement().addList(scheme))
                .components(new Components().addSecuritySchemes(scheme,
                        new SecurityScheme()
                                .type(SecurityScheme.Type.HTTP)
                                .scheme("bearer")
                                .bearerFormat("JWT")));
    }
}
```

### 3.4 API 그룹 분리 (버전/도메인별 문서)
```java
@Bean
public GroupedOpenApi v1Api() {
    return GroupedOpenApi.builder()
            .group("v1")
            .pathsToMatch("/api/v1/**")
            .build();
}
```

> Spring Security 를 쓰면 `/v3/api-docs/**`, `/swagger-ui/**`, `/swagger-ui.html` 을 허용해야 UI 가 뜬다:
> ```java
> http.authorizeHttpRequests(auth -> auth
>         .requestMatchers("/v3/api-docs/**", "/swagger-ui/**", "/swagger-ui.html").permitAll()
>         .anyRequest().authenticated());
> ```

---

## 4. 페이지네이션 응답

### 4.1 PageResponse record
```java
public record PageResponse<T>(
        List<T> content,
        int page,
        int size,
        long totalElements,
        int totalPages,
        boolean first,
        boolean last,
        boolean empty
) {
    public static <T> PageResponse<T> of(org.springframework.data.domain.Page<T> p) {
        return new PageResponse<>(
                p.getContent(),
                p.getNumber(),
                p.getSize(),
                p.getTotalElements(),
                p.getTotalPages(),
                p.isFirst(),
                p.isLast(),
                p.isEmpty());
    }
}
```

### 4.2 컨트롤러
```java
@GetMapping("/api/v1/orders")
public PageResponse<OrderResponse> list(
        @RequestParam(required = false) OrderStatus status,
        @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable) {
    Page<Order> page = orderService.search(status, pageable);
    return PageResponse.of(page.map(OrderResponse::from));
}
```

### 4.3 응답 JSON 예시 (`GET /api/v1/orders?page=0&size=2&sort=createdAt,desc`)
```json
{
  "content": [
    { "id": 105, "customerName": "홍길동", "productId": 7, "quantity": 3, "status": "PAID",
      "createdAt": "2026-07-02T09:12:00Z" },
    { "id": 104, "customerName": "김철수", "productId": 2, "quantity": 1, "status": "PENDING",
      "createdAt": "2026-07-02T08:55:00Z" }
  ],
  "page": 0,
  "size": 2,
  "totalElements": 57,
  "totalPages": 29,
  "first": true,
  "last": false,
  "empty": false
}
```

---

## 5. ProblemDetail 오류 응답 예시 (`application/problem+json`)

### 5.1 본문 검증 실패 (400)
```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation Failed",
  "status": 400,
  "detail": "요청 본문 검증에 실패했습니다.",
  "instance": "/api/v1/orders",
  "errors": [
    { "field": "quantity", "message": "1 이상이어야 합니다", "rejectedValue": "0" },
    { "field": "customerName", "message": "공백일 수 없습니다", "rejectedValue": "" }
  ],
  "timestamp": "2026-07-02T09:20:11Z"
}
```

### 5.2 리소스 없음 (404)
```json
{
  "type": "https://api.example.com/problems/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "Order(id=999) 을(를) 찾을 수 없습니다.",
  "instance": "/api/v1/orders/999",
  "timestamp": "2026-07-02T09:21:00Z"
}
```

### 5.3 충돌 (409)
```json
{
  "type": "https://api.example.com/problems/conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "요청이 현재 리소스 상태와 충돌합니다.",
  "instance": "/api/v1/orders"
}
```

---

## 6. 컨트롤러 전체 예시 (묶음)

```java
@RestController
@RequestMapping("/api/v1/orders")
@Validated
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @Operation(summary = "주문 생성")
    @PostMapping
    public ResponseEntity<OrderResponse> create(@Valid @RequestBody OrderCreateRequest req) {
        OrderResponse created = orderService.create(req);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}").buildAndExpand(created.id()).toUri();
        return ResponseEntity.created(location).body(created);
    }

    @Operation(summary = "주문 단건 조회")
    @GetMapping("/{id}")
    public OrderResponse get(@PathVariable @Positive Long id) {
        return orderService.get(id); // 없으면 ResourceNotFoundException → 404
    }

    @Operation(summary = "주문 목록 조회")
    @GetMapping
    public PageResponse<OrderResponse> list(
            @RequestParam(required = false) OrderStatus status,
            @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable) {
        return PageResponse.of(orderService.search(status, pageable).map(OrderResponse::from));
    }

    @Operation(summary = "주문 취소")
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> cancel(@PathVariable @Positive Long id) {
        orderService.cancel(id);
        return ResponseEntity.noContent().build(); // 204
    }
}
```
