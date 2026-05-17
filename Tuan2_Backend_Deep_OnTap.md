# TUẦN 2 — Backend Deep (Ôn tập chi tiết)

> Tài liệu ôn tập đi kèm `Ke_hoach_on_tap_Fullstack_Viettel_AI.md`. Trọng tâm theo JD Viettel AI. Mỗi mục có: **khái niệm cốt lõi**, **câu hỏi phỏng vấn + câu trả lời mẫu**, **code minh hoạ**, **bẫy phỏng vấn**.

---

## NGÀY 8 — Node.js Core

### 1. Event loop phases

Node.js dùng **libuv** để chạy event loop. Mỗi tick gồm 6 phase theo thứ tự:

```
   ┌───────────────────────────┐
┌─>│        timers             │  setTimeout, setInterval callback
│  ├───────────────────────────┤
│  │   pending callbacks       │  I/O callbacks bị hoãn (TCP errors...)
│  ├───────────────────────────┤
│  │   idle, prepare           │  internal
│  ├───────────────────────────┤
│  │        poll               │  I/O thực tế (fs, net) + block đợi nếu rỗng
│  ├───────────────────────────┤
│  │        check              │  setImmediate callback
│  ├───────────────────────────┤
│  │   close callbacks         │  socket.on('close', ...)
└──┴───────────────────────────┘
```

Giữa mỗi phase + sau mỗi callback: **drain microtask queue** (`process.nextTick` queue trước, sau đó Promise microtasks).

### 2. libuv & thread pool

- **libuv** = C library cung cấp event loop + async I/O cross-platform.
- **Thread pool** (default 4 threads, env `UV_THREADPOOL_SIZE` tối đa 1024): dùng cho:
  - `fs.*` (file system)
  - `crypto.pbkdf2`, `crypto.scrypt`, `crypto.randomBytes` (lớn)
  - DNS lookup (`dns.lookup`)
  - Một số user C++ addon
- Network I/O (`net`, `http`) **KHÔNG** dùng thread pool — dùng epoll/kqueue/IOCP non-blocking trực tiếp.

### 3. `process.nextTick` vs `setImmediate`

| | `process.nextTick` | `setImmediate` |
|---|---|---|
| Ưu tiên | Cao nhất, trước cả Promise microtask | Phase `check` |
| Khi chạy | Sau operation hiện tại, trước phase kế | Sau phase `poll` |
| Risk | Lạm dụng → starve I/O | An toàn hơn |

```js
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
// Output: nextTick, promise, immediate
```

### 4. Streams

4 loại:
- **Readable**: `fs.createReadStream`, `http.IncomingMessage`.
- **Writable**: `fs.createWriteStream`, `http.ServerResponse`.
- **Duplex**: read + write độc lập (`net.Socket`).
- **Transform**: Duplex + biến đổi (gzip, crypto cipher).

**Backpressure**: producer nhanh hơn consumer → buffer phình. `.pipe()` xử lý tự động: khi `write()` trả `false`, đọc tạm dừng đến khi `'drain'`.

```js
const fs = require('node:fs');
const zlib = require('node:zlib');
const { pipeline } = require('node:stream/promises');

await pipeline(
  fs.createReadStream('big.txt'),
  zlib.createGzip(),
  fs.createWriteStream('big.txt.gz')
);
```

**`pipeline` vs `pipe`**: `pipeline` (stream/promises) tự cleanup khi error, `pipe` rò rỉ resource khi 1 stream lỗi.

### 5. Buffer

- `Buffer` = mảng byte raw (Uint8Array), không thuộc V8 heap → không bị GC trực tiếp.
- `Buffer.from('hello', 'utf-8')`, `Buffer.alloc(n)` (zero-filled), `Buffer.allocUnsafe(n)` (nhanh hơn nhưng chứa rác).
- Trộn String + Buffer cẩn thận encoding.

### 6. EventEmitter

```js
const { EventEmitter } = require('node:events');
class Bus extends EventEmitter {}
const bus = new Bus();
bus.on('data', d => console.log(d));
bus.emit('data', { id: 1 });
```

- Default `maxListeners = 10`, warning nếu vượt → leak suspect.
- Sync emit: handler chạy trong cùng tick.

### 7. Cluster vs Worker Threads

| | Cluster | Worker Threads |
|---|---|---|
| Memory | Process riêng (fork) | Thread chung process |
| IPC | `process.send()` (serialize JSON) | `MessagePort`, `SharedArrayBuffer` |
| Use case | Scale HTTP server theo CPU core | CPU-bound task (image processing, crypto, parsing) |
| Cost | Tốn RAM (mỗi process 1 V8) | Nhẹ hơn, share memory được |

**Quy tắc:** I/O-bound → 1 process là đủ; muốn scale → cluster/PM2/k8s. CPU-bound → worker thread.

```js
// worker.js
const { parentPort, workerData } = require('node:worker_threads');
parentPort.postMessage(heavyCompute(workerData));

// main.js
const { Worker } = require('node:worker_threads');
const w = new Worker('./worker.js', { workerData: 100000 });
w.on('message', r => console.log(r));
```

### 8. Memory leak — patterns + debug

