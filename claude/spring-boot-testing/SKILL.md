---
name: spring-boot-testing
description: >-
  Spring Boot 애플리케이션을 테스트할 때 사용한다. JUnit 5 단위 테스트(Mockito), 슬라이스 테스트(@WebMvcTest·@DataJpaTest·@JsonTest),
  통합 테스트(@SpringBootTest), MockMvc 로 컨트롤러 검증, Testcontainers 로 실제 DB 통합, 테스트 데이터·픽스처,
  테스트 피라미드 전략을 포함한다. "테스트 작성/단위·통합 테스트/MockMvc/Testcontainers" 요청 시 사용.
---

# Spring Boot 테스트 (3.5.x · Java 17 · JUnit 5)

Spring Boot 3.5.x / Java 17 / JUnit 5(Jupiter) / Mockito / AssertJ / MockMvc / Testcontainers 기준.
빠르고 결정적인 테스트를 많이, 느린 통합 테스트는 최소한으로 작성한다.

## 1. 테스트 피라미드

```
        /\        통합 (@SpringBootTest, Testcontainers)  — 적게, 핵심 경로만
       /  \
      /----\      슬라이스 (@WebMvcTest, @DataJpaTest, @JsonTest) — 중간
     /------\
    /--------\    단위 (JUnit5 + Mockito) — 가장 많이, 가장 빠르게
```

| 계층 | 도구 | 로드 범위 | 언제 |
|------|------|-----------|------|
| 단위 | JUnit5 + Mockito + AssertJ | 스프링 컨텍스트 없음 | 서비스/도메인 로직, 분기·계산·검증 규칙 |
| 슬라이스 | `@WebMvcTest`/`@DataJpaTest`/`@JsonTest` | 관련 빈만 | 컨트롤러 매핑·직렬화, 쿼리 메서드, JSON |
| 통합 | `@SpringBootTest` + Testcontainers | 전체 컨텍스트 | 실제 DB 연동, 트랜잭션, end-to-end 흐름 |

원칙: **로직은 단위로, 배선(wiring)은 슬라이스로, 실제 DB/전체 경로는 통합으로.** 스프링 컨텍스트가 필요 없으면 절대 띄우지 않는다(느리다).

## 2. 단위 테스트 — JUnit5 + Mockito

