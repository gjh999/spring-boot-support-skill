---
name: spring-boot-rest-api
description: >-
  Spring Boot 로 REST API 를 설계·구현할 때 사용한다. DTO 설계(record), 요청 검증(Bean Validation),
  전역 예외 처리(@RestControllerAdvice + RFC7807 ProblemDetail), 일관된 응답·상태코드, 페이지네이션,
  API 버저닝, OpenAPI 문서화(springdoc-openapi/Swagger UI)를 포함한다. "REST API/DTO/검증/예외처리/응답표준/스웨거" 요청 시 사용.
---

# Spring Boot REST API 설계 가이드

대상: **Spring Boot 3.5.x · Java 17 · Jakarta EE · Bean Validation · springdoc-openapi**.
더 깊은 예제(완전한 어드바이스 코드, springdoc 설정, JSON 응답 샘플)는 `references/rest-api-guide.md` 참조.

---

## 1. REST 규약

### 리소스 URI 설계
- URI 는 **명사·복수형 컬렉션**으로 표현한다. 동사를 넣지 않는다.
  - 좋음: `GET /api/v1/orders`, `GET /api/v1/orders/{id}`, `GET /api/v1/orders/{id}/items`
  - 나쁨: `GET /api/v1/getOrders`, `POST /api/v1/createOrder`
- 계층은 `컬렉션/{식별자}/하위컬렉션` 으로 중첩한다. 3단계를 넘기면 평탄화를 고려한다.
- 필터·정렬·검색은 경로가 아니라 **쿼리 파라미터**로: `GET /api/v1/orders?status=PAID&sort=createdAt,desc`.
- 소문자·하이픈(`kebab-case`) 사용: `/order-items`. camelCase·언더스코어 지양.

### HTTP 메서드 ↔ 상태코드
| 동작 | 메서드 | 성공 코드 | 비고 |
|------|--------|-----------|------|
| 목록 조회 | GET | 200 OK | 본문에 컬렉션(또는 Page) |
| 단건 조회 | GET | 200 OK | 없으면 404 |
| 생성 | POST | 201 Created | `Location` 헤더에 새 리소스 URI |
| 전체 수정 | PUT | 200 OK / 204 No Content | 멱등 |
| 부분 수정 | PATCH | 200 OK | 변경 필드만 |
| 삭제 | DELETE | 204 No Content | 멱등 |

- 오류: `400`(검증 실패·잘못된 요청), `401`(인증 없음), `403`(권한 없음),
  `404`(리소스 없음), `409`(충돌: 중복·낙관적 락·상태 위반), `422`(의미상 처리 불가) 등.

### 멱등성
- **GET / PUT / DELETE 는 멱등**해야 한다(같은 요청 N번 = 1번과 동일 상태).
- **POST 는 비멱등**(호출마다 새 리소스). 재시도로 중복 생성이 우려되면 **Idempotency-Key** 헤더나 자연키 유니크 제약으로 방어한다.
- DELETE 는 이미 없는 리소스에 대해서도 204(또는 404) 로 멱등하게 동작하도록 결정하고 일관 적용한다.

```java
@PostMapping("/api/v1/orders")
public ResponseEntity<OrderResponse> create(@Valid @RequestBody OrderCreateRequest req) {
    OrderResponse created = orderService.create(req);
    URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}").buildAndExpand(created.id()).toUri();
    return ResponseEntity.created(location).body(created); // 201 + Location
}
```

---

## 2. DTO 설계

- **요청 DTO 와 응답 DTO 를 분리**한다. 하나의 DTO 로 요청·응답을 겸하지 않는다(노출 필드·검증 규칙이 다르다).
- **JPA 엔티티를 컨트롤러에 직접 노출 금지.** 지연로딩 프록시 직렬화·순환참조·의도치 않은 필드 노출·계약 결합을 유발한다.
- Java 17 `record` 를 권장한다. 불변·간결하고 Jackson·Bean Validation 과 잘 맞는다.

```java
// 요청 DTO — 검증 애노테이션 부착
public record OrderCreateRequest(
        @NotBlank @Size(max = 100) String customerName,
        @NotNull @Positive Long productId,
        @Min(1) @Max(999) int quantity
) {}

// 응답 DTO — 노출할 필드만, 검증 애노테이션 없음
public record OrderResponse(
        Long id,
        String customerName,
        Long productId,
        int quantity,
        OrderStatus status,
        Instant createdAt
) {
    public static OrderResponse from(Order e) {
        return new OrderResponse(e.getId(), e.getCustomerName(),
                e.getProductId(), e.getQuantity(), e.getStatus(), e.getCreatedAt());
    }
}
```

