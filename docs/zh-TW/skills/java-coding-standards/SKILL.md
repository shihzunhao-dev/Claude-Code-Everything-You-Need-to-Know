---
name: java-coding-standards
description: "Spring Boot 服務的 Java 程式碼標準：命名、不可變性、Optional 使用、streams、例外、泛型及專案佈局。"
origin: ECC
---

# Java 程式碼標準

適用於 Spring Boot 服務中可讀、可維護的 Java（17+）程式碼標準。

## 啟用時機

- 在 Spring Boot 專案中撰寫或審查 Java 程式碼
- 強制執行命名、不可變性或例外處理慣例
- 使用 records、sealed classes 或 pattern matching（Java 17+）
- 審查 Optional、streams 或泛型的使用
- 組織套件和專案佈局

## 核心原則

- 偏好清晰而非巧妙
- 預設不可變；最小化共享可變狀態
- 以有意義的例外快速失敗
- 一致的命名和套件結構

## 命名

```java
// PASS: Classes/Records: PascalCase
public class MarketService {}
public record Money(BigDecimal amount, Currency currency) {}

// PASS: Methods/fields: camelCase
private final MarketRepository marketRepository;
public Market findBySlug(String slug) {}

// PASS: Constants: UPPER_SNAKE_CASE
private static final int MAX_PAGE_SIZE = 100;
```

## 不可變性

```java
// PASS: 偏好 records 和 final 欄位
public record MarketDto(Long id, String name, MarketStatus status) {}

public class Market {
  private final Long id;
  private final String name;
  // 只有 getter，沒有 setter
}
```

## Optional 使用

```java
// PASS: 從 find* 方法回傳 Optional
Optional<Market> market = marketRepository.findBySlug(slug);

// PASS: 使用 Map/flatMap 而非 get()
return market
    .map(MarketResponse::from)
    .orElseThrow(() -> new EntityNotFoundException("Market not found"));
```

## Streams 最佳實踐

```java
// PASS: 使用 streams 進行轉換，保持 pipeline 簡短
List<String> names = markets.stream()
    .map(Market::name)
    .filter(Objects::nonNull)
    .toList();

// FAIL: 避免複雜的巢狀 streams；偏好用迴圈保持清晰
```

## 例外

- 對領域錯誤使用 unchecked exceptions；用上下文包裝技術例外
- 建立領域專屬例外（例如 `MarketNotFoundException`）
- 避免廣泛的 `catch (Exception ex)`，除非是集中記錄/重拋

```java
throw new MarketNotFoundException(slug);
```

## 泛型與型別安全

- 避免 raw types；宣告泛型參數
- 偏好有界泛型用於可重用的工具程式

```java
public <T extends Identifiable> Map<Long, T> indexById(Collection<T> items) { ... }
```

## 專案結構（Maven/Gradle）

```
src/main/java/com/example/app/
  config/
  controller/
  service/
  repository/
  domain/
  dto/
  util/
src/main/resources/
  application.yml
src/test/java/... (mirrors main)
```

## 格式與風格

- 一致使用 2 或 4 個空格（專案標準）
- 每個檔案一個公開的頂層型別
- 方法保持簡短且專注；提取輔助方法
- 成員順序：常數、欄位、建構子、公開方法、protected、private

## 應避免的程式碼壞味道

- 過長參數列表 → 使用 DTO/builder
- 深層巢狀 → 早期回傳
- 魔法數字 → 具名常數
- 靜態可變狀態 → 偏好依賴注入
- 靜默的 catch 區塊 → 記錄並處理或重拋

## Logging

```java
private static final Logger log = LoggerFactory.getLogger(MarketService.class);
log.info("fetch_market slug={}", slug);
log.error("failed_fetch_market slug={}", slug, ex);
```

## Null 處理

- 只有在無法避免時才接受 `@Nullable`；否則使用 `@NonNull`
- 在輸入上使用 Bean Validation（`@NotNull`、`@NotBlank`）

## 測試期望

- JUnit 5 + AssertJ 用於流暢斷言
- Mockito 用於 mocking；盡可能避免部分 mock
- 偏好確定性測試；不要有隱藏的 sleep

**記住**：保持程式碼有意圖、型別明確且可觀察。在有充分理由之前，優化可維護性而非微調效能。