Common patterns:
1. Closure giữ tham chiếu lớn (global cache không có TTL).
2. Listener không remove (`emitter.on` trong hot path).
3. Timer (`setInterval`) không clear.
4. Global Map/Set tích luỹ.
5. Module-level state không bounded.

Debug:
- `node --inspect index.js` → Chrome DevTools → Memory → Heap snapshot.
- So sánh 3 snapshot (3-snapshot technique): tìm object tăng đều.
- `--max-old-space-size=4096` chỉ là band-aid.
- `clinic.js`, `0x` (flame graph), `heapdump` package.

#### Câu hỏi phỏng vấn

**Q: Node single-thread sao xử lý concurrent?**
A: JS chạy single-thread, nhưng I/O delegate cho libuv (epoll/kqueue) hoặc thread pool. Event loop dispatch callback khi xong. Concurrency đạt qua async, không qua thread.

**Q: Vì sao không nên `JSON.parse` file 1GB?**
A: Block event loop (đồng bộ, CPU-bound). Dùng stream parser (`stream-json`) hoặc worker thread.

---

## NGÀY 9 — Express

### 1. Middleware pattern

Middleware = `(req, res, next) => void`. Pipeline xử lý request. Gọi `next()` để chuyển tiếp, `next(err)` để nhảy đến error handler.

```js
app.use((req, res, next) => {
  req.startTime = Date.now();
  next();
});
```

### 2. Error-handling middleware (4 tham số)

```js
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status ?? 500).json({ message: err.message });
});
```

**4 tham số** là dấu hiệu Express nhận diện error handler.

### 3. Async error wrapper

Express 4 không tự catch async error. Dùng wrapper:

```js
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

app.get('/users', asyncHandler(async (req, res) => {
  const users = await User.find();
  res.json(users);
}));
```

Express 5 hỗ trợ async tự bắt — vẫn nên giữ wrapper để rõ ý đồ.

### 4. Routing — route params vs query

```js
app.get('/users/:id', (req, res) => {
  req.params.id;     // path param
  req.query.sort;    // ?sort=asc
});
```

### 5. Security middleware

```js
import helmet from 'helmet';
import cors from 'cors';
import rateLimit from 'express-rate-limit';
import { body, validationResult } from 'express-validator';

app.use(helmet()); // set security headers (CSP, X-Frame-Options, HSTS...)
app.use(cors({ origin: ['https://app.com'], credentials: true }));
app.use(rateLimit({ windowMs: 60_000, max: 100 }));

app.post('/users',
  body('email').isEmail(),
  body('password').isLength({ min: 8 }),
  (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
    next();
  },
  createUserHandler
);
```

### 6. Coding task — REST CRUD User + Post

```js
// src/app.js
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import { router as userRouter } from './routes/users.js';
import { router as postRouter } from './routes/posts.js';
import { errorHandler } from './middleware/error.js';

const app = express();
app.use(helmet());
app.use(cors());
app.use(express.json());
app.use('/api/users', userRouter);
app.use('/api/posts', postRouter);
app.use(errorHandler);
export default app;
```

```js
// src/routes/users.js
import { Router } from 'express';
import { body, param } from 'express-validator';
import { asyncHandler } from '../utils/asyncHandler.js';
import { validate } from '../middleware/validate.js';
import * as svc from '../services/user.js';

export const router = Router();

router.get('/', asyncHandler(async (req, res) => {
  res.json(await svc.list(req.query));
}));

router.post('/',
  body('email').isEmail(),
  body('name').isString().notEmpty(),
  validate,
  asyncHandler(async (req, res) => {
    const user = await svc.create(req.body);
    res.status(201).json(user);
  })
);

router.get('/:id',
  param('id').isUUID(),
  validate,
  asyncHandler(async (req, res) => {
    const user = await svc.get(req.params.id);
    if (!user) return res.status(404).json({ message: 'Not found' });
    res.json(user);
  })
);

router.patch('/:id',
  param('id').isUUID(),
  validate,
  asyncHandler(async (req, res) => res.json(await svc.update(req.params.id, req.body)))
);

router.delete('/:id',
  param('id').isUUID(),
  validate,
  asyncHandler(async (req, res) => {
    await svc.remove(req.params.id);
    res.status(204).end();
  })
);
```

```js
// src/middleware/error.js
export function errorHandler(err, req, res, next) {
  const status = err.status ?? 500;
  res.status(status).json({
    message: err.message,
    ...(process.env.NODE_ENV !== 'production' && { stack: err.stack }),
  });
}
```

---

## NGÀY 10-11 — NestJS (TRỌNG TÂM)

### 1. Module system

NestJS app = cây modules. Mỗi module: `@Module({ imports, controllers, providers, exports })`.

```ts
@Module({
  imports: [TypeOrmModule.forFeature([User])],
  controllers: [UserController],
  providers: [UserService],
  exports: [UserService], // cho module khác dùng
})
export class UserModule {}
```

Phân loại:
- **Feature module**: domain (UserModule, PostModule).
- **Shared module**: util tái sử dụng.
- **Global module** (`@Global()`): tự động available everywhere.
- **Dynamic module**: `forRoot()`, `forFeature()` pattern.

### 2. Dependency Injection — scopes

Provider có 3 scope:

| Scope | Lifetime | Use case |
|-------|---------|----------|
| `DEFAULT` (Singleton) | 1 instance toàn app | Stateless service (default, dùng 99%) |
| `REQUEST` | 1 instance / HTTP request | Cần inject `req` context (multi-tenant, trace ID) |
| `TRANSIENT` | Instance mới mỗi lần inject | Hiếm — provider có state riêng cho consumer |

```ts
@Injectable({ scope: Scope.REQUEST })
export class RequestScopedService {}
```

**Cảnh báo:** REQUEST scope bubble up — consumer cũng bị REQUEST → hiệu năng giảm. Hạn chế.

#### Custom providers

```ts
// useValue
{ provide: 'CONFIG', useValue: { apiKey: '...' } }

// useClass với override
{ provide: Logger, useClass: process.env.NODE_ENV === 'prod' ? ProdLogger : DevLogger }

// useFactory (async)
{
  provide: 'DB',
  useFactory: async (cfg: ConfigService) => createPool(cfg.get('DB_URL')),
  inject: [ConfigService],
}
```

### 3. Controllers, Services, Repositories

- **Controller**: nhận request, validate, gọi service. Không chứa business logic.
- **Service**: business logic, gọi repository/external.
- **Repository**: data access layer (TypeORM `Repository<T>`, Prisma client).

### 4. Pipes, Guards, Interceptors, Filters — pipeline

Thứ tự thực thi 1 request:

```
Middleware → Guards → Interceptors (before) → Pipes → Handler → Interceptors (after) → Filters (nếu error)
```

#### Pipes (validation + transform)

```ts
// main.ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));

// dto
export class CreateUserDto {
  @IsEmail() email: string;
  @IsString() @MinLength(2) name: string;
  @IsOptional() @IsInt() age?: number;
}

// controller
@Post()
create(@Body() dto: CreateUserDto) { return this.svc.create(dto); }
```

#### Guards (auth/authz)

```ts
@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private jwt: JwtService) {}
  canActivate(ctx: ExecutionContext): boolean {
    const req = ctx.switchToHttp().getRequest();
    const token = req.headers.authorization?.split(' ')[1];
    try {
      req.user = this.jwt.verify(token);
      return true;
    } catch {
      throw new UnauthorizedException();
    }
  }
}

@UseGuards(JwtAuthGuard)
@Get('me')
me(@Req() req) { return req.user; }
```

#### Interceptors

Use case: logging, transform response, cache, timeout.

```ts
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(ctx: ExecutionContext, next: CallHandler): Observable<any> {
    const start = Date.now();
    const req = ctx.switchToHttp().getRequest();
    return next.handle().pipe(
      tap(() => console.log(`${req.method} ${req.url} ${Date.now() - start}ms`))
    );
  }
}
```

#### Exception Filters

```ts
@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(ex: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const res = ctx.getResponse<Response>();
    res.status(ex.getStatus()).json({
      timestamp: new Date().toISOString(),
      message: ex.message,
    });
  }
}
```

### 5. DTO + class-validator + class-transformer

```ts
import { Type } from 'class-transformer';
import { IsEmail, IsString, ValidateNested } from 'class-validator';

class Address { @IsString() city: string; }

export class CreateUserDto {
  @IsEmail() email: string;
  @ValidateNested() @Type(() => Address) address: Address;
}
```

`ValidationPipe` cần `transform: true` để chuyển plain object → class instance.

### 6. TypeORM vs Prisma

| | TypeORM | Prisma |
|---|---------|--------|
| Style | Decorator entity / Repository pattern | Schema file → generated client |
| Type-safety | Trung bình | Cực mạnh (generated types) |
| Migration | TypeORM CLI | `prisma migrate` |
| Mature | Lâu năm, có nhiều issue | Mới, DX tốt |

```ts
// TypeORM
@Entity()
export class User {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column({ unique: true }) email: string;
}

// Prisma schema
model User {
  id    String @id @default(uuid())
  email String @unique
}
```

### 7. Microservices module

Transport hỗ trợ: TCP, Redis, NATS, RabbitMQ, Kafka, gRPC, MQTT.

```ts
// Kafka client
ClientsModule.register([{
  name: 'KAFKA_SERVICE',
  transport: Transport.KAFKA,
  options: {
    client: { brokers: ['kafka:9092'] },
    consumer: { groupId: 'user-service' },
  },
}]);

// Producer
@Inject('KAFKA_SERVICE') private client: ClientKafka;
this.client.emit('user.created', { id, email });

// Consumer
@MessagePattern('user.created')
handle(data: any) { /* ... */ }
```

`@MessagePattern` = req/resp; `@EventPattern` = fire-and-forget.

### 8. Coding task — convert Express → NestJS + JWT Guard + Logging Interceptor

```ts
// auth/jwt-auth.guard.ts (như trên)

// users/users.controller.ts
@Controller('users')
@UseGuards(JwtAuthGuard)
@UseInterceptors(LoggingInterceptor)
export class UsersController {
  constructor(private readonly svc: UsersService) {}

  @Get()
  list(@Query() q: ListUsersDto) { return this.svc.list(q); }

  @Post()
  create(@Body() dto: CreateUserDto) { return this.svc.create(dto); }

  @Get(':id')
  get(@Param('id', ParseUUIDPipe) id: string) { return this.svc.get(id); }

  @Patch(':id')
  update(@Param('id', ParseUUIDPipe) id: string, @Body() dto: UpdateUserDto) {
    return this.svc.update(id, dto);
  }

  @Delete(':id')
  @HttpCode(204)
  remove(@Param('id', ParseUUIDPipe) id: string) { return this.svc.remove(id); }
}
```