- 매핑은 정적 팩토리(`from`)나 MapStruct 로 한 곳에 모은다. 컨트롤러에 매핑 로직을 흩뿌리지 않는다.

---

## 3. 요청 검증 (Bean Validation)

- 본문 검증은 파라미터에 **`@Valid`** 를 붙이면 실패 시 `MethodArgumentNotValidException` 이 발생한다.
- 자주 쓰는 제약: `@NotNull` `@NotBlank`(문자열 공백까지) `@NotEmpty`(컬렉션) `@Size` `@Min/@Max` `@Positive` `@Email` `@Pattern` `@Past/@Future`.
- **중첩 객체·리스트 요소**까지 검증하려면 필드에 `@Valid` 를 명시한다.

```java
public record OrderCreateRequest(
        @NotBlank String customerName,
        @NotEmpty @Valid List<LineItem> items   // 리스트 요소까지 검증
) {
    public record LineItem(@NotNull Long productId, @Min(1) int quantity) {}
}
```

### `@Validated` — 쿼리 파라미터·그룹
- **쿼리 파라미터/PathVariable 직접 검증**은 컨트롤러 클래스에 `@Validated` 를 붙이고 파라미터에 제약을 단다.
  실패 시 `ConstraintViolationException` 이 발생한다(어드바이스에서 별도 매핑 필요, §4).

```java
@Validated
@RestController
public class ProductController {
    @GetMapping("/api/v1/products/{id}")
    public ProductResponse get(@PathVariable @Positive Long id) { ... }
}
```

- **검증 그룹**: 생성/수정에서 규칙이 다르면 그룹 인터페이스로 나누고 `@Validated(OnUpdate.class)` 로 선택한다.

### 커스텀 검증
- 필드/클래스 수준 규칙은 `@Constraint` + `ConstraintValidator` 로 만든다(예: 여러 필드 교차검증). 상세 코드는 references 참조.

---

## 4. 전역 예외 처리 — `@RestControllerAdvice` + ProblemDetail

