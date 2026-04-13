---
name: springboot-verification
description: Spring Boot 專案的驗證循環：建置、靜態分析、含覆蓋率的測試、安全掃描和 diff 審查，在發布或 PR 之前執行。
origin: ECC
---

# Spring Boot 驗證循環

PR 之前、重大變更之後和部署前執行。

## 啟動時機

- 在為 Spring Boot 服務開啟 pull request 之前
- 重大重構或依賴升級之後
- staging 或生產環境的預部署驗證
- 執行完整的 build → lint → test → security scan pipeline
- 驗證測試覆蓋率是否達到閾值

## 階段 1：建置

```bash
mvn -T 4 clean verify -DskipTests
# 或
./gradlew clean assemble -x test
```

若建置失敗，停止並修復。

## 階段 2：靜態分析

```bash
mvn -T 4 spotbugs:check pmd:check checkstyle:check
# 或
./gradlew checkstyleMain pmdMain spotbugsMain
```

## 階段 3：測試 + 覆蓋率

```bash
mvn -T 4 test
mvn jacoco:report   # 驗證 80%+ 覆蓋率
# 或
./gradlew test jacocoTestReport
```

報告：
- 總測試數、通過/失敗
- 覆蓋率 %（行/分支）

### 含 Testcontainers 的整合測試

使用真實資料庫而非 H2 進行測試：

```java
@SpringBootTest
@Testcontainers
class UserRepositoryIntegrationTest {

  @Container
  static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
      .withDatabaseName("testdb");

  @DynamicPropertySource
  static void configureProperties(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
  }

  @Autowired private UserRepository userRepository;

  @Test
  void findByEmail_existingUser_returnsUser() {
    userRepository.save(new User("Alice", "alice@example.com"));
    var found = userRepository.findByEmail("alice@example.com");
    assertThat(found).isPresent();
  }
}
```

## 階段 4：安全掃描

```bash
# 依賴 CVE
mvn org.owasp:dependency-check-maven:check
# 或
./gradlew dependencyCheckAnalyze

# 原始碼中的密鑰
grep -rn "password\s*=\s*\"" src/ --include="*.java" --include="*.yml"
grep -rn "sk-\|api_key\|secret" src/ --include="*.java" --include="*.yml"
```

### 常見安全發現

```bash
# 檢查 System.out.println（改用 logger）
grep -rn "System\.out\.print" src/main/ --include="*.java"

# 檢查回應中的原始例外訊息
grep -rn "e\.getMessage()" src/main/ --include="*.java"

# 檢查萬用字元 CORS
grep -rn "allowedOrigins.*\*" src/main/ --include="*.java"
```

## 階段 5：Lint/格式化（選擇性閘門）

```bash
mvn spotless:apply   # 若使用 Spotless plugin
./gradlew spotlessApply
```

## 階段 6：Diff 審查

```bash
git diff --stat
git diff
```

清單：
- 沒有留下除錯日誌
- 有意義的錯誤和 HTTP 狀態
- 有 transaction 和驗證
- 已記錄設定變更

## 輸出模板

```
VERIFICATION REPORT
===================
Build:     [PASS/FAIL]
Static:    [PASS/FAIL] (spotbugs/pmd/checkstyle)
Tests:     [PASS/FAIL] (X/Y passed, Z% coverage)
Security:  [PASS/FAIL] (CVE findings: N)
Diff:      [X files changed]

Overall:   [READY / NOT READY]

Issues to Fix:
1. ...
```

## 連續模式

- 在重大變更或長時間工作階段中每 30–60 分鐘重新執行各階段
- 保持短循環：`mvn -T 4 test` + spotbugs 以快速獲得回饋

**記住**：快速回饋勝過晚期驚喜。保持閘門嚴格——在生產系統中將警告視為缺陷。