---

## NGÀY 12 — PostgreSQL & Database Design

### 1. Index types

| Index | Cấu trúc | Use case |
|-------|---------|----------|
| **B-tree** (default) | Balanced tree | Equality + range (`=`, `<`, `>`, `BETWEEN`, `ORDER BY`) |
| **Hash** | Hash table | Chỉ equality (`=`); ít dùng vì B-tree đủ tốt |
| **GIN** (Generalized Inverted Index) | Inverted | `jsonb` keys, full-text search (`tsvector`), array containment (`@>`) |
| **GiST** (Generalized Search Tree) | Tree mở rộng | Geometric (PostGIS), range types, full-text |
| **BRIN** | Block range | Bảng siêu lớn, dữ liệu sắp xếp tự nhiên (time-series) |
| **Partial index** | B-tree có WHERE | Index 1 phần dữ liệu (e.g. `WHERE deleted_at IS NULL`) |
| **Covering index** (`INCLUDE`) | B-tree + extra columns | Tránh heap fetch (index-only scan) |

```sql
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_posts_tags ON posts USING GIN (tags);
CREATE INDEX idx_users_active ON users (created_at) WHERE deleted_at IS NULL;
```

### 2. `EXPLAIN ANALYZE`

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users WHERE email = 'x@y';
```

Đọc:
- **Seq Scan**: full table scan → cần index nếu bảng lớn.
- **Index Scan / Index Only Scan**: dùng index. "Index Only" = không touch heap (covering).
- **Bitmap Heap Scan**: index ra nhiều row → bitmap.
- **Nested Loop / Hash Join / Merge Join**: chiến lược join.
- **cost=x..y rows=N width=B**: ước lượng planner.
- **actual time=x..y rows=N loops=M**: thực tế.
- **Buffers: shared hit/read**: cache hit vs disk read.

Mẹo: `EXPLAIN (ANALYZE, BUFFERS, VERBOSE, FORMAT JSON)` → đọc bằng tool (explain.dalibo.com).

### 3. Transactions, isolation levels

| Level | Dirty read | Non-repeatable read | Phantom read | Serialization anomaly |
|-------|-----------|---------------------|--------------|----------------------|
| READ UNCOMMITTED | (PG = RC) | Yes | Yes | Yes |
| READ COMMITTED (PG default) | No | Yes | Yes | Yes |
| REPEATABLE READ (PG = snapshot) | No | No | No (PG implement chặt hơn spec) | Yes |
| SERIALIZABLE | No | No | No | No |

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- ...
COMMIT;
```

**SERIALIZABLE** trong PG dùng **SSI** (Serializable Snapshot Isolation): có thể abort với `serialization_failure` → app phải retry.

### 4. Joins, subquery vs CTE, window functions

```sql
-- Joins
SELECT u.name, p.title
FROM users u
LEFT JOIN posts p ON p.user_id = u.id;

-- CTE
WITH active_users AS (
  SELECT * FROM users WHERE last_login > now() - INTERVAL '30 days'
)
SELECT au.id, COUNT(p.id) AS post_count
FROM active_users au
LEFT JOIN posts p ON p.user_id = au.id
GROUP BY au.id;

-- Window function
SELECT
  user_id,
  created_at,
  ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn
FROM posts;
-- Lấy bài mới nhất mỗi user: WHERE rn = 1
```

**CTE vs subquery (PG 12+):** CTE inline được (`MATERIALIZED`/`NOT MATERIALIZED`). Trước 12, CTE = optimization fence.

### 5. Normalization vs denormalization

- **1NF**: atomic values, không có nested.
- **2NF**: 1NF + không partial dependency với composite key.
- **3NF**: 2NF + không transitive dependency.
- **BCNF**: nghiêm hơn 3NF.

**Denormalize khi:**
- Read-heavy, query join quá nặng.
- Reporting / analytics (materialized view).
- Cần latency thấp (cache layer).

Trade-off: write phức tạp hơn, risk inconsistency.

### 6. N+1 query problem

```js
// XẤU
const posts = await Post.findAll();
for (const p of posts) {
  p.author = await User.findById(p.userId); // N queries
}

// TỐT — eager loading
const posts = await Post.findAll({ include: User });

// HOẶC DataLoader (batch + cache trong 1 tick)
const userLoader = new DataLoader(ids => User.find({ id: { $in: ids } }));
posts.map(p => userLoader.load(p.userId));
```

### 7. Practice — schema e-commerce

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  price_cents INT NOT NULL CHECK (price_cents >= 0),
  stock INT NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  status TEXT NOT NULL CHECK (status IN ('pending','paid','shipped','cancelled')),
  total_cents INT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);

