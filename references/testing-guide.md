# Spring Boot 테스트 가이드 (레퍼런스)

Spring Boot 3.5.x · Java 17 · JUnit 5(Jupiter) · Mockito · AssertJ · MockMvc · Testcontainers.
각 테스트 유형의 완전한 예제. 도메인은 예시(Order)이며 프로젝트에 맞게 치환한다.

## 목차
1. [의존성](#1-의존성)
2. [예제 도메인](#2-예제-도메인)
3. [단위 테스트 (JUnit5 + Mockito)](#3-단위-테스트)
4. [@WebMvcTest (웹 슬라이스 + MockMvc)](#4-webmvctest)
5. [@DataJpaTest (리포지토리 슬라이스)](#5-datajpatest)
6. [@SpringBootTest + Testcontainers (@ServiceConnection)](#6-springboottest--testcontainers)
7. [픽스처 빌더 패턴](#7-픽스처-빌더-패턴)
8. [공통 함정과 결정성](#8-공통-함정과-결정성)

---

## 1. 의존성

```xml
<!-- Maven: spring-boot-starter-test 가 JUnit5·Mockito·AssertJ·MockMvc(spring-test)를 포함 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- Testcontainers: BOM 은 spring-boot-dependencies 가 관리 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
```
```groovy
// Gradle (Kotlin/Groovy DSL)
testImplementation("org.springframework.boot:spring-boot-starter-test")
testImplementation("org.springframework.boot:spring-boot-testcontainers")
testImplementation("org.testcontainers:junit-jupiter")
testImplementation("org.testcontainers:postgresql")
```

---

## 2. 예제 도메인

```java
public record OrderView(Long id, String status) {}

public record CreateOrderRequest(
        @NotNull Long productId,
        @Positive int quantity) {}

public enum OrderStatus { PENDING, PAID, CANCELLED }

@Entity @Table(name = "orders")
public class OrderEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String status;

    protected OrderEntity() {}
    public OrderEntity(String status) { this.status = status; }
    public Long getId() { return id; }
    public String getStatus() { return status; }
}

public interface OrderRepository extends JpaRepository<OrderEntity, Long> {
    List<OrderEntity> findByStatus(String status);
}
```

Service:
```java
@Service
public class OrderService {
    private final OrderRepository repository;
    private final PaymentGateway paymentGateway;

    public OrderService(OrderRepository repository, PaymentGateway paymentGateway) {
        this.repository = repository;
        this.paymentGateway = paymentGateway;
    }

    @Transactional
    public OrderView placeOrder(Long id) {
        OrderEntity order = repository.findById(id)
                .orElseThrow(() -> new OrderNotFoundException(id));
        PaymentResult result = paymentGateway.charge(order);
        if (!result.approved()) {
            throw new PaymentDeclinedException(id);
        }
        order.markPaid(result.transactionId());
        repository.save(order);
        return new OrderView(order.getId(), order.getStatus());
    }
}
```

Controller:
```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final OrderService service;
    public OrderController(OrderService service) { this.service = service; }

    @GetMapping("/{id}")
    public OrderView get(@PathVariable Long id) {
        return service.findById(id);
    }

    @PostMapping
    public ResponseEntity<OrderView> create(@Valid @RequestBody CreateOrderRequest req) {
        OrderView created = service.create(req);
        return ResponseEntity
                .created(URI.create("/api/orders/" + created.id()))
                .body(created);
    }
}
```

---

## 3. 단위 테스트

컨텍스트 없음. 협력 객체는 목. 가장 빠르고 가장 많이 작성.

```java
import static org.assertj.core.api.Assertions.*;
import static org.mockito.BDDMockito.*;
import static org.mockito.ArgumentMatchers.any;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock OrderRepository orderRepository;
    @Mock PaymentGateway paymentGateway;
    @InjectMocks OrderService orderService;

    @Test
    void placeOrder_marksPaid_whenPaymentApproved() {
        var order = new OrderEntity("PENDING");
        given(orderRepository.findById(1L)).willReturn(Optional.of(order));
        given(paymentGateway.charge(order)).willReturn(PaymentResult.approved("tx-1"));

        OrderView view = orderService.placeOrder(1L);

        assertThat(view.status()).isEqualTo("PAID");
        then(orderRepository).should().save(order);
    }

    @Test
    void placeOrder_throws_whenOrderMissing() {
        given(orderRepository.findById(99L)).willReturn(Optional.empty());

        assertThatThrownBy(() -> orderService.placeOrder(99L))
                .isInstanceOf(OrderNotFoundException.class)
                .hasMessageContaining("99");

        then(paymentGateway).shouldHaveNoInteractions();
        then(orderRepository).should(never()).save(any());
    }

    @Test
    void placeOrder_throws_whenPaymentDeclined() {
        var order = new OrderEntity("PENDING");
        given(orderRepository.findById(1L)).willReturn(Optional.of(order));
        given(paymentGateway.charge(order)).willReturn(PaymentResult.declined());

        assertThatThrownBy(() -> orderService.placeOrder(1L))
                .isInstanceOf(PaymentDeclinedException.class);

        then(orderRepository).should(never()).save(any());
    }

    @Captor ArgumentCaptor<OrderEntity> orderCaptor;

    @Test
    void placeOrder_persistsChargedOrder() {
        var order = new OrderEntity("PENDING");
        given(orderRepository.findById(1L)).willReturn(Optional.of(order));
        given(paymentGateway.charge(any())).willReturn(PaymentResult.approved("tx-9"));

        orderService.placeOrder(1L);

        then(orderRepository).should().save(orderCaptor.capture());
        assertThat(orderCaptor.getValue().getStatus()).isEqualTo("PAID");
    }
}
```

Mockito 요령:
- BDD 스타일: `given().willReturn()`, 검증 `then().should()`.
- 예외 스텁: `given(x).willThrow(new RuntimeException())`.
- void 메서드: `willDoNothing().given(mock).method()` 또는 `then(mock).should().method()`.
- 인자 검증: `ArgumentCaptor` 또는 `argThat(...)`.
- 불필요 스텁 경고 회피에 `lenient()` 남발 금지 — 대개 테스트 설계 문제.

---

## 4. @WebMvcTest

웹 계층만 로드. 서비스는 `@MockitoBean`(Spring Boot 3.4+; 이전은 `@MockBean`).

```java
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;
import static org.hamcrest.Matchers.*;
import static org.mockito.BDDMockito.*;

@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired MockMvc mvc;
    @MockitoBean OrderService service;

    @Test
    void get_returnsOrderJson() throws Exception {
        given(service.findById(1L)).willReturn(new OrderView(1L, "PAID"));

        mvc.perform(get("/api/orders/1"))
           .andExpect(status().isOk())
           .andExpect(content().contentTypeCompatibleWith(MediaType.APPLICATION_JSON))
           .andExpect(jsonPath("$.id").value(1))
           .andExpect(jsonPath("$.status").value("PAID"));
    }

    @Test
    void get_returns404_whenMissing() throws Exception {
        given(service.findById(999L)).willThrow(new OrderNotFoundException(999L));

        mvc.perform(get("/api/orders/999"))
           .andExpect(status().isNotFound());
    }

    @Test
    void create_returns201WithLocation() throws Exception {
        given(service.create(any())).willReturn(new OrderView(42L, "PENDING"));

        mvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    { "productId": 10, "quantity": 2 }
                    """))
           .andExpect(status().isCreated())
           .andExpect(header().string("Location", "/api/orders/42"))
           .andExpect(jsonPath("$.id").value(42));
    }

    @Test
    void create_returns400_onValidationError() throws Exception {
        mvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    { "productId": null, "quantity": 0 }
                    """))
           .andExpect(status().isBadRequest());

        then(service).shouldHaveNoInteractions();
    }
}
```

Security 가 있으면:
```java
@WebMvcTest(OrderController.class)
@Import(SecurityConfig.class)
class SecuredOrderControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean OrderService service;

    @Test
    @WithMockUser(roles = "ADMIN")
    void get_allowedForAdmin() throws Exception {
        given(service.findById(1L)).willReturn(new OrderView(1L, "PAID"));
        mvc.perform(get("/api/orders/1")).andExpect(status().isOk());
    }

    @Test
    void get_unauthorizedWithoutUser() throws Exception {
        mvc.perform(get("/api/orders/1")).andExpect(status().isUnauthorized());
    }
}
```

---

## 5. @DataJpaTest

리포지토리 슬라이스. 기본은 내장 DB + 메서드별 롤백.

```java
@DataJpaTest
class OrderRepositoryTest {

    @Autowired OrderRepository repository;
    @Autowired TestEntityManager em;

    @Test
    void findByStatus_returnsOnlyMatching() {
        em.persist(new OrderEntity("PAID"));
        em.persist(new OrderEntity("PAID"));
        em.persist(new OrderEntity("PENDING"));
        em.flush();
        em.clear();

        List<OrderEntity> paid = repository.findByStatus("PAID");

        assertThat(paid).hasSize(2)
                .extracting(OrderEntity::getStatus)
                .containsOnly("PAID");
    }

    @Test
    void save_assignsGeneratedId() {
        OrderEntity saved = repository.save(new OrderEntity("PENDING"));
        assertThat(saved.getId()).isNotNull();
    }
}
```

**실제 DB(PostgreSQL) 로 리포지토리 검증** — 내장 DB 대체를 끄고 Testcontainers 연결:
```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class OrderRepositoryPostgresTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired OrderRepository repository;

    @Test
    void worksAgainstRealPostgres() {
        repository.save(new OrderEntity("PAID"));
        assertThat(repository.findByStatus("PAID")).hasSize(1);
    }
}
```

---

## 6. @SpringBootTest + Testcontainers

전체 컨텍스트 + 실제 포트 + 실제 DB. `@ServiceConnection`(Spring Boot 3.1+)이 컨테이너를 datasource 로 자동 배선.

```java
import static org.assertj.core.api.Assertions.*;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class OrderApiIntegrationTest {

    @Container
    @ServiceConnection                       // 핵심: 수동 프로퍼티 배선 불필요
    static PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired TestRestTemplate rest;
    @Autowired OrderRepository repository;

    @Test
    void createOrder_persistsAndReturns201() {
        var req = new CreateOrderRequest(10L, 2);

        ResponseEntity<OrderView> resp =
                rest.postForEntity("/api/orders", req, OrderView.class);

        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(resp.getBody().id()).isNotNull();
        assertThat(repository.findById(resp.getBody().id())).isPresent();
    }

    @Test
    void getMissingOrder_returns404() {
        ResponseEntity<String> resp =
                rest.getForEntity("/api/orders/999999", String.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.NOT_FOUND);
    }
}
```

**여러 통합 테스트가 컨테이너 공유** (매번 새로 띄우지 않도록 공통 기반 클래스):
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
abstract class AbstractIntegrationTest {

    @Container
    @ServiceConnection
    static final PostgreSQLContainer<?> POSTGRES =
            new PostgreSQLContainer<>("postgres:16-alpine");
    // static final + 여러 테스트가 상속 → 컨테이너 1회 기동 재사용
}

class OrderApiIntegrationTest extends AbstractIntegrationTest {
    @Autowired TestRestTemplate rest;
    // ...
}
```

**@ServiceConnection 없이 수동 배선(레거시/커스텀):**
```java
@DynamicPropertySource
static void datasourceProps(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
}
```

**WebTestClient(WebFlux 또는 fluent 검증):**
```java
@Autowired WebTestClient client;

@Test
void fetchOrder() {
    client.get().uri("/api/orders/{id}", 1)
          .exchange()
          .expectStatus().isOk()
          .expectBody()
          .jsonPath("$.status").isEqualTo("PAID");
}
```

---

## 7. 픽스처 빌더 패턴

의미 있는 값만 지정, 나머지는 기본값. 테스트 가독성과 유지보수성을 높인다.

```java
public final class OrderEntityFixture {

    private String status = "PENDING";

    public static OrderEntityFixture anOrder() {
        return new OrderEntityFixture();
    }

    public OrderEntityFixture paid() {
        this.status = "PAID";
        return this;
    }

    public OrderEntityFixture withStatus(String status) {
        this.status = status;
        return this;
    }

    public OrderEntity build() {
        return new OrderEntity(status);
    }
}

// 사용
OrderEntity pending = anOrder().build();
OrderEntity paid = anOrder().paid().build();
```

Object Mother(고정 시나리오) 조합:
```java
public final class Orders {
    public static OrderEntity paid()    { return anOrder().paid().build(); }
    public static OrderEntity pending() { return anOrder().build(); }
}
```

`@Sql` 로 시드/정리:
```java
import static org.springframework.test.context.jdbc.Sql.ExecutionPhase.AFTER_TEST_METHOD;

@Test
@Sql("/sql/orders-seed.sql")
@Sql(scripts = "/sql/orders-clean.sql", executionPhase = AFTER_TEST_METHOD)
void queriesSeededData() {
    assertThat(repository.count()).isEqualTo(3);
}
```

---

## 8. 공통 함정과 결정성

**컨텍스트 캐시** — 스프링은 동일한 설정의 `ApplicationContext` 를 재사용한다. `@MockitoBean` 조합, `@TestPropertySource`,
프로파일이 테스트마다 다르면 컨텍스트가 여러 개 생성되어 느려진다. 통합 테스트 설정을 최대한 통일한다.

**컨테이너 재사용** — 컨테이너는 `static` 으로 선언(클래스 내 재사용). 클래스 간 재사용은 공통 기반 클래스 또는
`~/.testcontainers.properties` 의 `testcontainers.reuse.enable=true` + `.withReuse(true)`.

**결정성 체크리스트:**
- 시간: `Clock` 을 빈으로 주입하고 테스트에서 `Clock.fixed(...)` 사용. `LocalDateTime.now()` 직접 호출 금지.
- 랜덤/UUID: 생성기를 주입해 목 처리하거나 시드 고정.
- 컬렉션 순서: 정렬 보장이 없으면 `containsExactlyInAnyOrder`, 정렬 쿼리면 `containsExactly`.
- 외부 네트워크: WireMock/목으로 대체 — 실제 외부 호출 금지.
- 격리: 테스트 간 공유 상태 금지. `@DirtiesContext` 는 최후의 수단(느림).
- 병렬 실행 시 포트/컨테이너/DB 스키마 충돌 주의(RANDOM_PORT 사용).

**어서션 품질(AssertJ):**
```java
assertThat(orders)
    .as("PAID 주문만 조회되어야 함")
    .hasSize(2)
    .extracting(OrderEntity::getStatus)
    .containsOnly("PAID");

assertThatThrownBy(() -> service.placeOrder(99L))
    .isInstanceOf(OrderNotFoundException.class)
    .hasMessageContaining("99");
```

**슬라이스 vs 통합 선택 기준:**
- 컨트롤러 매핑/직렬화/검증 → `@WebMvcTest` (컨텍스트 절반, 빠름).
- 쿼리 메서드/매핑 → `@DataJpaTest` (+실 DB 필요시 Testcontainers).
- 실제 트랜잭션 경계·다계층 협력·운영 DB 방언 → `@SpringBootTest` + Testcontainers.
- 순수 로직 → 단위 테스트(컨텍스트 없음). **의심되면 더 낮은 계층으로 내린다.**
