---
name: nestjs-patterns
description: NestJS 架構模式，涵蓋模組、控制器、provider、DTO 驗證、guard、interceptor、config 和生產級 TypeScript 後端。
origin: ECC
---

# NestJS 開發模式

適用於模組化 TypeScript 後端的生產級 NestJS 模式。

## 使用時機

- 建立 NestJS API 或服務
- 組織模組、控制器和 provider
- 新增 DTO 驗證、guard、interceptor 或 exception filter
- 設定環境感知的設定和資料庫整合
- 測試 NestJS 單元或 HTTP endpoint

## 專案結構

```text
src/
├── app.module.ts
├── main.ts
├── common/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   └── pipes/
├── config/
│   ├── configuration.ts
│   └── validation.ts
├── modules/
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.module.ts
│   │   ├── auth.service.ts
│   │   ├── dto/
│   │   ├── guards/
│   │   └── strategies/
│   └── users/
│       ├── dto/
│       ├── entities/
│       ├── users.controller.ts
│       ├── users.module.ts
│       └── users.service.ts
└── prisma/ or database/
```

- 將領域程式碼保存在功能模組內。
- 將跨切面的 filter、decorator、guard 和 interceptor 放在 `common/` 中。
- 將 DTO 保存在擁有它們的模組附近。

## Bootstrap 和全域驗證

```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule, { bufferLogs: true });

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
      transformOptions: { enableImplicitConversion: true },
    }),
  );

  app.useGlobalInterceptors(new ClassSerializerInterceptor(app.get(Reflector)));
  app.useGlobalFilters(new HttpExceptionFilter());

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

- 在公開 API 上始終啟用 `whitelist` 和 `forbidNonWhitelisted`。
- 偏好使用一個全域 validation pipe，而非在每個路由重複驗證設定。

## 模組、控制器和 Provider

```ts
@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get(':id')
  getById(@Param('id', ParseUUIDPipe) id: string) {
    return this.usersService.getById(id);
  }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }
}

@Injectable()
export class UsersService {
  constructor(private readonly usersRepo: UsersRepository) {}

  async create(dto: CreateUserDto) {
    return this.usersRepo.create(dto);
  }
}
```

- 控制器應保持精簡：解析 HTTP 輸入、呼叫 provider、回傳回應 DTO。
- 將業務邏輯放在可注入的 service 中，而非控制器中。
- 只匯出其他模組真正需要的 provider。

## DTO 和驗證

```ts
export class CreateUserDto {
  @IsEmail()
  email!: string;

  @IsString()
  @Length(2, 80)
  name!: string;

  @IsOptional()
  @IsEnum(UserRole)
  role?: UserRole;
}
```

- 使用 `class-validator` 驗證每個請求 DTO。
- 使用專用的回應 DTO 或 serializer，而非直接回傳 ORM entity。
- 避免洩漏內部欄位，例如密碼雜湊、token 或稽核欄位。

## Auth、Guard 和請求 Context

```ts
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('admin')
@Get('admin/report')
getAdminReport(@Req() req: AuthenticatedRequest) {
  return this.reportService.getForUser(req.user.id);
}
```

- 除非 auth strategy 和 guard 真正共用，否則保持在模組本地。
- 在 guard 中編碼粗粒度的存取規則，然後在 service 中進行資源特定的授權。
- 對已驗證的請求物件偏好明確的請求型別。

## Exception Filter 和錯誤格式

```ts
@Catch()
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const response = host.switchToHttp().getResponse<Response>();
    const request = host.switchToHttp().getRequest<Request>();

    if (exception instanceof HttpException) {
      return response.status(exception.getStatus()).json({
        path: request.url,
        error: exception.getResponse(),
      });
    }

    return response.status(500).json({
      path: request.url,
      error: 'Internal server error',
    });
  }
}
```

- 在整個 API 中保持一致的錯誤信封格式。
- 對預期的用戶端錯誤拋出框架例外；集中記錄和包裝意外失敗。

## Config 和環境驗證

```ts
ConfigModule.forRoot({
  isGlobal: true,
  load: [configuration],
  validate: validateEnv,
});
```

- 在啟動時驗證環境，而非在第一次請求時惰性驗證。
- 將 config 存取保持在型別化的 helper 或 config service 後面。
- 在 config factory 中拆分開發/暫存/生產的關注點，而非在功能程式碼中到處分支。

## 持久化和交易

- 將 repository / ORM 程式碼保持在使用領域語言的 provider 後面。
- 對於 Prisma 或 TypeORM，在擁有工作單元的 service 中隔離交易工作流程。
- 不要讓控制器直接協調多步驟的寫入操作。

## 測試

```ts
describe('UsersController', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({
      imports: [UsersModule],
    }).compile();

    app = moduleRef.createNestApplication();
    app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
    await app.init();
  });
});
```

- 使用模擬的依賴隔離測試 provider。
- 為 guard、validation pipe 和 exception filter 新增請求層級的測試。
- 在測試中重用與生產環境相同的全域 pipe/filter。

## 生產預設值

- 啟用結構化 logging 和請求關聯 ID。
- 遇到無效的環境/config 時終止，而非部分啟動。
- 對 DB/cache client 偏好使用帶有明確健康檢查的非同步 provider 初始化。
- 將背景工作和事件消費者保持在各自的模組中，而非 HTTP 控制器內。
- 對公開 endpoint 明確設定速率限制、auth 和稽核 logging。