CREATE TABLE order_items (
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id UUID NOT NULL REFERENCES products(id),
  quantity INT NOT NULL CHECK (quantity > 0),
  unit_price_cents INT NOT NULL,
  PRIMARY KEY (order_id, product_id)
);
```

**5 query phức tạp gợi ý:**
1. Top 10 sản phẩm bán chạy 30 ngày qua.
2. Doanh thu theo ngày + so sánh wow (window function `LAG`).
3. User có >3 đơn nhưng chưa từng cancel.
4. Tồn kho thấp + có order pending đang chiếm hàng.
5. Cohort retention (user đăng ký theo tháng, % quay lại tháng sau).

---

## NGÀY 13 — Redis & Caching

### 1. Data types & use case

| Type | Use case |
|------|----------|
| **String** | Cache JSON, counter (`INCR`), bitmap (`SETBIT` → active users) |
| **Hash** | Object (user profile, session) — tiết kiệm memory hơn nhiều String nhỏ |
| **List** | Queue (LPUSH/RPOP), recent items, timeline |
| **Set** | Tag, unique visitors, intersection (mutual friends) |
| **Sorted Set (ZSET)** | Leaderboard, rate limiter (sliding window), priority queue |
| **Stream** | Append-only log, event sourcing nhỏ, consumer group (giống Kafka thu nhỏ) |
| **HyperLogLog** | Đếm unique xấp xỉ (~0.81% error) — đếm UV daily |
| **Geo** | Lookup theo toạ độ (`GEOADD`, `GEORADIUS`) |
| **Bitmap / Bitfield** | Feature flag, attendance |

### 2. Caching patterns

#### Cache-aside (lazy loading) — phổ biến nhất

```js
async function getUser(id) {
  const cached = await redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached);
  const user = await db.user.findById(id);
  if (user) await redis.set(`user:${id}`, JSON.stringify(user), 'EX', 300);
  return user;
}
```

App quản lý cache. Miss → load DB → set. Update → invalidate.

#### Write-through

App ghi vào cache, cache ghi xuống DB đồng bộ. Đảm bảo consistency, write chậm hơn.

#### Write-behind (write-back)

App ghi vào cache, cache flush DB bất đồng bộ. Write nhanh, risk mất data nếu cache chết.

#### Read-through

Cache tự load từ DB khi miss (app không biết). Library / DB driver hỗ trợ (ít gặp trong Redis raw).

### 3. Cache invalidation strategies

> "There are only two hard things in CS: cache invalidation and naming things."

- **TTL** (expire tự động) — đơn giản, eventual consistency.
- **Explicit invalidation** — `DEL` khi update DB. Risk race condition (update DB → set cache cũ lẫn).
- **Write-through** — luôn đồng bộ.
- **Versioning** — key kèm version (`user:42:v3`); update tăng version, cũ tự hết.
- **Tag-based** — group key theo tag, invalidate tag.

**Race condition cổ điển** (Cache Stampede):
1. Key expire.
2. N request đồng thời miss.
3. N goroutine query DB.
Giải pháp: **single-flight** (chỉ 1 fetch, còn lại đợi), **stale-while-revalidate**, distributed lock.

### 4. TTL & eviction policies

- `EXPIRE key seconds`, `SET key val EX 60`, `TTL key`.
- Eviction (khi đầy maxmemory):
  - `noeviction` (default) — reject write.
  - `allkeys-lru` — bỏ key ít dùng nhất (mọi key).
  - `volatile-lru` — chỉ key có TTL.
  - `allkeys-lfu` — Least Frequently Used (Redis 4+).
  - `volatile-ttl` — bỏ key sắp hết hạn nhất.
  - `allkeys-random`, `volatile-random`.

Recommend: `allkeys-lru` cho pure cache, `volatile-lru` nếu mix data + cache.

### 5. Distributed lock — Redlock & tranh cãi

Single-instance:
```
SET lock:resource random_value NX PX 30000
```
- `NX`: chỉ set nếu chưa tồn tại.
- `PX`: TTL ms.
- Random value để release đúng owner (tránh release nhầm lock người khác).

Release atomic bằng Lua:
```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("DEL", KEYS[1])
else return 0 end
```

**Redlock** (multi-node): lock đồng thời trên N node, cần đa số (N/2+1) thành công.

**Tranh cãi:** Martin Kleppmann chỉ ra Redlock không an toàn khi có GC pause / clock drift / network partition — không phù hợp cho correctness-critical (financial). Antirez (tác giả Redis) phản biện. **Kết luận:** dùng Redlock cho hiệu năng (efficient lock), không dùng cho correctness (dùng Zookeeper / etcd / Postgres advisory lock).

### 6. Pub/Sub vs Streams

| | Pub/Sub | Streams |
|---|---------|---------|
| Persistence | Không (fire-and-forget) | Có (append-only log) |
| Subscriber offline | Mất msg | Read từ ID cũ |
| Consumer group | Không | Có (`XREADGROUP`) |
| Vs Kafka | Đơn giản, no replay | Gần Kafka (nhỏ hơn) |

### 7. Rate limiter

#### Token bucket

Bucket có capacity N, refill r token/s. Mỗi request tiêu 1 token. Hết → reject.

#### Sliding window log

Lưu timestamp mỗi request trong ZSET. Đếm trong window. Chính xác nhất, tốn memory.

#### Sliding window counter

2 counter (current + previous window), nội suy. Cân bằng accuracy + memory.

### 8. Coding task — Rate limiter sliding window log

```ts
// rate-limit.middleware.ts (Redis ioredis)
import type { Request, Response, NextFunction } from 'express';
import Redis from 'ioredis';
const redis = new Redis();

