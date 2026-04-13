---
name: hexagonal-architecture
description: Ports & Adapters 架構（TypeScript、Java、Kotlin、Go）。當用戶需要實作清潔架構、將業務邏輯與基礎設施解耦，或設計高度可測試的應用程式時使用。
origin: ECC
---

# Hexagonal Architecture

## 何時使用

- 設計需要高測試性和可維護性的應用程式
- 將業務邏輯與技術實作細節分離
- 需要輕鬆切換資料庫、框架或外部服務
- 建立長期維護的企業應用程式
- 實作乾淨的領域模型

## 核心概念

六角形架構（也稱為 Ports & Adapters）將應用程式分為三層：

```
外部世界
    ↕ Adapters（適配器）
  Ports（埠）
    ↕
  Domain（領域）— 核心業務邏輯
    ↕
  Ports（埠）
    ↕ Adapters（適配器）
外部系統（資料庫、API、etc.）
```

- **Domain**：純業務邏輯，無任何外部依賴
- **Ports**：定義應用程式需要什麼（介面）
- **Adapters**：實作與外部世界的具體整合

## TypeScript 實作

### 領域層

```typescript
// domain/entities/order.ts
export class Order {
  private constructor(
    public readonly id: string,
    public readonly customerId: string,
    private _items: OrderItem[],
    private _status: OrderStatus,
    public readonly createdAt: Date
  ) {}
  
  static create(customerId: string, items: OrderItem[]): Order {
    if (items.length === 0) {
      throw new DomainError("Order must have at least one item");
    }
    return new Order(
      generateId(),
      customerId,
      items,
      OrderStatus.PENDING,
      new Date()
    );
  }
  
  confirm(): void {
    if (this._status !== OrderStatus.PENDING) {
      throw new DomainError(`Cannot confirm order in ${this._status} status`);
    }
    this._status = OrderStatus.CONFIRMED;
  }
  
  get total(): Money {
    return this._items.reduce(
      (sum, item) => sum.add(item.subtotal),
      Money.zero("USD")
    );
  }
  
  get status(): OrderStatus { return this._status; }
  get items(): readonly OrderItem[] { return [...this._items]; }
}
```

### Ports（介面定義）

```typescript
// ports/output/order-repository.port.ts
export interface OrderRepositoryPort {
  findById(id: string): Promise<Order | null>;
  findByCustomerId(customerId: string): Promise<Order[]>;
  save(order: Order): Promise<void>;
}

// ports/output/payment-gateway.port.ts
export interface PaymentGatewayPort {
  processPayment(
    amount: Money,
    paymentMethod: PaymentMethod
  ): Promise<PaymentResult>;
  refund(transactionId: string, amount: Money): Promise<RefundResult>;
}

// ports/output/notification.port.ts
export interface NotificationPort {
  notifyOrderConfirmed(order: Order, customer: Customer): Promise<void>;
  notifyOrderShipped(order: Order, trackingInfo: TrackingInfo): Promise<void>;
}

// ports/input/order-service.port.ts（入站埠）
export interface OrderServicePort {
  placeOrder(command: PlaceOrderCommand): Promise<Order>;
  confirmOrder(orderId: string): Promise<void>;
  getOrder(orderId: string): Promise<Order>;
}
```

### 應用服務（Use Cases）

```typescript
// application/services/order.service.ts
export class OrderService implements OrderServicePort {
  constructor(
    private readonly orderRepository: OrderRepositoryPort,
    private readonly paymentGateway: PaymentGatewayPort,
    private readonly notificationService: NotificationPort,
    private readonly customerRepository: CustomerRepositoryPort
  ) {}
  
  async placeOrder(command: PlaceOrderCommand): Promise<Order> {
    // 驗證客戶
    const customer = await this.customerRepository.findById(command.customerId);
    if (!customer) throw new CustomerNotFoundError(command.customerId);
    
    // 建立領域物件
    const order = Order.create(
      command.customerId,
      command.items.map(i => OrderItem.create(i.productId, i.quantity, i.price))
    );
    
    // 處理付款
    const paymentResult = await this.paymentGateway.processPayment(
      order.total,
      command.paymentMethod
    );
    
    if (!paymentResult.success) {
      throw new PaymentFailedError(paymentResult.errorMessage);
    }
    
    // 確認訂單
    order.confirm();
    
    // 持久化
    await this.orderRepository.save(order);
    
    // 通知（副作用）
    await this.notificationService.notifyOrderConfirmed(order, customer);
    
    return order;
  }
}
```

### Adapters（具體實作）

