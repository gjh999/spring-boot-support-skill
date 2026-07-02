# JPA 영속성 심화 가이드 (Spring Boot 3.5 · Hibernate 6)

`spring-boot-data-jpa` SKILL 의 심화 레퍼런스. 연관관계 상세, N+1 재현/해결 비교, Querydsl 셋업, Flyway 흐름, 트랜잭션 전파 표.

모든 import 는 `jakarta.persistence.*`. Hibernate 6 는 드라이버로 dialect 를 자동 감지한다.

---

## 1. 연관관계 매핑 상세

### 1.1 N:1 / 1:N (양방향) — Team ↔ Member

FK 는 항상 **N 쪽(`members.team_id`)** 에 존재. 따라서 연관관계 주인은 `Member.team`.

```java
@Entity
@Table(name = "teams")
public class Team {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    // 읽기 전용(주인 아님). FK 는 members 테이블에 있음
    @OneToMany(mappedBy = "team", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Member> members = new ArrayList<>();

    protected Team() {}
    public Team(String name) { this.name = name; }

    // 양방향 편의 메서드: 양쪽을 한 번에 세팅
    public void addMember(Member member) {
        members.add(member);
        member.assignTeam(this);
    }

    public List<Member> getMembers() { return members; }
    public Long getId() { return id; }
}
```

```java
@Entity
@Table(name = "members")
public class Member {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)   // 주인 + LAZY 필수
    @JoinColumn(name = "team_id", nullable = false,
                foreignKey = @ForeignKey(name = "fk_members_team"))
    private Team team;

    protected Member() {}
    public Member(String name) { this.name = name; }

    void assignTeam(Team team) { this.team = team; }   // 편의메서드 전용(package-private)
    public Team getTeam() { return team; }
}
```

주의:
- `mappedBy` 쪽에 `@JoinColumn` 을 두면 안 된다(주인이 둘이 되어 FK 가 잘못 관리됨).
- `cascade`/`orphanRemoval` 은 부모가 자식 생명주기를 소유할 때만.

### 1.2 1:1 — 어느 쪽에 FK 를 둘지 결정

```java
@Entity @Table(name = "members")
public class Member {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToOne(fetch = FetchType.LAZY, optional = false)   // 주인: FK 보유
    @JoinColumn(name = "profile_id", unique = true)
    private Profile profile;
}

@Entity @Table(name = "profiles")
public class Profile {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToOne(mappedBy = "profile", fetch = FetchType.LAZY)  // 미러(주인 아님)
    private Member member;
}
```

> `@OneToOne` LAZY 함정: **mappedBy(FK 없는) 쪽**은 프록시로 대체할 수 없어 Hibernate 가 EAGER 로 강제 로딩하는 경우가 있다(연관이 null 일 수 있어 프록시 생성 불가). 지연이 꼭 필요하면 FK 를 가진 주인 쪽에서 접근하거나, `@ManyToOne` 으로 모델링하거나, 조회 시 fetch join.

### 1.3 N:M — 연결 엔티티로 승격 (권장)

`@ManyToMany` 직접 사용은 조인 테이블에 컬럼 추가 불가·중간 데이터 제어 어려움. 아래처럼 엔티티로 푼다.

```java
@Entity @Table(name = "post_tags",
    uniqueConstraints = @UniqueConstraint(columnNames = {"post_id", "tag_id"}))
public class PostTag {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "post_id")
    private Post post;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "tag_id")
    private Tag tag;

    @Column(name = "tagged_at", nullable = false)
    private LocalDateTime taggedAt;   // 조인 테이블에 부가 컬럼 자유롭게 추가
}
```

---

## 2. N+1 재현 → 해결 비교

### 2.1 재현

```java
// Team 3건, 각 팀에 Member 여러 명. LAZY 인 members 를 루프에서 접근
List<Team> teams = teamRepository.findAll();         // (1) SELECT * FROM teams
for (Team t : teams) {
    System.out.println(t.getMembers().size());       // (N) 팀마다 SELECT * FROM members WHERE team_id=?
}
// 총 1 + N 쿼리
```

`show-sql` 로그:

```
select t1_0.id, t1_0.name from teams t1_0
select m1_0.team_id, m1_0.id, m1_0.name from members m1_0 where m1_0.team_id=?   -- team 1
select m1_0.team_id, m1_0.id, m1_0.name from members m1_0 where m1_0.team_id=?   -- team 2
select m1_0.team_id, m1_0.id, m1_0.name from members m1_0 where m1_0.team_id=?   -- team 3
```

### 2.2 해결 A — fetch join (한 방)