export function rateLimit(opts: { windowMs: number; max: number; keyFn?: (req: Request) => string }) {
  const { windowMs, max, keyFn = (r) => r.ip } = opts;
  return async (req: Request, res: Response, next: NextFunction) => {
    const key = `rl:${keyFn(req)}`;
    const now = Date.now();
    const windowStart = now - windowMs;

    const pipeline = redis.multi();
    pipeline.zremrangebyscore(key, 0, windowStart);   // dọn cũ
    pipeline.zadd(key, now, `${now}-${Math.random()}`); // ghi timestamp
    pipeline.zcard(key);                               // đếm
    pipeline.pexpire(key, windowMs);                   // refresh TTL
    const results = await pipeline.exec();
    const count = results?.[2]?.[1] as number;

    res.setHeader('X-RateLimit-Limit', max);
    res.setHeader('X-RateLimit-Remaining', Math.max(0, max - count));

    if (count > max) {
      return res.status(429).json({ message: 'Too many requests' });
    }
    next();
  };
}
```

**Production note:** dùng Lua script để atomic hoá toàn bộ pipeline (tránh race khi count > max nhưng đã add).

```lua
-- atomic.lua
local key = KEYS[1]
local now = tonumber(ARGV[1])
local windowMs = tonumber(ARGV[2])
local max = tonumber(ARGV[3])
local member = ARGV[4]

redis.call('ZREMRANGEBYSCORE', key, 0, now - windowMs)
local count = redis.call('ZCARD', key)
if count >= max then return {0, count} end
redis.call('ZADD', key, now, member)
redis.call('PEXPIRE', key, windowMs)
return {1, count + 1}
```

---

## NGÀY 14 — Auth & Security

### 1. JWT

```
header.payload.signature
```

- **Header**: `{ "alg": "HS256", "typ": "JWT" }` → base64url.
- **Payload**: claims (`sub`, `iat`, `exp`, custom). **KHÔNG** chứa secret — payload chỉ encode, ai cũng đọc được.
- **Signature**: `HMAC_SHA256(base64url(header) + "." + base64url(payload), secret)` (HS256) hoặc RSA sign (RS256).

#### HS256 vs RS256

| | HS256 | RS256 |
|---|-------|-------|
| Algorithm | Symmetric HMAC | Asymmetric RSA |
| Key | Shared secret | Private (sign) + Public (verify) |
| Use case | Mono service | Microservices, OAuth/OIDC, verify ở client/3rd party |
| Risk | Lộ secret = giả token | Public key chỉ verify, không sign |

**Bẫy `alg: none`**: lib cũ chấp nhận token với `alg: none` (không signature) → bypass auth. Luôn whitelist alg.

### 2. Access token vs Refresh token rotation

- **Access token**: ngắn hạn (5-15 phút), gửi mỗi request (`Authorization: Bearer ...`). Stateless.
- **Refresh token**: dài hạn (7-30 ngày), chỉ gửi cho endpoint refresh. Lưu DB/Redis để revoke.
- **Rotation**: mỗi lần refresh → cấp refresh token mới, **revoke** cái cũ. Detect reuse → coi như compromise → revoke toàn family.

```ts
// refresh handler
async function refresh(oldToken: string) {
  const payload = jwt.verify(oldToken, REFRESH_SECRET);
  const stored = await redis.get(`refresh:${payload.jti}`);
  if (!stored) {
    // Reuse detected → revoke all tokens of this user
    await redis.del(`refresh_family:${payload.userId}:*`);
    throw new UnauthorizedException('Refresh token reuse detected');
  }
  await redis.del(`refresh:${payload.jti}`);
  return issueTokens(payload.userId);
}
```

### 3. OAuth2 flows

#### Authorization Code + PKCE (recommended cho SPA/mobile)

```
1. Client sinh code_verifier (random) → code_challenge = SHA256(verifier).
2. User → /authorize?response_type=code&code_challenge=...&code_challenge_method=S256
3. User login, consent → redirect_uri?code=AUTH_CODE
4. Client POST /token với code + code_verifier (PKCE chứng minh sở hữu).
5. Server verify SHA256(verifier) == challenge → trả access + refresh.
```

PKCE chống intercept AUTH_CODE (mobile deep link, browser).

#### Client Credentials

Machine-to-machine. Client gửi `client_id` + `client_secret` → access token. Không user.

#### Implicit (deprecated)

Token trả thẳng qua URL fragment. Bị bỏ vì leak qua referrer, history. Dùng Auth Code + PKCE thay.

#### Resource Owner Password (deprecated)

Client tự thu password user → đổi token. Vi phạm nguyên tắc OAuth (don't share password). Tránh.

### 4. OpenID Connect (OIDC) vs OAuth2

- **OAuth2** = authorization (cấp quyền truy cập resource).
- **OIDC** = authentication layer trên OAuth2. Thêm **ID Token** (JWT chứa user identity: `sub`, `email`, `name`).
- OIDC chuẩn hoá `userinfo` endpoint, discovery doc (`/.well-known/openid-configuration`).

### 5. SSO: SAML vs OIDC

- **SAML**: XML-based, enterprise legacy (workday, salesforce). Browser POST SAML Assertion.
- **OIDC**: JSON/JWT, modern web/mobile. Đang thay thế SAML cho new system.
- **Both**: support SSO (login 1 lần ở IdP, dùng cho nhiều SP).

### 6. Session-based vs Token-based — trade-off

| | Session (cookie + server store) | JWT (stateless) |
|---|---|---|
| Server state | Có (Redis/DB) | Không |
| Revoke | Dễ (xoá session) | Khó (cần blacklist) |
| Scale | Cần shared store | Stateless dễ scale |
| CSRF | Phải phòng (SameSite, CSRF token) | Ít hơn nếu dùng Authorization header |
| XSS | HttpOnly cookie an toàn hơn | localStorage → JS đọc được |
| Mobile | Không thuận | JWT tự nhiên |

**Best practice 2025:** dùng cookie HttpOnly + SameSite=Lax/Strict cho web, JWT cho mobile/API.

### 7. Common attacks

#### XSS (Cross-Site Scripting)

Attacker inject JS vào trang nạn nhân.
- **Stored**: lưu DB (comment chứa `<script>`).
- **Reflected**: qua query param.
- **DOM-based**: client side render unsafe.

Phòng:
- Escape output (React tự escape; chỉ `dangerouslySetInnerHTML` mới nguy hiểm).
- **CSP** (Content Security Policy): `Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-xxx'`.
- Cookie `HttpOnly` → JS không đọc được.
- Sanitize input nếu phải cho HTML (DOMPurify).