스프링 컨텍스트를 띄우지 않고 협력 객체를 `@Mock` 으로 대체한다. `@ExtendWith(MockitoExtension.class)` 사용.

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock OrderRepository orderRepository;
    @Mock PaymentGateway paymentGateway;
    @InjectMocks OrderService orderService;   // 위 목들이 주입됨

    @Test
    void placeOrder_marksPaid_whenPaymentSucceeds() {
        var order = new Order(1L, BigDecimal.valueOf(100));
        given(orderRepository.findById(1L)).willReturn(Optional.of(order));
        given(paymentGateway.charge(any())).willReturn(PaymentResult.approved("tx-1"));

        var result = orderService.placeOrder(1L);

        assertThat(result.status()).isEqualTo(OrderStatus.PAID);
        assertThat(result.transactionId()).isEqualTo("tx-1");
        then(orderRepository).should().save(order);
    }

    @Test
    void placeOrder_throws_whenOrderMissing() {
        given(orderRepository.findById(99L)).willReturn(Optional.empty());

        assertThatThrownBy(() -> orderService.placeOrder(99L))
                .isInstanceOf(OrderNotFoundException.class)
                .hasMessageContaining("99");

        then(paymentGateway).shouldHaveNoInteractions();
    }
}
```

- `given/willReturn`, `then().should()` (BDDMockito) 로 읽기 좋게. AssertJ 는 `assertThat`, `assertThatThrownBy`.
- `@InjectMocks` 는 생성자 주입을 선호(불변·명확). `lenient()` 남용 금지 — 불필요한 스텁은 테스트 냄새.

## 3. 슬라이스 테스트

필요한 계층만 로드해 빠르게. 협력 빈은 `@MockBean`(3.4+ 에서는 `@MockitoBean` 권장) 으로 대체.

**@WebMvcTest** — 웹 계층만(컨트롤러·필터·컨버터). 서비스는 목.
```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired MockMvc mvc;
    @MockitoBean OrderService orderService;   // 구버전: @MockBean

    @Test
    void getOrder_returnsJson() throws Exception {
        given(orderService.findById(1L)).willReturn(new OrderView(1L, "PAID"));

        mvc.perform(get("/api/orders/1"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.id").value(1))
           .andExpect(jsonPath("$.status").value("PAID"));
    }
}
```

**@DataJpaTest** — 리포지토리만. 기본은 내장 DB + 롤백. 실제 DB로 검증하려면 Testcontainers 와 결합.
```java
@DataJpaTest
class OrderRepositoryTest {

    @Autowired OrderRepository repository;
    @Autowired TestEntityManager em;

    @Test
    void findByStatus_returnsMatching() {
        em.persist(new OrderEntity("PAID"));
        em.persist(new OrderEntity("PENDING"));
        em.flush();

        var paid = repository.findByStatus("PAID");

        assertThat(paid).hasSize(1);
    }
}
```
> 실제 DB(예: PostgreSQL 방언)로 테스트하려면 `@AutoConfigureTestDatabase(replace = NONE)` + Testcontainers(6절).

**@JsonTest** — 직렬화/역직렬화만.
```java
@JsonTest
class OrderViewJsonTest {

    @Autowired JacksonTester<OrderView> json;

    @Test
    void serializes() throws Exception {
        var content = json.write(new OrderView(1L, "PAID"));
        assertThat(content).hasJsonPathNumberValue("$.id");
        assertThat(content).extractingJsonPathStringValue("$.status").isEqualTo("PAID");
    }
}
```

## 4. MockMvc — 요청/응답 검증

```java
// 성공: 생성
mvc.perform(post("/api/orders")
        .contentType(MediaType.APPLICATION_JSON)
        .content("""
            { "productId": 10, "quantity": 2 }
            """))
   .andExpect(status().isCreated())
   .andExpect(header().string("Location", matchesPattern(".*/api/orders/\\d+")))
   .andExpect(jsonPath("$.id").isNumber());

// 검증 오류: 400 + 필드 에러
mvc.perform(post("/api/orders")
        .contentType(MediaType.APPLICATION_JSON)
        .content("""
            { "productId": null, "quantity": 0 }
            """))
   .andExpect(status().isBadRequest())
   .andExpect(jsonPath("$.errors[*].field").value(hasItems("productId", "quantity")));

// 404
mvc.perform(get("/api/orders/999"))
   .andExpect(status().isNotFound());
```
- `status()`, `jsonPath()`, `header()`, `content()` matcher 를 조합. 디버깅 시 `.andDo(print())`.
- Spring Security 있으면 `@WithMockUser` / `SecurityMockMvcRequestPostProcessors.jwt()`.

## 5. 통합 테스트 — @SpringBootTest

전체 컨텍스트 + 실제 서블릿 포트. 클라이언트로 실제 HTTP 왕복.
```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class OrderApiIntegrationTest {

    @Autowired TestRestTemplate rest;   // MVC(블로킹)

    @Test
    void createAndFetchOrder() {
        var created = rest.postForEntity("/api/orders",
                new CreateOrderRequest(10L, 2), OrderView.class);
        assertThat(created.getStatusCode()).isEqualTo(HttpStatus.CREATED);

        var id = created.getBody().id();
        var fetched = rest.getForEntity("/api/orders/{id}", OrderView.class, id);
        assertThat(fetched.getBody().status()).isEqualTo("PENDING");
    }
}
```
WebFlux 이거나 fluent 검증을 원하면 `WebTestClient`:
```java
@Autowired WebTestClient client;
client.get().uri("/api/orders/{id}", id).exchange()
      .expectStatus().isOk()
      .expectBody().jsonPath("$.status").isEqualTo("PENDING");
```

## 6. Testcontainers — 실제 DB 통합

운영과 동일한 DB(PostgreSQL 등)로 검증. Spring Boot 3.1+ 의 **`@ServiceConnection`** 이 최신·권장 방식(수동 `@DynamicPropertySource` 불필요).

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@Testcontainers
class OrderPersistenceIntegrationTest {

    @Container
    @ServiceConnection                    // 3.1+ : datasource url/user/pw 자동 배선
    static PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired OrderRepository repository;

    @Test
    void persistsToRealPostgres() {
        var saved = repository.save(new OrderEntity("PAID"));
        assertThat(repository.findById(saved.getId())).isPresent();
    }
}
```

레거시/세밀 제어가 필요하면 `@DynamicPropertySource`:
```java
@DynamicPropertySource
static void props(DynamicPropertyRegistry r) {
    r.add("spring.datasource.url", postgres::getJdbcUrl);
    r.add("spring.datasource.username", postgres::getUsername);
    r.add("spring.datasource.password", postgres::getPassword);
}
```
- 컨테이너는 `static` 이라 클래스 내 모든 테스트가 재사용(빠름). JUnit5 는 `@Testcontainers` 가 라이프사이클 관리.
- 여러 통합 테스트가 같은 컨테이너를 공유하려면 공통 추상 기반 클래스에 컨테이너를 두거나 재사용 모드를 켠다.

## 7. 테스트 데이터·픽스처

**빌더 패턴** — 의미 있는 값만 지정, 나머지는 합리적 기본값.
```java
class OrderFixture {
    static Order.OrderBuilder anOrder() {
        return Order.builder()
                .id(1L).status(OrderStatus.PENDING)
                .amount(BigDecimal.valueOf(100));
    }
}
// 사용: var o = anOrder().status(OrderStatus.PAID).build();
```

**@Sql** — 클래스패스 SQL 로 시드/정리.
```java
@Test
@Sql(scripts = "/sql/orders-seed.sql")
@Sql(scripts = "/sql/orders-clean.sql", executionPhase = AFTER_TEST_METHOD)
void queriesSeededData() { ... }
```

**트랜잭션 롤백** — `@SpringBootTest`/`@DataJpaTest` 의 테스트 메서드는 기본적으로 트랜잭션 롤백되어 상태가 새어나가지 않는다.
단, `RANDOM_PORT` 실제 HTTP 통합 테스트는 서버 스레드가 별도 트랜잭션이라 자동 롤백되지 않으니 명시적으로 정리한다.

## 8. 체크리스트

- [ ] 로직은 단위 테스트로 커버(컨텍스트 없이) — 가장 많은 비중.
- [ ] `@SpringBootTest` 는 꼭 필요한 통합 경로에만. 슬라이스로 대체 가능하면 슬라이스.
- [ ] 서로 다른 컨텍스트 설정(다른 `@MockBean` 조합)을 최소화 — 캐시 재사용되도록 설정 통일.
- [ ] Testcontainers 컨테이너는 `static` 재사용, 이미지 태그 고정(`postgres:16-alpine`).
- [ ] 결정성: 시간은 `Clock` 주입, 랜덤/UUID 는 시드·목, 정렬 없는 컬렉션 단정 금지(`containsExactlyInAnyOrder`).
- [ ] 외부 네트워크 의존 금지 — WireMock/목으로 대체.
- [ ] 단정은 AssertJ 로 명확하게, 하나의 테스트는 하나의 행위.
- [ ] 실패 메시지가 원인을 말하도록(`as("...")`, 의미 있는 픽스처명).
