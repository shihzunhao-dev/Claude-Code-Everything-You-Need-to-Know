---
name: springboot-security
description: Java Spring Boot 服務的認證/授權、驗證、CSRF、密鑰、標頭、速率限制和依賴安全的 Spring Security 最佳實踐。
origin: ECC
---

# Spring Boot 安全審查

新增 auth、處理輸入、建立端點或處理密鑰時使用。

## 啟動時機

- 新增認證（JWT、OAuth2、session 式）
- 實作授權（@PreAuthorize、角色式存取）
- 驗證使用者輸入（Bean Validation、自訂驗證器）
- 設定 CORS、CSRF 或安全標頭
- 管理密鑰（Vault、環境變數）
- 新增速率限制或暴力攻擊保護
- 掃描依賴中的 CVE

## 認證

- 偏好含撤銷清單的無狀態 JWT 或不透明 token
- Session 使用 `httpOnly`、`Secure`、`SameSite=Strict` cookie
- 使用 `OncePerRequestFilter` 或 resource server 驗證 token

```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {
  private final JwtService jwtService;

  @Override
  protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
      FilterChain chain) throws ServletException, IOException {
    String header = request.getHeader(HttpHeaders.AUTHORIZATION);
    if (header != null && header.startsWith("Bearer ")) {
      String token = header.substring(7);
      Authentication auth = jwtService.authenticate(token);
      SecurityContextHolder.getContext().setAuthentication(auth);
    }
    chain.doFilter(request, response);
  }
}
```

## 授權

- 啟用方法安全性：`@EnableMethodSecurity`
- 使用 `@PreAuthorize("hasRole('ADMIN')")` 或 `@PreAuthorize("@authz.canEdit(#id)")`
- 預設拒絕；只暴露所需的 scope

## 輸入驗證

```java
// 不好：無驗證
@PostMapping("/users")
public User createUser(@RequestBody UserDto dto) { ... }

// 好：已驗證的 DTO
public record CreateUserDto(
    @NotBlank @Size(max = 100) String name,
    @NotBlank @Email String email,
    @NotNull @Min(0) @Max(150) Integer age
) {}

@PostMapping("/users")
public ResponseEntity<UserDto> createUser(@Valid @RequestBody CreateUserDto dto) { ... }
```

## SQL Injection 防護

```java
// 不好：native query 中字串串接
@Query(value = "SELECT * FROM users WHERE name = '" + name + "'", nativeQuery = true)

// 好：參數化 native query
@Query(value = "SELECT * FROM users WHERE name = :name", nativeQuery = true)
List<User> findByName(@Param("name") String name);
```

## 密碼編碼

- 務必使用 BCrypt 或 Argon2 雜湊密碼——永不儲存明文
- 使用 `PasswordEncoder` bean，不要手動雜湊

```java
@Bean
public PasswordEncoder passwordEncoder() {
  return new BCryptPasswordEncoder(12); // cost factor 12
}
```

## CSRF 防護

- 瀏覽器 session 應用程式保持 CSRF 啟用；在表單/標頭中包含 token
- 使用 Bearer token 的純 API 停用 CSRF 並依賴無狀態 auth

```java
http
  .csrf(csrf -> csrf.disable())
  .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
```

## 密鑰管理

```yaml
# 不好：在 application.yml 中硬式編碼
spring:
  datasource:
    password: mySecretPassword123

# 好：環境變數佔位符
spring:
  datasource:
    password: ${DB_PASSWORD}
```

## 安全標頭

```java
http
  .headers(headers -> headers
    .contentSecurityPolicy(csp -> csp
      .policyDirectives("default-src 'self'"))
    .frameOptions(HeadersConfigurer.FrameOptionsConfig::sameOrigin));
```

## CORS 設定

- 在安全 filter 層設定 CORS，而非每個 controller
- 限制允許的來源——生產環境永不使用 `*`

```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
  CorsConfiguration config = new CorsConfiguration();
  config.setAllowedOrigins(List.of("https://app.example.com"));
  config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
  config.setAllowCredentials(true);
  // ...
  return source;
}
```

## 依賴安全性

- 在 CI 中執行 OWASP Dependency Check / Snyk
- 保持 Spring Boot 和 Spring Security 在支援的版本
- 對已知 CVE 使建置失敗

## 日誌記錄和 PII

- 永不記錄密鑰、token、密碼或完整的 PAN 資料
- 修訂敏感欄位；使用結構化 JSON 日誌記錄

## 發布前清單

- [ ] Auth token 正確驗證並過期
- [ ] 每個敏感路徑都有授權守衛
- [ ] 所有輸入都已驗證和淨化
- [ ] 沒有字串串接 SQL
- [ ] CSRF 狀態對應用程式類型正確
- [ ] 密鑰已外部化；無已 commit 的密鑰
- [ ] 已設定安全標頭
- [ ] API 有速率限制
- [ ] 依賴已掃描且是最新的
- [ ] 日誌不含敏感資料

**記住**：預設拒絕、驗證輸入、最小權限，以及設定優先安全。
