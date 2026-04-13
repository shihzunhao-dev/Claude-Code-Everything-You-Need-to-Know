---
name: springboot-tdd
description: 使用 JUnit 5、Mockito、MockMvc、Testcontainers 和 JaCoCo 進行 Spring Boot 的測試驅動開發。新增功能、修復 bug 或重構時使用。
origin: ECC
---

# Spring Boot TDD 工作流程

含 80%+ 覆蓋率（單元 + 整合）的 Spring Boot 服務 TDD 指南。

## 使用時機

- 新功能或端點
- Bug 修復或重構
- 新增資料存取邏輯或安全規則

## 工作流程

1) 先撰寫測試（應失敗）
2) 實作最少程式碼以通過
3) 測試綠燈時重構
4) 強制覆蓋率（JaCoCo）

## 單元測試（JUnit 5 + Mockito）

```java
@ExtendWith(MockitoExtension.class)
class MarketServiceTest {
  @Mock MarketRepository repo;
  @InjectMocks MarketService service;

  @Test
  void createsMarket() {
    CreateMarketRequest req = new CreateMarketRequest("name", "desc", Instant.now(), List.of("cat"));
    when(repo.save(any())).thenAnswer(inv -> inv.getArgument(0));

    Market result = service.create(req);

    assertThat(result.name()).isEqualTo("name");
    verify(repo).save(any());
  }
}
```

模式：
- Arrange-Act-Assert
- 避免部分 mock；偏好明確的 stubbing
- 變體使用 `@ParameterizedTest`

## Web 層測試（MockMvc）

```java
@WebMvcTest(MarketController.class)
class MarketControllerTest {
  @Autowired MockMvc mockMvc;
  @MockBean MarketService marketService;

  @Test
  void returnsMarkets() throws Exception {
    when(marketService.list(any())).thenReturn(Page.empty());

    mockMvc.perform(get("/api/markets"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.content").isArray());
  }
}
```

## 整合測試（SpringBootTest）

```java
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class MarketIntegrationTest {
  @Autowired MockMvc mockMvc;

  @Test
  void createsMarket() throws Exception {
    mockMvc.perform(post("/api/markets")
        .contentType(MediaType.APPLICATION_JSON)
        .content("""
          {"name":"Test","description":"Desc","endDate":"2030-01-01T00:00:00Z","categories":["general"]}
        """))
      .andExpect(status().isCreated());
  }
}
```

## 持久層測試（DataJpaTest）

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Import(TestContainersConfig.class)
class MarketRepositoryTest {
  @Autowired MarketRepository repo;

  @Test
  void savesAndFinds() {
    MarketEntity entity = new MarketEntity();
    entity.setName("Test");
    repo.save(entity);

    Optional<MarketEntity> found = repo.findByName("Test");
    assertThat(found).isPresent();
  }
}
```

## Testcontainers

- 使用可重複使用的 Postgres/Redis 容器以模擬生產環境
- 透過 `@DynamicPropertySource` 將 JDBC URL 注入 Spring context

## 覆蓋率（JaCoCo）

Maven 片段：
```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.14</version>
  <executions>
    <execution>
      <goals><goal>prepare-agent</goal></goals>
    </execution>
    <execution>
      <id>report</id>
      <phase>verify</phase>
      <goals><goal>report</goal></goals>
    </execution>
  </executions>
</plugin>
```

## 斷言

- 偏好 AssertJ（`assertThat`）以提高可讀性
- JSON 回應使用 `jsonPath`
- 例外使用 `assertThatThrownBy(...)`

## 測試資料 Builder

```java
class MarketBuilder {
  private String name = "Test";
  MarketBuilder withName(String name) { this.name = name; return this; }
  Market build() { return new Market(null, name, MarketStatus.ACTIVE); }
}
```

## CI 指令

- Maven：`mvn -T 4 test` 或 `mvn verify`
- Gradle：`./gradlew test jacocoTestReport`

**記住**：保持測試快速、獨立和確定性。測試行為，而非實作細節。
