---
name: dotnet-patterns
description: C#/.NET 模式：不可變性、async/await、Options pattern、Result pattern、EF Core。當用戶需要實作 .NET 應用程式的架構模式、非同步程式設計，或資料存取層時使用。
origin: ECC
---

# .NET Patterns

## 何時使用

- 設計 .NET 應用程式架構
- 實作非同步 API 端點
- 設定強類型組態（Options pattern）
- 處理操作結果（Result pattern）
- 使用 EF Core 實作資料存取

## 不可變性

### Records（C# 9+）

```csharp
// 不可變的資料模型
public record UserProfile(
    Guid Id,
    string Name,
    string Email,
    DateTimeOffset CreatedAt
);

// 使用 with 運算子建立修改後的副本
var updated = original with { Name = "New Name" };

// 位置 record 自動生成 Equals、GetHashCode、ToString
var user1 = new UserProfile(Guid.NewGuid(), "Alice", "alice@example.com", DateTimeOffset.UtcNow);
var user2 = user1 with { Email = "new@example.com" };
```

### 不可變集合

```csharp
using System.Collections.Immutable;

public class OrderService
{
    private readonly ImmutableList<Order> _orders;
    
    // 添加返回新集合，不修改原始集合
    public OrderService AddOrder(Order order) =>
        new OrderService(_orders.Add(order));
    
    // 移除返回新集合
    public OrderService RemoveOrder(Guid orderId) =>
        new OrderService(_orders.RemoveAll(o => o.Id == orderId));
}
```

## Async/Await 最佳實踐

### 非同步控制器

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    
    public ProductsController(IProductService productService)
    {
        _productService = productService;
    }
    
    [HttpGet]
    public async Task<ActionResult<IEnumerable<ProductDto>>> GetProducts(
        CancellationToken cancellationToken)
    {
        var products = await _productService.GetAllAsync(cancellationToken);
        return Ok(products);
    }
    
    [HttpPost]
    public async Task<ActionResult<ProductDto>> CreateProduct(
        CreateProductRequest request,
        CancellationToken cancellationToken)
    {
        var result = await _productService.CreateAsync(request, cancellationToken);
        
        return result.Match<ActionResult<ProductDto>>(
            product => CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product),
            error => BadRequest(error)
        );
    }
}
```

### 避免常見的 Async 陷阱

```csharp
// 危險：阻塞非同步操作（可能導致死鎖）
var result = _service.GetAsync().Result;  // 不要這樣做
var result2 = _service.GetAsync().GetAwaiter().GetResult();  // 也不要

// 安全：正確使用 await
var result = await _service.GetAsync(cancellationToken);

// 使用 ConfigureAwait(false) 在函式庫程式碼中
public async Task<Product> GetAsync(Guid id, CancellationToken ct = default)
{
    var entity = await _repository.FindAsync(id, ct).ConfigureAwait(false);
    return entity?.ToDto();
}

// 平行執行多個非同步操作
var (users, products) = await (
    _userService.GetAllAsync(ct),
    _productService.GetAllAsync(ct)
).WhenAll();
```

## Options Pattern

```csharp
// 設定類別
public class SmtpSettings
{
    public const string SectionName = "Smtp";
    
    public string Host { get; init; } = string.Empty;
    public int Port { get; init; } = 587;
    public string Username { get; init; } = string.Empty;
    public string Password { get; init; } = string.Empty;
    public bool UseSsl { get; init; } = true;
}

// 在 appsettings.json 中
{
  "Smtp": {
    "Host": "smtp.example.com",
    "Port": 587,
    "Username": "user@example.com",
    "Password": "${SMTP_PASSWORD}",
    "UseSsl": true
  }
}

// 在 Program.cs 中註冊
builder.Services.AddOptions<SmtpSettings>()
    .BindConfiguration(SmtpSettings.SectionName)
    .ValidateDataAnnotations()
    .ValidateOnStart();

// 在服務中使用
public class EmailService
{
    private readonly SmtpSettings _settings;
    
