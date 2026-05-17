# Kế hoạch ôn tập phỏng vấn — Fullstack Developer (Next.js + Node.js)
**Vị trí:** Viettel AI & Data Services Center | Mạnh Frontend, có yêu cầu BE rõ ràng
**Thời lượng:** 3 tuần (có thể nén lại 2 tuần nếu gấp)

---

## 1. Phân tích trọng tâm JD

### Bắt buộc (must-have)
- **Next.js (3+ năm)**, React Hooks, TypeScript, HTML/CSS
- **Node.js** + **ExpressJS / NestJS**
- SSR / CSR / SSG, API integration
- PostgreSQL, MongoDB hoặc MySQL
- Authentication & Authorization (JWT, OAuth2, SSO)
- Git, Docker, CI/CD
- Web security cơ bản, Responsive design

### Ưu tiên (nice-to-have) — nên có 2-3 món để tạo điểm cộng
- Kubernetes / Cloud
- Redis, Kafka, Elasticsearch
- Microservices
- SaaS / hệ thống lớn
- SEO, Core Web Vitals

### Định hướng câu hỏi phỏng vấn dự kiến
- **~50%** Frontend deep (Next.js render modes, performance, React internals)
- **~30%** Backend (Node.js, NestJS/Express, DB design, caching, auth)
- **~15%** System design / DevOps
- **~5%** Behavioral, culture-fit

---

## 2. Lộ trình 3 tuần

### TUẦN 1 — Frontend & Fundamentals (5-6h/ngày)

#### Ngày 1-2: JavaScript & TypeScript deep
- Event loop, microtask vs macrotask, promise scheduling
- Closures, scope, `this` binding, prototype chain
- TS generics, utility types (`Partial`, `Pick`, `Omit`, `Record`, `ReturnType`), discriminated unions, `as const`
- **Practice:** implement `debounce`, `throttle`, `deepClone`, `Promise.all` từ scratch

#### Ngày 3-4: React deep
- Hooks: `useEffect` (dependency rules, cleanup), `useMemo`/`useCallback` (khi nào KHÔNG nên dùng), `useRef`, `useReducer`, custom hooks
- React reconciliation, virtual DOM, keys, Fiber (mức khái niệm)
- Context vs state management (Zustand, Redux Toolkit, Jotai)
- Error boundaries, Suspense, code splitting
- **Practice:** build infinite-scroll list + custom `useFetch` hook

#### Ngày 5-7: Next.js
- **App Router vs Pages Router** (Viettel có thể hỏi cả 2 — phải nắm rõ khác biệt)
- Rendering: SSR, SSG, ISR, CSR, RSC (Server Components vs Client Components)
- Data fetching: `fetch` với revalidate, `getServerSideProps`, `getStaticProps`, `generateStaticParams`
- Caching layers của Next.js 14+: Request Memoization, Data Cache, Full Route Cache, Router Cache
- Middleware, route handlers, parallel routes, intercepting routes
- Image/Font optimization, dynamic imports, lazy loading
- SEO: metadata API, sitemap, robots, Core Web Vitals (LCP, FID/INP, CLS)
- **Practice:** build mini-blog có cả SSG (list) + ISR (detail) + dynamic OG image

---

### TUẦN 2 — Backend deep (TRỌNG TÂM theo yêu cầu) — 6-7h/ngày

#### Ngày 8: Node.js core
- Event loop phases (timers → pending → poll → check → close)
- libuv, thread pool, `process.nextTick` vs `setImmediate`
- Streams (Readable, Writable, Duplex, Transform) + backpressure
- Buffer, EventEmitter
- Cluster mode vs Worker Threads — khi nào dùng cái nào
- Memory leak common patterns + cách debug (heap snapshot, `--inspect`)

#### Ngày 9: Express
- Middleware pattern, error-handling middleware (4 tham số)
- Routing, route params vs query, async error wrapper
- Security middleware: `helmet`, `cors`, `rate-limit`, `express-validator`
- **Coding task:** xây REST API CRUD cho `User` + `Post`, có validation + error handling chuẩn

#### Ngày 10-11: NestJS (RẤT QUAN TRỌNG — JD có ghi)
- Module system, Dependency Injection (providers, scopes: SINGLETON/REQUEST/TRANSIENT)
- Controllers, Services, Repositories pattern
- Pipes (validation), Guards (auth), Interceptors (logging, transform, cache), Filters (exception)
- DTO + `class-validator` + `class-transformer`
- TypeORM hoặc Prisma integration
- Microservices module (TCP, Redis, Kafka transport)
- **Coding task:** convert Express CRUD ở ngày 9 sang NestJS với guard JWT + interceptor logging

#### Ngày 12: PostgreSQL & Database design
- Index types: B-tree, Hash, GIN, GiST — khi nào dùng
- `EXPLAIN ANALYZE` đọc query plan
- Transactions, isolation levels (READ COMMITTED, REPEATABLE READ, SERIALIZABLE)
- Joins (inner/left/right/full), subquery vs CTE, window functions
- Normalization (1NF → 3NF) vs denormalization khi nào hợp lý
- N+1 query problem + cách giải (eager loading, dataloader)
- **Practice:** thiết kế schema cho 1 hệ thống nhỏ (ví dụ: e-commerce hoặc booking) + viết 5 query phức tạp