```typescript
// adapters/output/postgres-order.repository.ts
import { Pool } from 'pg';

export class PostgresOrderRepository implements OrderRepositoryPort {
  constructor(private readonly pool: Pool) {}
  
  async findById(id: string): Promise<Order | null> {
    const result = await this.pool.query(
      'SELECT * FROM orders WHERE id = $1',
      [id]
    );
    if (!result.rows[0]) return null;
    return this.mapRowToOrder(result.rows[0]);
  }
  
  async save(order: Order): Promise<void> {
    await this.pool.query(
      `INSERT INTO orders (id, customer_id, status, total, created_at)
       VALUES ($1, $2, $3, $4, $5)
       ON CONFLICT (id) DO UPDATE SET status = $3, total = $4`,
      [order.id, order.customerId, order.status, order.total.amount, order.createdAt]
    );
  }
  
  private mapRowToOrder(row: any): Order {
    // 將資料庫行轉換為領域物件
    return Order.reconstitute(row.id, row.customer_id, [], row.status, row.created_at);
  }
}

// adapters/output/stripe-payment.gateway.ts
import Stripe from 'stripe';

export class StripePaymentGateway implements PaymentGatewayPort {
  private stripe: Stripe;
  
  constructor(apiKey: string) {
    this.stripe = new Stripe(apiKey);
  }
  
  async processPayment(amount: Money, paymentMethod: PaymentMethod): Promise<PaymentResult> {
    try {
      const charge = await this.stripe.charges.create({
        amount: amount.inCents(),
        currency: amount.currency.toLowerCase(),
        source: paymentMethod.token,
      });
      
      return PaymentResult.success(charge.id);
    } catch (error) {
      return PaymentResult.failure(error.message);
    }
  }
}

// adapters/input/http/order.controller.ts
export class OrderController {
  constructor(private readonly orderService: OrderServicePort) {}
  
  async placeOrder(req: Request, res: Response): Promise<void> {
    try {
      const command = PlaceOrderCommand.fromRequest(req.body);
      const order = await this.orderService.placeOrder(command);
      res.status(201).json(OrderPresenter.toResponse(order));
    } catch (error) {
      if (error instanceof DomainError) {
        res.status(400).json({ error: error.message });
      } else if (error instanceof CustomerNotFoundError) {
        res.status(404).json({ error: error.message });
      } else {
        res.status(500).json({ error: 'Internal server error' });
      }
    }
  }
}
```

### 依賴注入組裝

```typescript
// infrastructure/composition-root.ts
export function createApplication(config: Config) {
  // 基礎設施
  const db = new Pool({ connectionString: config.databaseUrl });
  
  // Adapters（輸出）
  const orderRepository = new PostgresOrderRepository(db);
  const paymentGateway = new StripePaymentGateway(config.stripeKey);
  const notificationService = new SendgridNotificationAdapter(config.sendgridKey);
  
  // 應用服務
  const orderService = new OrderService(
    orderRepository,
    paymentGateway,
    notificationService,
    new PostgresCustomerRepository(db)
  );
  
  // Adapters（輸入）
  const orderController = new OrderController(orderService);
  
  return { orderController };
}
```

## 測試優勢

六角形架構使測試變得容易：

```typescript
// 使用記憶體 Adapter 進行測試
describe('OrderService', () => {
  let orderService: OrderService;
  let mockOrderRepo: jest.Mocked<OrderRepositoryPort>;
  let mockPaymentGateway: jest.Mocked<PaymentGatewayPort>;
  
  beforeEach(() => {
    mockOrderRepo = {
      findById: jest.fn(),
      findByCustomerId: jest.fn(),
      save: jest.fn(),
    };
    
    mockPaymentGateway = {
      processPayment: jest.fn().mockResolvedValue(PaymentResult.success('txn-123')),
      refund: jest.fn(),
    };
    
    orderService = new OrderService(
      mockOrderRepo,
      mockPaymentGateway,
      new InMemoryNotificationAdapter(),  // 測試用的 in-memory 實作
      new InMemoryCustomerRepository([testCustomer])
    );
  });
  
  it('should place order successfully', async () => {
    const command = new PlaceOrderCommand(/* ... */);
    const order = await orderService.placeOrder(command);
    
    expect(order.status).toBe(OrderStatus.CONFIRMED);
    expect(mockPaymentGateway.processPayment).toHaveBeenCalledOnce();
    expect(mockOrderRepo.save).toHaveBeenCalledWith(order);
  });
});
```

## 目錄結構

```
src/
├── domain/
│   ├── entities/
│   │   ├── order.ts
│   │   └── customer.ts
│   ├── value-objects/
│   │   ├── money.ts
│   │   └── order-status.ts
│   └── errors/
│       └── domain-errors.ts
├── application/
│   ├── ports/
│   │   ├── input/
│   │   │   └── order-service.port.ts
│   │   └── output/
│   │       ├── order-repository.port.ts
│   │       └── payment-gateway.port.ts
│   └── services/
│       └── order.service.ts
├── adapters/
│   ├── input/
│   │   └── http/
│   │       └── order.controller.ts
│   └── output/
│       ├── postgres-order.repository.ts
│       └── stripe-payment.gateway.ts
└── infrastructure/
    └── composition-root.ts
```