    public EmailService(IOptions<SmtpSettings> options)
    {
        _settings = options.Value;
    }
    
    // IOptionsSnapshot<T> - 每個請求重新讀取（支援熱重載）
    // IOptionsMonitor<T> - 支援變更通知
}
```

## Result Pattern

```csharp
// 通用 Result 類型
public class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }
    
    private Result(T value) => (IsSuccess, Value) = (true, value);
    private Result(string error) => (IsSuccess, Error) = (false, error);
    
    public static Result<T> Success(T value) => new(value);
    public static Result<T> Failure(string error) => new(error);
    
    public TResult Match<TResult>(
        Func<T, TResult> onSuccess,
        Func<string, TResult> onFailure) =>
        IsSuccess ? onSuccess(Value!) : onFailure(Error!);
}

// 使用範例
public class OrderService
{
    public async Task<Result<Order>> PlaceOrderAsync(PlaceOrderCommand command, CancellationToken ct)
    {
        var product = await _repository.FindAsync(command.ProductId, ct);
        if (product is null)
            return Result<Order>.Failure("Product not found");
        
        if (product.Stock < command.Quantity)
            return Result<Order>.Failure("Insufficient stock");
        
        var order = new Order(command.ProductId, command.Quantity, product.Price);
        await _repository.AddAsync(order, ct);
        
        return Result<Order>.Success(order);
    }
}

// 在控制器中使用
var result = await _orderService.PlaceOrderAsync(command, ct);
return result.Match<IActionResult>(
    order => CreatedAtAction(nameof(GetOrder), new { id = order.Id }, order),
    error => BadRequest(new { error })
);
```

## EF Core 模式

### DbContext 設定

```csharp
public class AppDbContext : DbContext
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();
    
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // 套用目前組件中所有 IEntityTypeConfiguration<T>
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}

// 實體設定（分離配置）
public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.HasKey(p => p.Id);
        
        builder.Property(p => p.Name)
            .HasMaxLength(200)
            .IsRequired();
        
        builder.Property(p => p.Price)
            .HasPrecision(18, 2);
        
        builder.HasIndex(p => p.Sku).IsUnique();
        
        builder.HasMany(p => p.Orders)
            .WithOne(o => o.Product)
            .HasForeignKey(o => o.ProductId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

### Repository 模式

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> FindAsync(Guid id, CancellationToken ct = default);
    Task<IReadOnlyList<T>> GetAllAsync(CancellationToken ct = default);
    Task AddAsync(T entity, CancellationToken ct = default);
    void Update(T entity);
    void Delete(T entity);
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}

public class ProductRepository : IRepository<Product>
{
    private readonly AppDbContext _context;
    
    public ProductRepository(AppDbContext context) => _context = context;
    
    public async Task<Product?> FindAsync(Guid id, CancellationToken ct = default) =>
        await _context.Products
            .Include(p => p.Category)
            .FirstOrDefaultAsync(p => p.Id == id, ct);
    
    public async Task<IReadOnlyList<Product>> GetActiveProductsAsync(CancellationToken ct = default) =>
        await _context.Products
            .Where(p => p.IsActive)
            .OrderBy(p => p.Name)
            .AsNoTracking()  // 唯讀查詢使用 AsNoTracking 提升效能
            .ToListAsync(ct);
}
```

### 遷移

```bash
# 新增遷移
dotnet ef migrations add AddProductCategoryIndex --project src/Infrastructure

# 更新資料庫
dotnet ef database update

# 生成 SQL 腳本（生產部署用）
dotnet ef migrations script --idempotent -o migrations.sql
```

## 依賴注入

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// 設定服務
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));

// 使用 Scrutor 自動掃描並注冊服務
builder.Services.Scan(scan => scan
    .FromAssemblyOf<IProductService>()
    .AddClasses(classes => classes.AssignableTo(typeof(IRepository<>)))
    .AsImplementedInterfaces()
    .WithScopedLifetime());

// 手動注冊
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddScoped<IOrderService, OrderService>();

var app = builder.Build();
```