#### Ngày 13: Redis & Caching
- Data types: String, Hash, List, Set, Sorted Set, Stream — use case của mỗi loại
- Caching patterns: **cache-aside, write-through, write-behind, read-through**
- Cache invalidation strategies — "There are only two hard things in CS..."
- TTL, eviction policies (LRU, LFU, allkeys-lru)
- Distributed lock với Redis (Redlock — và tại sao nó tranh cãi)
- Pub/Sub, Streams (so với Kafka)
- Rate limiter (token bucket, sliding window) — **classic coding question**
- **Coding task:** implement rate limiter middleware bằng Redis (sliding window log)

#### Ngày 14: Auth & Security
- JWT: structure (header.payload.signature), HS256 vs RS256, access token vs refresh token rotation
- OAuth2 flows: Authorization Code + PKCE, Client Credentials, Implicit (đã deprecated)
- OpenID Connect vs OAuth2
- SSO: SAML, OIDC — khái niệm
- Session-based vs token-based auth — trade-off
- Common attacks: **XSS, CSRF, SQL Injection, SSRF, IDOR, prototype pollution** — cách phòng chống
- HTTPS, CORS preflight, CSP, HttpOnly + SameSite cookies
- **Coding task:** implement full JWT auth flow với refresh token rotation + revoke list trên Redis

---

### TUẦN 3 — System Design, DevOps & Mock Interview (5-6h/ngày)

#### Ngày 15: Docker & Kubernetes
- Dockerfile best practices: multi-stage build, layer caching, non-root user, `.dockerignore`
- Docker Compose for local dev
- K8s objects: Pod, Deployment, Service (ClusterIP/NodePort/LoadBalancer), Ingress, ConfigMap, Secret
- Liveness vs Readiness probes
- HPA (autoscaling), rolling update strategy
- **Practice:** viết Dockerfile multi-stage cho Next.js app < 200MB, viết K8s manifest deploy

#### Ngày 16: CI/CD & GitLab
- GitLab CI: `.gitlab-ci.yml`, stages, jobs, artifacts, cache, environments
- Build → Test → Lint → Security scan → Deploy pipeline
- Trunk-based vs Git Flow
- Semantic versioning, conventional commits
- **Practice:** viết pipeline GitLab CI deploy 1 NestJS service lên K8s (giả lập)

#### Ngày 17: Microservices & Kafka
- Monolith vs Microservices — khi nào nên/không nên tách
- Communication: sync (REST, gRPC) vs async (message queue, event-driven)
- Kafka: topic, partition, consumer group, offset, replication factor
- Patterns: Saga, CQRS, Event Sourcing, Outbox pattern
- Service discovery, circuit breaker, retry với exponential backoff
- Distributed tracing (OpenTelemetry, Jaeger)

#### Ngày 18-19: System Design practice
Luyện 4-5 bài (mỗi bài 45 phút):
1. **URL shortener** (cơ bản — phải làm trơn tru)
2. **Rate limiter as a service**
3. **News feed / timeline** (hot, dễ liên quan tới sản phẩm Viettel)
4. **Chat realtime** (WebSocket, message ordering)
5. **File upload service** (chunked upload, S3 presigned URL)

Framework trả lời: **Requirement → Capacity estimation → API design → Data model → High-level architecture → Deep-dive 1-2 components → Scale & bottleneck**

#### Ngày 20: Behavioral & câu hỏi thường gặp
- 1 lần làm bug khó nhất bạn từng debug
- 1 lần conflict trong team xử lý thế nào
- 1 lần optimize performance — số liệu cụ thể trước/sau
- Tại sao chọn Viettel AI? (research công ty: VTCC, VinAI gen AI, các sản phẩm Viettel Money, Viettel Cloud)
- Câu hỏi ngược dành cho interviewer (chuẩn bị 3-5 câu)

#### Ngày 21: Mock interview tổng + review yếu điểm
- Tự quay video trả lời 10 câu hỏi
- Code 2 bài LeetCode medium under timer
- Đọc lại note các phần còn lung lay

---

## 3. Coding practice — phần BE (chạy song song xuyên suốt)

### Mỗi ngày 1-2 bài (~45 phút/bài)

#### Tier 1 — Must do (15 bài, focus algorithmic foundation)
- **Array/String:** Two Sum, Longest Substring Without Repeating, Group Anagrams, Product of Array Except Self
- **Hash/Map:** LRU Cache (LeetCode 146 — kinh điển BE), LFU Cache
- **Stack/Queue:** Valid Parentheses, Min Stack, Sliding Window Maximum
- **Tree:** BFS/DFS basic, LCA, Serialize/Deserialize Binary Tree
- **Graph:** Course Schedule (topological sort), Number of Islands
- **DP:** Coin Change, Longest Increasing Subsequence