```java
@Query("select distinct t from Team t join fetch t.members")
List<Team> findAllWithMembers();
```
```
select distinct t1_0.id, t1_0.name, m1_0.team_id, m1_0.id, m1_0.name
from teams t1_0 join members m1_0 on t1_0.id = m1_0.team_id
```
- `distinct` 로 팀 중복 제거(Hibernate 6 는 엔티티 결과 중복을 기본 제거하지만 JPQL distinct 명시 권장).
- **제약**: 컬렉션 fetch join + `Pageable` → 전체를 메모리로 읽어 페이징(경고 `firstResult/maxResults specified with collection fetch; applying in memory`). 이 경우 B/C 사용.
- 컬렉션 fetch join 은 **한 번에 하나만**(둘 이상이면 MultipleBagFetchException). `Set` 사용 또는 `@BatchSize` 로 분리.

### 2.3 해결 B — `@EntityGraph`

```java
@EntityGraph(attributePaths = {"members"})
@Query("select t from Team t")
List<Team> findAllGraph();
// 파생 쿼리에도 부착 가능
@EntityGraph(attributePaths = {"members"})
List<Team> findByNameContaining(String keyword);
```
LEFT OUTER JOIN 으로 연관을 즉시 로딩. fetch join 과 성격은 유사하나 선언적.

### 2.4 해결 C — batch fetch size (페이징 병행 가능, 실무 기본)

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```
또는 컬렉션/엔티티에 `@BatchSize(size = 100)`.

```
select t1_0.id, t1_0.name from teams t1_0                                  -- (1)
select m1_0.team_id, m1_0.id, m1_0.name from members m1_0
  where m1_0.team_id in (?, ?, ?)                                          -- (1) IN 으로 묶음
```
- LAZY 유지 → 페이징과 자유롭게 조합 가능. N+1 을 `1 + ceil(N/size)` 로 감소.

### 2.5 선택 가이드

| 상황 | 권장 |
|---|---|
| 단건 + 연관 즉시 필요 | fetch join / EntityGraph |
| 목록 + 페이징 + 컬렉션 | **batch fetch size** (A 는 메모리 페이징 위험) |
| 화면 전용 읽기 | DTO projection (JPQL `new` / Querydsl) |
| 연관 2개 이상 컬렉션 | batch size 로 분리 (fetch join 중복/예외 회피) |

---

## 3. Querydsl 셋업 개요 (Boot 3.5 / Jakarta)

`build.gradle` — Jakarta 분류자(`:jakarta`)와 annotationProcessor 필수:

```groovy
dependencies {
    implementation 'com.querydsl:querydsl-jpa:5.1.0:jakarta'
    annotationProcessor 'com.querydsl:querydsl-apt:5.1.0:jakarta'
    annotationProcessor 'jakarta.annotation:jakarta.annotation-api'
    annotationProcessor 'jakarta.persistence:jakarta.persistence-api'
}
// Q타입은 build/generated/sources/annotationProcessor 에 생성됨(빌드 시 자동)
```

`JPAQueryFactory` 빈:

```java
@Configuration
public class QuerydslConfig {
    @Bean
    public JPAQueryFactory jpaQueryFactory(EntityManager em) {
        return new JPAQueryFactory(em);
    }
}
```

커스텀 리포지토리 조합:

```java
public interface MemberRepositoryCustom {
    Page<MemberDto> search(MemberSearchCond cond, Pageable pageable);
}

@RequiredArgsConstructor
public class MemberRepositoryImpl implements MemberRepositoryCustom {   // ...Impl 네이밍 규칙
    private final JPAQueryFactory query;

    @Override
    public Page<MemberDto> search(MemberSearchCond cond, Pageable pageable) {
        QMember m = QMember.member;
        List<MemberDto> content = query
            .select(Projections.constructor(MemberDto.class, m.id, m.name, m.email))
            .from(m)
            .where(statusEq(cond.status()), nameContains(cond.keyword()))   // null 이면 조건 무시
            .offset(pageable.getOffset())
            .limit(pageable.getPageSize())
            .fetch();

        JPAQuery<Long> countQuery = query.select(m.count()).from(m)
            .where(statusEq(cond.status()), nameContains(cond.keyword()));

        return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);  // 필요시에만 count 실행
    }

    private BooleanExpression statusEq(MemberStatus s) { return s == null ? null : QMember.member.status.eq(s); }
    private BooleanExpression nameContains(String k) { return k == null ? null : QMember.member.name.contains(k); }
}