#### CSRF (Cross-Site Request Forgery)

Browser nạn nhân tự gửi request kèm cookie đến site bạn → action ngoài ý muốn.

Phòng:
- Cookie `SameSite=Lax` (default modern browser) hoặc `Strict`.
- CSRF token (double-submit cookie hoặc sync token).
- Verify `Origin`/`Referer`.
- API dùng `Authorization: Bearer` thay cookie → không bị CSRF.

#### SQL Injection

```js
// XẤU
db.query(`SELECT * FROM users WHERE email = '${email}'`);
// email = "x' OR '1'='1" → bypass.

// TỐT
db.query('SELECT * FROM users WHERE email = $1', [email]);
```

Luôn parameterized query / ORM. Đừng concat SQL.

#### SSRF (Server-Side Request Forgery)

App fetch URL do user cung cấp → attacker buộc fetch internal endpoint (`http://169.254.169.254/` AWS metadata, `http://localhost:6379`).

Phòng:
- Whitelist domain/scheme.
- Resolve DNS, reject private IP range (10.0.0.0/8, 169.254/16, 127/8).
- Disable redirect hoặc validate sau redirect.
- Network policy (egress firewall).

#### IDOR (Insecure Direct Object Reference)

`GET /api/orders/123` không check ownership → user A xem được order user B.

Phòng:
- Server check `order.userId === req.user.id`.
- Dùng UUID không đoán được + check authz.

#### Prototype Pollution

```js
const merge = (a, b) => Object.assign(a, b);
merge({}, JSON.parse('{"__proto__": {"isAdmin": true}}'));
// → Object.prototype.isAdmin = true → mọi object đều isAdmin.
```

Phòng:
- Dùng `Object.create(null)` cho map.
- Block key `__proto__`, `constructor`, `prototype` khi merge từ user input.
- Lib safe (`lodash` đã patch, `hoek`, `merge` cẩn thận).

### 8. HTTPS, CORS preflight, CSP, cookie flags

#### CORS preflight

Trình duyệt gửi `OPTIONS` trước khi cross-origin request "non-simple" (method != GET/POST/HEAD, hoặc có custom header, hoặc Content-Type != form/text/plain).

```
OPTIONS /api/x
Origin: https://app.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Authorization

→
Access-Control-Allow-Origin: https://app.com
Access-Control-Allow-Methods: PUT
Access-Control-Allow-Headers: Authorization
Access-Control-Max-Age: 600
```

`credentials: 'include'` (cookie) → server **không** được dùng `Allow-Origin: *`, phải echo origin cụ thể + `Access-Control-Allow-Credentials: true`.

#### CSP

```
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-abc123'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self' https://api.com
```

Chặn inline script trừ khi có nonce/hash → mitigate XSS nặng.

#### Cookie flags

- `Secure` — chỉ gửi qua HTTPS.
- `HttpOnly` — JS không đọc được (chống XSS leak).
- `SameSite=Strict|Lax|None` — chống CSRF.
- `Path`, `Domain`, `Max-Age`.
- `__Host-` prefix → chỉ accept khi `Secure` + `Path=/` + không có `Domain` → an toàn nhất.

### 9. Coding task — Full JWT auth + refresh rotation + revoke

