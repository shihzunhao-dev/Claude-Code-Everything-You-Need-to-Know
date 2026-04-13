---
name: jpa-patterns
description: Spring Boot 中 JPA/Hibernate 的實體設計、關聯關係、查詢最佳化、交易、稽核、索引、分頁及連線池模式。
origin: ECC
---

# JPA/Hibernate 模式

用於 Spring Boot 中的資料建模、Repository 及效能調整。

## 啟用時機

- 設計 JPA 實體和資料表映射
- 定義關聯關係（@OneToMany、@ManyToOne、@ManyToMany）
- 最佳化查詢（N+1 防止、fetch 策略、projection）
- 設定交易、稽核或軟刪除
- 設定分頁、排序或自訂 Repository 方法
- 調整連線池（HikariCP）或二級快取

## 實體設計

```java
@Entity
@Table(name = "markets", indexes = {
  @Index(name = "idx_markets_slug", columnList = "slug", unique = true)
})
@EntityListeners(AuditingEntityListener.class)
public class MarketEntity {
  @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
  private Long id;

  @Column(nullable = false, length = 200)
  private String name;

  @Column(nullable = false, unique = true, length = 120)
  private String slug;

  @Enumerated(EnumType.STRING)
  private MarketStatus status = MarketStatus.ACTIVE;

  @CreatedDate private Instant createdAt;
  @LastModifiedDate private Instant updatedAt;
}
```

啟用稽核：
```java
@Configuration
@EnableJpaAuditing
class JpaConfig {}
```

## 關聯關係與 N+1 防止

```java
@OneToMany(mappedBy = "market", cascade = CascadeType.ALL, orphanRemoval = true)
private List<PositionEntity> positions = new ArrayList<>();
```

- 預設使用 lazy loading；查詢中需要時使用 `JOIN FETCH`
- 避免對集合使用 `EAGER`；讀取路徑使用 DTO projection

```java
@Query("select m from MarketEntity m left join fetch m.positions where m.id = :id")
Optional<MarketEntity> findWithPositions(@Param("id") Long id);
```

## Repository 模式

```java
public interface MarketRepository extends JpaRepository<MarketEntity, Long> {
  Optional<MarketEntity> findBySlug(String slug);

  @Query("select m from MarketEntity m where m.status = :status")
  Page<MarketEntity> findByStatus(@Param("status") MarketStatus status, Pageable pageable);
}
```

- 使用 projection 進行輕量查詢：
```java
public interface MarketSummary {
  Long getId();
  String getName();
  MarketStatus getStatus();
}
Page<MarketSummary> findAllBy(Pageable pageable);
```

## 交易

- 在 service 方法上標注 `@Transactional`
- 讀取路徑使用 `@Transactional(readOnly = true)` 以最佳化
- 謹慎選擇 propagation；避免長時間執行的交易

```java
@Transactional
public Market updateStatus(Long id, MarketStatus status) {
  MarketEntity entity = repo.findById(id)
      .orElseThrow(() -> new EntityNotFoundException("Market"));
  entity.setStatus(status);
  return Market.from(entity);
}
```

## 分頁

```java
PageRequest page = PageRequest.of(pageNumber, pageSize, Sort.by("createdAt").descending());
Page<MarketEntity> markets = repo.findByStatus(MarketStatus.ACTIVE, page);
```

對於游標式分頁，在 JPQL 中加入 `id > :lastId` 並排序。

## 索引與效能

- 為常見過濾條件（`status`、`slug`、外鍵）新增索引
- 使用符合查詢模式的複合索引（`status, created_at`）
- 避免 `select *`；只 projection 需要的欄位
- 使用 `saveAll` 和 `hibernate.jdbc.batch_size` 批次寫入

## 連線池（HikariCP）

建議屬性：
```
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.validation-timeout=5000
```

PostgreSQL LOB 處理，新增：
```
spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true
```

## 快取

- 一級快取是每個 EntityManager 的；避免跨交易保持實體
- 對讀取密集的實體，謹慎考慮二級快取；驗證逐出策略

## 資料庫遷移

- 使用 Flyway 或 Liquibase；絕不在生產環境依賴 Hibernate auto DDL
- 保持遷移冪等且累加；避免在沒有計畫的情況下刪除欄位

## 測試資料存取

- 偏好搭配 Testcontainers 的 `@DataJpaTest` 以模擬生產環境
- 使用 log 斷言 SQL 效率：設定 `logging.level.org.hibernate.SQL=DEBUG` 和 `logging.level.org.hibernate.orm.jdbc.bind=TRACE` 查看參數值

**記住**：保持實體精簡、查詢有意圖、交易簡短。用 fetch 策略和 projection 防止 N+1，並為你的讀寫路徑建立索引。
