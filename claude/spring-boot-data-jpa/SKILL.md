---
name: spring-boot-data-jpa
description: >-
  Spring Data JPA 로 영속성 계층을 설계·구현할 때 사용한다. Entity 매핑, 연관관계(1:N·N:1·N:M·fetch 전략),
  Repository(파생 쿼리·@Query·JPQL·Specification·Querydsl 개요), 페이징·정렬, 트랜잭션(@Transactional),
  Auditing(@CreatedDate/@LastModifiedDate), 데이터소스·HikariCP 설정, 마이그레이션(Flyway), N+1 회피를 포함한다.
  "엔티티/리포지토리/JPA/쿼리/연관관계/마이그레이션/DB 설정" 요청 시 사용.
---

# Spring Data JPA 영속성 계층

대상: **Spring Boot 3.5.x · Java 17 · Jakarta Persistence(`jakarta.persistence.*`) · Hibernate 6 · HikariCP · Flyway**

> 핵심 원칙
> - import 는 반드시 `jakarta.persistence.*` / `jakarta.transaction.*` (구 `javax.persistence` 아님).
> - 운영에서 `ddl-auto` 는 **`validate`**. 스키마는 Flyway 로만 변경한다.
> - 모든 연관관계 fetch 는 **LAZY 기본**. `@ManyToOne`·`@OneToOne` 은 명시적으로 `LAZY` 지정.
> - 조회 성능은 **N+1** 을 먼저 의심한다(`show-sql` 로 검증).

---

## 1. 데이터소스·JPA 설정 (`application.yml`)

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/appdb
    username: app
    password: ${DB_PASSWORD}          # 운영 시크릿은 환경변수로 주입
    driver-class-name: org.postgresql.Driver
    hikari:
      pool-name: app-pool
      maximum-pool-size: 10           # (core*2)+effective_spindle_count 근처에서 시작
      minimum-idle: 10                # 보통 maximum 과 동일하게 고정
      connection-timeout: 3000        # ms, 커넥션 못 얻으면 실패(무한대기 금지)
      idle-timeout: 600000            # 10m
      max-lifetime: 1800000           # 30m, DB/LB wait_timeout 보다 짧게
      auto-commit: false              # JPA 트랜잭션이 커밋 경계를 관리

  jpa:
    open-in-view: false               # OSIV 끔 (지연로딩을 트랜잭션 밖으로 새지 않게)
    hibernate:
      ddl-auto: validate              # 운영/스테이징 권장. 스키마 변경은 Flyway 담당
    properties:
      hibernate:
        format_sql: true
        jdbc.batch_size: 50           # 배치 INSERT/UPDATE 묶음
        order_inserts: true
        order_updates: true
        default_batch_fetch_size: 100 # N+1 완화(IN 절 배치 로딩)
    # dialect 는 Hibernate 6 가 드라이버로 자동 감지 → 명시 불필요

  flyway:
    enabled: true
    baseline-on-migrate: true
    locations: classpath:db/migration
```

프로파일별 분리 (`application-local.yml` / `application-prod.yml`):

```yaml
# application-local.yml  — 개발 편의
spring:
  jpa:
    show-sql: true                    # 개발에서만. 운영은 로거로 대체
    hibernate:
      ddl-auto: validate              # 로컬도 validate 권장, 스키마는 Flyway
logging:
  level:
    org.hibernate.SQL: debug
    org.hibernate.orm.jdbc.bind: trace   # Hibernate 6: 바인딩 파라미터 로깅 경로
```

- `open-in-view: false` 를 명시적으로 끄는 것을 권장(경고 억제 + 지연로딩 범위를 트랜잭션으로 한정).
- `ddl-auto` 값: `none`/`validate`/`update`/`create`/`create-drop`. **운영은 절대 `update`/`create` 금지**.

---

## 2. Entity 매핑

```java
import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(
    name = "members",
    uniqueConstraints = @UniqueConstraint(name = "uk_members_email", columnNames = "email"),
    indexes = @Index(name = "idx_members_status", columnList = "status")
)
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // PG: SERIAL/IDENTITY. 시퀀스면 SEQUENCE + @SequenceGenerator
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, unique = true, length = 255)
    private String email;

    @Enumerated(EnumType.STRING)            // ORDINAL 금지 — enum 순서 바뀌면 데이터 깨짐
    @Column(nullable = false, length = 20)
    private MemberStatus status = MemberStatus.ACTIVE;

    @Embedded
    private Address address;                // 값 타입(§ 아래)

    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    protected Member() {}                    // JPA 는 no-arg 생성자 필요(protected 로 외부 무분별 생성 차단)

    public Member(String name, String email) {
        this.name = name;
        this.email = email;
    }
    // getter / 도메인 메서드 ... (setter 남발 금지)
}
```

Enum:

```java
public enum MemberStatus { ACTIVE, DORMANT, WITHDRAWN }
```

값 타입(`@Embeddable`) — 불변으로 설계:

```java
@Embeddable
public class Address {
    @Column(name = "zipcode", length = 10)
    private String zipcode;
    @Column(name = "street", length = 200)
    private String street;