```ts
// auth.service.ts
@Injectable()
export class AuthService {
  constructor(
    private jwt: JwtService,
    @Inject('REDIS') private redis: Redis,
    private users: UsersService,
  ) {}

  async login(email: string, password: string) {
    const user = await this.users.findByEmail(email);
    if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
      throw new UnauthorizedException('Invalid credentials');
    }
    return this.issueTokens(user.id);
  }

  private async issueTokens(userId: string) {
    const jti = crypto.randomUUID();
    const familyId = crypto.randomUUID();

    const accessToken = this.jwt.sign(
      { sub: userId },
      { secret: process.env.ACCESS_SECRET, expiresIn: '15m' },
    );
    const refreshToken = this.jwt.sign(
      { sub: userId, jti, fid: familyId },
      { secret: process.env.REFRESH_SECRET, expiresIn: '7d' },
    );

    await this.redis.set(
      `refresh:${jti}`,
      JSON.stringify({ userId, familyId }),
      'EX',
      7 * 24 * 3600,
    );
    await this.redis.sadd(`family:${familyId}`, jti);

    return { accessToken, refreshToken };
  }

  async refresh(token: string) {
    let payload: any;
    try {
      payload = this.jwt.verify(token, { secret: process.env.REFRESH_SECRET });
    } catch {
      throw new UnauthorizedException();
    }

    const stored = await this.redis.get(`refresh:${payload.jti}`);
    if (!stored) {
      // Reuse detected → revoke entire family
      const members = await this.redis.smembers(`family:${payload.fid}`);
      for (const j of members) await this.redis.del(`refresh:${j}`);
      await this.redis.del(`family:${payload.fid}`);
      throw new UnauthorizedException('Refresh reuse detected');
    }

    await this.redis.del(`refresh:${payload.jti}`);
    await this.redis.srem(`family:${payload.fid}`, payload.jti);
    return this.rotateInFamily(payload.sub, payload.fid);
  }

  private async rotateInFamily(userId: string, familyId: string) {
    const jti = crypto.randomUUID();
    const accessToken = this.jwt.sign(
      { sub: userId },
      { secret: process.env.ACCESS_SECRET, expiresIn: '15m' },
    );
    const refreshToken = this.jwt.sign(
      { sub: userId, jti, fid: familyId },
      { secret: process.env.REFRESH_SECRET, expiresIn: '7d' },
    );
    await this.redis.set(
      `refresh:${jti}`,
      JSON.stringify({ userId, familyId }),
      'EX',
      7 * 24 * 3600,
    );
    await this.redis.sadd(`family:${familyId}`, jti);
    return { accessToken, refreshToken };
  }

  async logout(refreshToken: string) {
    const payload: any = this.jwt.decode(refreshToken);
    if (payload?.jti) {
      await this.redis.del(`refresh:${payload.jti}`);
      await this.redis.srem(`family:${payload.fid}`, payload.jti);
    }
  }
}
```

**Client lưu token:**
- Web: refresh trong cookie `HttpOnly Secure SameSite=Strict`, access trong memory (không localStorage).
- Mobile: secure storage (Keychain / Keystore).

---

## CHECKLIST TỰ KIỂM TRA (cuối tuần 2)

### Node.js
- [ ] Vẽ được 6 phase event loop + biết thread pool xử lý gì.
- [ ] Giải thích backpressure trong stream + dùng `pipeline`.
- [ ] Phân biệt Cluster vs Worker Threads.
- [ ] Liệt kê 5 memory leak patterns + cách debug bằng heap snapshot.

### Express
- [ ] Viết được middleware chain + error handler 4 tham số.
- [ ] Implement async wrapper, validate với `express-validator`.
- [ ] Áp dụng `helmet`, `cors`, `rate-limit` đúng cách.

### NestJS
- [ ] Giải thích module, DI, 3 scope provider.
- [ ] Phân biệt Pipe/Guard/Interceptor/Filter — thứ tự pipeline.
- [ ] Viết Guard JWT, Interceptor logging.
- [ ] Biết Microservices module + Kafka transport.

### PostgreSQL
- [ ] Phân biệt B-tree/GIN/GiST/BRIN/Partial.
- [ ] Đọc được `EXPLAIN ANALYZE`.
- [ ] 4 isolation level + hiện tượng từng level.
- [ ] Giải N+1 với eager load / DataLoader.
- [ ] Thiết kế schema + viết query window function.

### Redis
- [ ] 7 data type + use case.
- [ ] 4 caching pattern + race condition giải pháp.
- [ ] Eviction policies, distributed lock & tranh cãi Redlock.
- [ ] Implement rate limiter sliding window log (atomic Lua).

### Auth & Security
- [ ] JWT structure, HS256 vs RS256, bẫy `alg: none`.
- [ ] Refresh rotation + reuse detection.
- [ ] OAuth2 Authorization Code + PKCE flow vẽ được.
- [ ] OIDC vs OAuth2.
- [ ] 6 attacks (XSS/CSRF/SQLi/SSRF/IDOR/proto pollution) + phòng chống.
- [ ] CORS preflight, CSP, cookie flags.

---

## TÀI LIỆU THAM KHẢO

- Node.js docs: https://nodejs.org/docs
- NestJS docs: https://docs.nestjs.com
- PostgreSQL docs: https://www.postgresql.org/docs
- Redis docs: https://redis.io/docs
- OWASP Top 10: https://owasp.org/Top10/
- OAuth 2.0 + PKCE (RFC 7636): https://datatracker.ietf.org/doc/html/rfc7636
- JWT best practices (RFC 8725): https://datatracker.ietf.org/doc/html/rfc8725
- Martin Kleppmann — Redlock critique: https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html
