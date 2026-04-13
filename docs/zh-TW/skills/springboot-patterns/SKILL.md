---
name: springboot-patterns
description: Spring Boot 架構模式、REST API 設計、分層服務、資料存取、快取、非同步處理和日誌記錄。用於 Java Spring Boot 後端工作。
origin: ECC
---

# Spring Boot 開發模式

用於可擴展的生產級服務的 Spring Boot 架構和 API 模式。

## 啟動時機

- 使用 Spring MVC 或 WebFlux 建立 REST API
- 建構 controller → service → repository 層
- 設定 Spring Data JPA、快取或非同步處理
- 新增驗證、例外處理或分頁
- 設定 dev/staging/production 環境的 profile
- 使用 Spring Events 或 Kafka 實作事件驅動模式

## REST API 結構

```java
@RestController
@RequestMapping("/api/markets")
@Validated
class MarketController {
  private final MarketService marketService;

  MarketController(MarketService marketService) {
    this.marketService = marketService;
  }

  @GetMapping
  ResponseEntity<Page<MarketResponse>> list(
      @RequestParam(defaultValue = "0") int page,
      @RequestParam(defaultValue = "20") int size) {
    Page<Market> markets = marketService.list(PageRequest.of(page, size));
    return ResponseEntity.ok(markets.map(MarketResponse::from));
  }

  @PostMapping
  ResponseEntity<MarketResponse> create(@Valid @RequestBody CreateMarketRequest request) {
    Market market = marketService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(MarketResponse.from(market));
  }
}
```

## Repository 模式（Spring Data JPA）

```java
public interface MarketRepository extends JpaRepository<MarketEntity, Long> {
  @Query("select m from MarketEntity m where m.status = :status order by m.volume desc")
  List<MarketEntity> findActive(@Param("status") MarketStatus status, Pageable pageable);
}
```

## 含 Transaction 的 Service 層

```java
@Service
public class MarketService {
  private final MarketRepository repo;

  public MarketService(MarketRepository repo) {
    this.repo = repo;
  }

  @Transactional
  public Market create(CreateMarketRequest request) {
    MarketEntity entity = MarketEntity.from(request);
    MarketEntity saved = repo.save(entity);
    return Market.from(saved);
  }
}
```

## DTO 和驗證

```java
public record CreateMarketRequest(
    @NotBlank @Size(max = 200) String name,
    @NotBlank @Size(max = 2000) String description,
    @NotNull @FutureOrPresent Instant endDate,
    @NotEmpty List<@NotBlank String> categories) {}
```

## 例外處理

```java
@ControllerAdvice
class GlobalExceptionHandler {
  @ExceptionHandler(MethodArgumentNotValidException.class)
  ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException ex) {
    String message = ex.getBindingResult().getFieldErrors().stream()
        .map(e -> e.getField() + ": " + e.getDefaultMessage())
        .collect(Collectors.joining(", "));
    return ResponseEntity.badRequest().body(ApiError.validation(message));
  }

  @ExceptionHandler(Exception.class)
  ResponseEntity<ApiError> handleGeneric(Exception ex) {
    return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
        .body(ApiError.of("Internal server error"));
  }
}
```

## 快取

需要在設定類別上加 `@EnableCaching`。

```java
@Cacheable(value = "market", key = "#id")
public Market getById(Long id) {
  return repo.findById(id)
      .map(Market::from)
      .orElseThrow(() -> new EntityNotFoundException("Market not found"));
}

@CacheEvict(value = "market", key = "#id")
public void evict(Long id) {}
```

## 非同步處理

需要在設定類別上加 `@EnableAsync`。

```java
@Async
public CompletableFuture<Void> sendAsync(Notification notification) {
  return CompletableFuture.completedFuture(null);
}
```

## 日誌記錄（SLF4J）

```java
private static final Logger log = LoggerFactory.getLogger(ReportService.class);

public Report generate(Long marketId) {
  log.info("generate_report marketId={}", marketId);
  try {
    // logic
  } catch (Exception ex) {
    log.error("generate_report_failed marketId={}", marketId, ex);
    throw ex;
  }
  return new Report();
}
```

## 分頁和排序

```java
PageRequest page = PageRequest.of(pageNumber, pageSize, Sort.by("createdAt").descending());
Page<Market> results = marketService.list(page);
```

## 可觀測性

- 結構化日誌（JSON）透過 Logback encoder
- 指標：Micrometer + Prometheus/OTel
- Tracing：Micrometer Tracing 含 OpenTelemetry 或 Brave backend

## 生產預設值

- 偏好建構子注入，避免欄位注入
- Spring Boot 3+ 啟用 `spring.mvc.problemdetails.enabled=true` 以取得 RFC 7807 錯誤
- 依工作負載設定 HikariCP 連線池大小，設定逾時
- 查詢使用 `@Transactional(readOnly = true)`
- 適當時透過 `@NonNull` 和 `Optional` 強制 null 安全性

**記住**：保持 controller 精簡、service 專注、repository 簡單，並集中處理錯誤。以可維護性和可測試性為優化目標。