public interface MemberRepository extends JpaRepository<Member, Long>, MemberRepositoryCustom { }
```
- `where(null)` 은 자동 무시 → `BooleanExpression` 메서드로 동적 조건을 깔끔하게 조립(Specification 보다 가독성 우수).

---

## 4. Flyway 마이그레이션 흐름

```
애플리케이션 기동
      │
      ▼
Flyway 실행 ── flyway_schema_history 조회 → 미적용 V 파일을 버전순 실행
      │           (적용된 파일 체크섬 검증; 변경돼 있으면 기동 실패)
      ▼
Hibernate ddl-auto: validate ── 엔티티 매핑 ↔ 실제 스키마 일치 검증
      │           (컬럼/타입/제약 불일치 시 기동 실패로 조기 발견)
      ▼
정상 기동
```

디렉터리·네이밍:

```
src/main/resources/db/migration/
├── V1__init.sql
├── V2__add_orders.sql
├── V3__add_index_on_status.sql
└── R__report_view.sql        # Repeatable: 체크섬 바뀌면 매 기동 재실행(뷰/함수)
```

운영 규칙:
- 이미 적용된 `V` 파일은 **절대 수정하지 않는다**. 스키마 되돌림/변경은 새 버전(V4, V5 …)으로.
- 파괴적 변경(`DROP COLUMN`, `DROP TABLE`, `TRUNCATE`)은 별도 버전 + **사전 DB 백업**(전역 규칙 `db-safe-migrate`) 후 진행.
- 데이터 이관이 필요한 컬럼 변경은 **확장→백필→축소** 3단계로 분리(무중단):
  1. `V10__add_new_col.sql` (nullable 새 컬럼 추가)
  2. `V11__backfill_new_col.sql` (기존 데이터 복사)
  3. `V12__drop_old_col.sql` (구 컬럼 제거 — 백업 후)
- PostgreSQL 은 Flyway 10+ 에서 `flyway-database-postgresql` runtime 모듈 필요.
- 테스트에서 스키마 재현: Testcontainers + Flyway 로 실제 DB 와 동일 마이그레이션 적용 권장(H2 로 대체 시 방언 차이 주의).

---

## 5. 트랜잭션 전파(Propagation) 표

`org.springframework.transaction.annotation.Propagation`.

| 전파 옵션 | 기존 트랜잭션 있을 때 | 기존 트랜잭션 없을 때 | 대표 용도 |
|---|---|---|---|
| **REQUIRED** (기본) | 그 트랜잭션에 **참여** | 새로 시작 | 일반적인 서비스 메서드 |
| **REQUIRES_NEW** | 기존을 **보류**하고 새 트랜잭션 시작(독립 커밋/롤백) | 새로 시작 | 로그/이력처럼 바깥 롤백과 무관하게 남겨야 할 때 |
| **NESTED** | savepoint 로 중첩(부분 롤백 가능, JDBC savepoint 지원 필요) | 새로 시작 | 부분 롤백 |
| **SUPPORTS** | 참여 | 트랜잭션 없이 실행 | 있으면 쓰고 없어도 되는 조회 |
| **NOT_SUPPORTED** | 기존을 보류하고 **비트랜잭션**으로 실행 | 비트랜잭션 | 트랜잭션 불필요한 무거운 작업 |
| **MANDATORY** | 참여 | **예외**(반드시 기존 필요) | 반드시 상위 트랜잭션 안에서만 호출돼야 하는 내부 로직 |
| **NEVER** | **예외** | 비트랜잭션 | 트랜잭션 금지 강제 |

주의:
- **REQUIRES_NEW** 는 커넥션을 하나 더 점유(기존 보류 + 새 커넥션). 풀 고갈·데드락 주의.
- 전파는 **AOP 프록시 경계를 넘을 때만** 적용 — 같은 빈 내부 self-invocation 은 프록시를 안 거쳐 전파 옵션이 무시된다. 별도 빈으로 분리하거나 self-injection.
- `readOnly = true` + `REQUIRED` 조합에서 바깥이 이미 쓰기 트랜잭션이면 readOnly 는 **참여 시 무시**될 수 있음(새로 시작하지 않으므로).
- 격리수준(`isolation`)/타임아웃(`timeout`)/`rollbackFor` 도 같은 프록시 규칙 적용.

전파 예시:

```java
@Service
public class OrderService {
    private final AuditLogService auditLogService;

    @Transactional                              // REQUIRED
    public void placeOrder(OrderCommand cmd) {
        // ... 주문 저장(실패 시 전체 롤백)
        auditLogService.record("ORDER_PLACED");  // 아래는 독립 커밋 → 주문 롤백돼도 로그는 남김
    }
}

@Service
public class AuditLogService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void record(String event) { /* 별도 트랜잭션 */ }
}
```