    protected Address() {}
    public Address(String zipcode, String street) {
        this.zipcode = zipcode;
        this.street = street;
    }
    // equals/hashCode 를 값 기준으로 구현
}
```

주의:
- **PK 타입은 `Long`(래퍼)** — `null` 로 "아직 미영속" 상태 구분.
- `GenerationType.IDENTITY` 는 INSERT 시점에 PK 확정 → **JDBC 배치 INSERT 가 비활성**된다. 대량 삽입이 중요하면 `SEQUENCE` 전략 고려.
- 날짜/시간은 `LocalDate`/`LocalDateTime`/`Instant`(Hibernate 6 기본 지원). `java.util.Date` 지양.
- Lombok 사용 시 `@Data`/`@EqualsAndHashCode` 전체 필드 남발 금지(연관관계 → StackOverflow/무한 로딩). id 기준 `equals` 권장.

---

## 3. 연관관계

기본 방향: **연관관계의 주인은 FK 를 가진 쪽(다대일의 `@ManyToOne`)**, 반대편은 `mappedBy` 읽기 전용.

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)   // ★ 반드시 LAZY
    @JoinColumn(name = "member_id", nullable = false,
                foreignKey = @ForeignKey(name = "fk_orders_member"))
    private Member member;

    @OneToMany(mappedBy = "order",           // 주인 아님(읽기 전용)
               cascade = CascadeType.ALL,     // 부모 저장/삭제 전파
               orphanRemoval = true)          // 컬렉션에서 빠지면 DELETE
    private List<OrderItem> items = new ArrayList<>();

    // 양방향 편의 메서드 — 양쪽 참조를 함께 세팅해 정합성 유지
    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);
    }
}
```

```java
@Entity
@Table(name = "order_items")
public class OrderItem {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    void setOrder(Order order) { this.order = order; }  // 패키지 전용 — 편의메서드로만 호출
}
```

fetch 전략 주의:
- `@ManyToOne`/`@OneToOne` **기본이 EAGER** → 반드시 `fetch = LAZY` 로 덮어쓴다.
- `@OneToMany`/`@ManyToMany` 는 기본 LAZY(그대로 둔다).
- 특정 화면에서 함께 필요한 연관은 **쿼리 시점의 fetch join / `@EntityGraph`** 로 로딩(매핑에 EAGER 박지 말 것).

다대다(`@ManyToMany`)는 **연결 엔티티로 풀어쓰기를 권장**(중간 테이블에 컬럼 추가·조회 제어 불가 문제):

```java
// 권장: 조인 테이블을 엔티티로 승격
@Entity @Table(name = "post_tags")
public class PostTag {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "post_id") private Post post;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "tag_id")  private Tag  tag;
}
```

cascade/orphanRemoval:
- `CascadeType.ALL` + `orphanRemoval=true` 는 **부모가 자식 생명주기를 전적으로 소유**할 때만(예: Order↔OrderItem). 공유 참조되는 엔티티엔 쓰지 말 것.

---

## 4. Repository

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    // 1) 파생 쿼리 — 메서드 이름으로 쿼리 생성
    Optional<Member> findByEmail(String email);
    List<Member> findByStatusAndNameContaining(MemberStatus status, String keyword);
    boolean existsByEmail(String email);
    long countByStatus(MemberStatus status);

    // 2) @Query (JPQL) — 이름 있는 파라미터
    @Query("select m from Member m where m.status = :status order by m.createdAt desc")
    List<Member> findActive(@Param("status") MemberStatus status);

    // 3) fetch join 으로 N+1 회피 + DTO 조회
    @Query("select distinct m from Member m join fetch m.orders where m.id = :id")
    Optional<Member> findWithOrders(@Param("id") Long id);

    // 4) DTO Projection (생성자 표현식)
    @Query("select new com.example.member.MemberSummary(m.id, m.name, m.email) from Member m")
    List<MemberSummary> findSummaries();

    // 5) native query
    @Query(value = "select * from members where email = :email", nativeQuery = true)
    Optional<Member> findByEmailNative(@Param("email") String email);

    // 6) 벌크 수정 — @Modifying 필수, 영속성 컨텍스트와 불일치 주의
    @Modifying(clearAutomatically = true)   // 실행 후 1차 캐시 clear
    @Query("update Member m set m.status = :to where m.status = :from")
    int bulkUpdateStatus(@Param("from") MemberStatus from, @Param("to") MemberStatus to);
}
```

Projection 종류:
- **인터페이스 Projection**: `interface NameOnly { String getName(); }` → 반환타입으로 지정하면 필요한 컬럼만 조회.
- **클래스(DTO) Projection**: JPQL `new` 생성자 표현식 또는 record.

Specification(동적 쿼리) 개요 — `JpaSpecificationExecutor` 상속:

```java
public interface MemberRepository
    extends JpaRepository<Member, Long>, JpaSpecificationExecutor<Member> { }