#### Tier 2 — BE-flavored coding tasks (làm 5 bài này)
Các bài này phỏng vấn BE Việt Nam hay hỏi:
1. **Implement LRU Cache** không dùng thư viện (HashMap + Doubly Linked List)
2. **Rate limiter** (token bucket + sliding window) — code Node.js + Redis
3. **In-memory pub/sub** đơn giản (EventEmitter từ scratch)
4. **Async task queue** với concurrency limit (giống `p-limit`)
5. **Debounce/Throttle** server-side cho API endpoint

#### Tier 3 — Mini system (nếu còn thời gian)
Build 1 dự án nhỏ ~3 ngày cuối tuần 2 — bỏ vào GitHub để show:
- **Mini URL shortener** với NestJS + PostgreSQL + Redis cache + JWT auth + Docker Compose + GitLab CI
- Bonus điểm: thêm rate limit, có test (Jest), có Swagger docs

---

## 4. Câu hỏi phỏng vấn — checklist tự test

### Next.js / React
- Khác nhau giữa SSR, SSG, ISR, RSC? Khi nào dùng cái nào?
- App Router caching có mấy tầng? `revalidateTag` hoạt động sao?
- `useMemo` có thực sự tối ưu không? Khi nào dùng phản tác dụng?
- Tại sao không nên đặt state vào Context lớn?
- Cách giảm bundle size cho Next.js app?
- Hydration error là gì, debug ra sao?

### Node.js / NestJS
- Giải thích event loop. `setImmediate` vs `process.nextTick` khác gì?
- Single-thread Node.js xử lý concurrent request kiểu gì?
- Khi nào dùng Worker Threads thay vì Cluster?
- DI trong NestJS hoạt động thế nào? Provider scope khác nhau ra sao?
- Pipe, Guard, Interceptor, Filter — thứ tự execution?
- Cách handle uncaughtException và unhandledRejection?

### Database
- Index B-tree vs Hash khác gì? Khi nào index làm chậm query?
- Transaction isolation level: phantom read xảy ra ở level nào?
- Cách giải N+1 query?
- Khi nào dùng NoSQL thay vì PostgreSQL?
- Đọc query plan EXPLAIN — chỉ ra bottleneck?

### Redis
- Cache stampede là gì? Cách phòng?
- Khi cache và DB inconsistent — strategy nào?
- Redlock có vấn đề gì? Khi nào nên dùng?
- Sorted set dùng để làm leaderboard ra sao?

### System
- Thiết kế hệ thống X với Y triệu user/ngày?
- Khi service A gọi B mà B chậm — xử lý sao? (circuit breaker, fallback, timeout, retry)
- Idempotency là gì? Cách implement?
- Database scale ngang khó hơn dọc ở chỗ nào?

---

## 5. Tài liệu tham khảo

### Free, chất lượng cao
- **Next.js docs** (nextjs.org/docs) — đọc App Router section 2 lần
- **NestJS docs** (docs.nestjs.com) — fundamentals + techniques
- **Patterns.dev** — React + rendering patterns
- **Refactoring Guru** — design patterns
- **System Design Primer** (GitHub: donnemartin/system-design-primer)
- **High Scalability blog** — real-world architecture
- **PostgreSQL Tutorial** (postgresqltutorial.com)

### Sách (nếu có thời gian)
- *Designing Data-Intensive Applications* — Martin Kleppmann (gối đầu giường BE)
- *You Don't Know JS Yet* — Kyle Simpson
- *Database Internals* — Alex Petrov

### YouTube channels
- Hussein Nasser (BE + DB deep)
- ByteByteGo (system design visual)
- Theo - t3.gg (Next.js + modern stack)
- Jack Herrington (React deep dives)

---

## 6. Tuần ôn tập — lưu ý cuối

### Phân bổ năng lượng
- **70%** thời gian cho điểm yếu của bạn — đừng học cái đã giỏi
- **20%** ôn lại điểm mạnh để present cho mượt
- **10%** behavioral + research công ty

### Trước phỏng vấn 2 ngày
- Ngủ đủ 8h, không nhồi kiến thức mới
- Review CV — chuẩn bị kể chi tiết MỌI dự án trên CV (interviewer sẽ đào vào đây)
- Chuẩn bị 2-3 câu chuyện STAR (Situation - Task - Action - Result)

### Ngày phỏng vấn
- Có giấy + bút để vẽ system design
- Nếu bí: nói to suy nghĩ, ask clarifying question — đừng im
- Cuối buổi luôn hỏi ngược 2-3 câu (về team, về sản phẩm, về roadmap)

---

**Chốt:** Theo plan này, sau 3 tuần bạn cover được ~85% các câu interviewer Viettel AI có thể hỏi. Phần BE được đào sâu (7 ngày trong tuần 2 + coding practice song song). Điều chỉnh tốc độ tùy theo background hiện tại của bạn.

Chúc bạn phỏng vấn thành công! 🚀