Spring 6 의 **`ProblemDetail`(RFC 7807, `application/problem+json`)** 을 표준 오류 표현으로 사용한다.
`ResponseEntityExceptionHandler` 를 상속하면 스프링 내부 예외(검증·미디어타입·라우팅 등)도 ProblemDetail 로 통일할 수 있다.

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    // 커스텀 도메인 예외 → 404
    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Resource Not Found");
        pd.setType(URI.create("https://api.example.com/problems/not-found"));
        pd.setProperty("timestamp", Instant.now());
        return pd;
    }

    // 낙관적 락·중복 등 충돌 → 409
    @ExceptionHandler(ConflictException.class)
    public ProblemDetail handleConflict(ConflictException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
    }

    // @Validated 쿼리/패스 파라미터 검증 실패 → 400
    @ExceptionHandler(ConstraintViolationException.class)
    public ProblemDetail handleConstraintViolation(ConstraintViolationException ex) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        pd.setTitle("Validation Failed");
        pd.setProperty("errors", ex.getConstraintViolations().stream()
                .map(v -> Map.of("field", v.getPropertyPath().toString(), "message", v.getMessage()))
                .toList());
        return pd;
    }
}
```

- `@RequestBody @Valid` 검증 실패(`MethodArgumentNotValidException`)는 `ResponseEntityExceptionHandler`
  의 `handleMethodArgumentNotValid` 를 오버라이드해 필드 오류를 `errors` 프로퍼티로 담는다(references 에 완전한 코드).
- **원칙**: 스택트레이스·내부 메시지를 클라이언트에 노출하지 않는다. 서버 오류(500)는 로그로만 남기고 일반화된 메시지를 반환한다.

---

## 5. 일관된 응답

### 오류 — ProblemDetail 규격(권장, 표준)
```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation Failed",
  "status": 400,
  "detail": "요청 검증에 실패했습니다.",
  "instance": "/api/v1/orders",
  "errors": [{ "field": "quantity", "message": "1 이상이어야 합니다" }]
}
```

### 성공 — 표준 envelope 논의
- **선택지 A(권장): 리소스를 그대로 반환.** 상태는 HTTP 코드, 오류는 ProblemDetail 로 이미 표준화되어 있으므로
  성공 본문에 `{"success":true,"data":...}` 래퍼는 대개 **불필요한 이중화**다. HTTP 시맨틱을 그대로 활용한다.
- **선택지 B: 공통 envelope**(`ApiResponse<T>`). 프론트가 모든 응답을 한 형태로 처리하고 싶을 때 유용하지만,
  캐시·상태코드·HATEOAS·표준 클라이언트와 어긋나고 보일러플레이트가 늘어난다.
- 결론: **성공은 리소스 원형 + 정확한 상태코드**, **오류는 ProblemDetail** 조합을 기본으로 하고,
  envelope 는 팀 표준이 강하게 요구할 때만 일관되게(전부 또는 전무) 적용한다.

---

## 6. 페이지네이션

- Spring Data `Pageable` 을 컨트롤러 파라미터로 받으면 `page` `size` `sort` 를 자동 바인딩한다.
  기본값·상한은 `@PageableDefault` 로 지정한다(무제한 size 로 인한 과다조회 방지).
- 응답에 `Page<Entity>` 를 직접 노출하지 말고, **엔티티→DTO 매핑 후 페이지 메타(number/size/totalElements/totalPages)** 를 담은
  응답 record 로 감싼다. `PageImpl` JSON 직렬화 구조는 버전 간 불안정하다.

```java
@GetMapping("/api/v1/orders")
public PageResponse<OrderResponse> list(
        @RequestParam(required = false) OrderStatus status,
        @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable) {
    Page<Order> page = orderService.search(status, pageable);
    return PageResponse.of(page.map(OrderResponse::from));
}
```

- `PageResponse<T>` record 구조와 JSON 예시는 references 참조.

---

## 7. 버저닝

- **URI 버저닝(`/api/v1/...`) 권장.** 명시적·라우팅 단순·문서화/캐싱 친화적. 대부분의 API 에 실용적이다.
- 헤더/미디어타입 버저닝(`Accept: application/vnd.example.v2+json`)은 URI 를 깨끗이 유지하지만
  탐색·캐싱·테스트가 번거롭다. 공개 API 에서 URI 를 절대 바꾸지 못할 때 고려.
- 버전은 **호환 불가(breaking) 변경 시에만** 올린다. 필드 추가 등 하위호환 변경은 버전을 유지한다.

---

## 8. OpenAPI 문서화 (springdoc-openapi)

의존성(Spring Boot 3.x, Jakarta 계열):
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.6.0</version>
</dependency>
```

- 기본 경로: **Swagger UI = `/swagger-ui.html`**, OpenAPI JSON = `/v3/api-docs`.
- 애노테이션으로 계약을 문서화:

```java
@Operation(summary = "주문 생성", description = "새 주문을 만들고 생성된 리소스를 반환한다.")
@ApiResponses({
    @ApiResponse(responseCode = "201", description = "생성됨"),
    @ApiResponse(responseCode = "400", description = "검증 실패",
        content = @Content(schema = @Schema(implementation = ProblemDetail.class)))
})
@PostMapping("/api/v1/orders")
public ResponseEntity<OrderResponse> create(@Valid @RequestBody OrderCreateRequest req) { ... }
```

```java
public record OrderCreateRequest(
        @Schema(description = "고객명", example = "홍길동") @NotBlank String customerName,
        @Schema(description = "수량", example = "3") @Min(1) int quantity
) {}
```

- Security(JWT 등)·전역 정보(title/version)·그룹 분리 설정은 references 참조.

---

## 9. 체크리스트

- [ ] URI 가 명사·복수형이고 동사가 없다(`/orders`, `/orders/{id}`)
- [ ] 메서드·상태코드가 규약대로다(생성 201 + Location, 삭제 204, 충돌 409)
- [ ] 요청/응답 DTO 를 분리했고 **엔티티를 직접 노출하지 않는다**
- [ ] 요청 본문에 `@Valid`, 쿼리/패스 검증에 `@Validated` 를 적용했다
- [ ] `@RestControllerAdvice` 에서 검증·도메인·기타 예외를 **ProblemDetail** 로 통일했다
- [ ] 서버 내부 메시지/스택트레이스를 클라이언트에 노출하지 않는다
- [ ] 목록은 페이지네이션(page/size/sort, 기본값·상한)을 적용했다
- [ ] `/api/v1` 버전 프리픽스를 두었다
- [ ] springdoc 로 Swagger UI(`/swagger-ui.html`)가 뜨고 주요 오퍼레이션이 문서화됐다