// 사용
Specification<Member> spec = (root, query, cb) -> cb.equal(root.get("status"), MemberStatus.ACTIVE);
if (keyword != null) spec = spec.and((r, q, cb) -> cb.like(r.get("name"), "%" + keyword + "%"));
Page<Member> page = memberRepository.findAll(spec, pageable);
```

Querydsl 은 타입 안전 동적 쿼리에 더 강력(개요는 references 문서 참조).

---

## 5. 페이징·정렬

```java
// 컨트롤러/서비스
Pageable pageable = PageRequest.of(0, 20, Sort.by(Sort.Direction.DESC, "createdAt"));
Page<Member> page = memberRepository.findByStatus(MemberStatus.ACTIVE, pageable);

page.getContent();        // 현재 페이지 데이터
page.getTotalElements();  // 전체 개수 (count 쿼리 추가 실행)
page.getTotalPages();
page.hasNext();
```

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
    Page<Member> findByStatus(MemberStatus status, Pageable pageable);
    Slice<Member> findByNameContaining(String keyword, Pageable pageable); // count 안 함(무한스크롤)
}
```

- `Page` = 데이터 + **총 개수 count 쿼리**(느릴 수 있음). 무한 스크롤/더보기는 `Slice`(count 미실행).
- fetch join + 페이징을 **컬렉션**에 함께 쓰면 메모리 페이징 경고 발생 → `@BatchSize`/`default_batch_fetch_size` 또는 `@EntityGraph` 로 대체.

---

## 6. 트랜잭션 (`@Transactional`)

```java
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional(readOnly = true)   // 클래스 기본: 조회 트랜잭션
public class MemberService {

    private final MemberRepository memberRepository;
    public MemberService(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    @Transactional                // 쓰기 메서드만 개별 override
    public Long register(String name, String email) {
        if (memberRepository.existsByEmail(email))
            throw new IllegalStateException("중복 이메일");
        return memberRepository.save(new Member(name, email)).getId();
    }

    public Member get(Long id) {  // readOnly 상속
        return memberRepository.findById(id)
            .orElseThrow(() -> new NoSuchElementException("없음: " + id));
    }
}
```

핵심:
- **트랜잭션 경계는 서비스 계층**. 리포지토리 개별 호출에 걸지 않는다.
- `readOnly = true` 는 flush 모드를 MANUAL 로 바꿔 dirty checking 스냅샷/불필요한 flush 를 줄임(성능·안전).
- 반드시 `org.springframework.transaction.annotation.Transactional` (jakarta 것 아님) 사용 — 전파/격리 옵션 지원.
- **프록시 함정**: 같은 클래스 내부에서 `this.otherMethod()` 로 `@Transactional` 메서드 호출 시 **AOP 프록시를 안 거쳐 트랜잭션이 안 걸린다**. 다른 빈으로 분리하거나 self-injection.
- `@Transactional` 은 **public 메서드**에만 적용(프록시 기반). private/final 무효.
- 롤백은 기본적으로 **unchecked(RuntimeException)** 에서만. checked 예외 롤백은 `rollbackFor` 지정.
- 지연로딩은 트랜잭션(또는 영속성 컨텍스트) 안에서만 — `open-in-view: false` 이므로 컨트롤러에서 LAZY 접근하면 `LazyInitializationException`. 필요한 데이터는 서비스에서 로딩/DTO 변환.

전파(`propagation`) 요약은 references 문서의 표 참조.

---

## 7. Auditing

```java
@Configuration
@EnableJpaAuditing                 // 부트 클래스나 별도 config 에 1회
public class JpaAuditingConfig {
    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
            .map(Authentication::getName);      // 없으면 Optional.empty()
    }
}
```

공통 상위 클래스:

```java
import org.springframework.data.annotation.*;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseTimeEntity {

    @CreatedDate
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    @CreatedBy
    @Column(name = "created_by", updatable = false, length = 100)
    private String createdBy;

    @LastModifiedBy
    @Column(name = "updated_by", length = 100)
    private String updatedBy;
}
```

- 엔티티가 `extends BaseTimeEntity` 하면 저장/수정 시 자동 채워짐.
- `@CreatedBy`/`@LastModifiedBy` 는 `AuditorAware` 빈 필요.
- `spring.jpa.properties.org.hibernate.envers` 수준의 리비전 이력은 Hibernate Envers 로 별도.

---

## 8. N+1 문제

증상: 목록 N건 조회 후 각 건의 연관을 접근할 때 연관마다 SELECT 가 추가로 나가 **1 + N 쿼리** 발생.

- **원인**: LAZY 컬렉션/연관을 루프에서 접근하거나, EAGER 매핑이 각 엔티티마다 개별 쿼리로 로딩.
- **탐지**: `show-sql`(또는 `org.hibernate.SQL=debug`) 로 동일 형태 SELECT 가 반복되는지 확인. `datasource-proxy`/p6spy 로 쿼리 카운트.
- **해결**:
  1. **fetch join** — `@Query("select distinct t from Team t join fetch t.members")` (한 방 쿼리). 단, 컬렉션 fetch join + 페이징은 부적합.
  2. **`@EntityGraph`** — 파생 쿼리에 얹어 연관을 즉시 로딩:
     ```java
     @EntityGraph(attributePaths = {"orders"})
     List<Member> findAll();
     ```
  3. **batch size** — `default_batch_fetch_size: 100`(전역) 또는 `@BatchSize(size = 100)`(엔티티/컬렉션). LAZY 를 유지하면서 `IN (?, ?, …)` 로 묶어 N → N/100 로 감소. **페이징과 병행 가능**해 실무 기본값으로 좋다.
  4. **DTO 직접 조회** — 화면 전용 쿼리는 JPQL `new`/Querydsl projection 으로 필요한 컬럼만.

권장 조합: **batch_fetch_size 전역 설정 + 필요한 화면만 fetch join/EntityGraph**.

---

## 9. 마이그레이션 (Flyway)

의존성(`build.gradle`):

```groovy
implementation 'org.flywaydb:flyway-core'
runtimeOnly   'org.flywaydb:flyway-database-postgresql'   // PG 는 별도 모듈 필요(Flyway 10+)
```

파일 위치·네이밍 `src/main/resources/db/migration/`:

```
V1__init.sql
V2__add_order_tables.sql
V2_1__seed_codes.sql
R__refresh_view.sql          # 반복 실행(Repeatable) 마이그레이션
```

```sql
-- V1__init.sql
CREATE TABLE members (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(255) NOT NULL,
    status      VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE',
    created_at  TIMESTAMP    NOT NULL DEFAULT now(),
    updated_at  TIMESTAMP    NOT NULL DEFAULT now(),
    CONSTRAINT uk_members_email UNIQUE (email)
);
```

규칙:
- **V + 버전 + `__` + 설명**. 적용된 마이그레이션은 **절대 수정 금지**(체크섬 검증 실패). 변경은 새 버전으로.
- `ddl-auto: validate` 와 병행: **Flyway 가 스키마를 만들고**, Hibernate 는 시작 시 엔티티↔스키마 **일치만 검증**. 불일치면 기동 실패로 조기 발견.
- 실행 순서: Flyway 마이그레이션 → 그 다음 Hibernate `validate`(Spring Boot 가 순서 보장).
- `flyway_schema_history` 테이블에 적용 이력이 기록됨. 롤백(undo)은 유료 기능이므로 보상 마이그레이션(새 V 파일)으로 처리.
- 파괴적 변경(`DROP`/`TRUNCATE`) 전에는 DB 백업 필수(전역 규칙: `db-safe-migrate`).

---

## 10. 체크리스트

- [ ] import 가 전부 `jakarta.persistence.*` 인가 (`javax` 잔재 없음)
- [ ] 운영 `ddl-auto: validate`, 스키마 변경은 Flyway 로만
- [ ] 모든 `@ManyToOne`/`@OneToOne` 에 `fetch = LAZY` 명시했는가
- [ ] 양방향 연관에 편의 메서드로 양쪽 정합성 유지, `mappedBy` 로 주인 지정
- [ ] `@Enumerated(EnumType.STRING)` 사용(ORDINAL 금지)
- [ ] 트랜잭션 경계가 서비스 계층, 조회는 `readOnly = true`
- [ ] 내부 self-invocation 으로 `@Transactional` 무효화되지 않는가
- [ ] `open-in-view: false` + LAZY 접근을 서비스/트랜잭션 안에서 처리
- [ ] 목록 조회에서 N+1 확인(show-sql), batch_fetch_size/fetch join/EntityGraph 적용
- [ ] 페이징은 `Page`(count 필요)/`Slice`(무한스크롤) 구분
- [ ] Auditing 필요 시 `@EnableJpaAuditing` + `BaseTimeEntity` 상속
- [ ] Flyway 파일명 규칙, 적용된 파일 미수정, 파괴적 변경 전 백업
- [ ] HikariCP `max-lifetime` < DB/LB idle timeout, `connection-timeout` 유한값
