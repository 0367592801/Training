# TUẦN 3 — System Design, DevOps & Mock Interview (Ôn tập chi tiết)

> Tài liệu ôn tập đi kèm `Ke_hoach_on_tap_Fullstack_Viettel_AI.md`. Trọng tâm: Docker/K8s, CI/CD, Microservices/Kafka, System Design framework + 5 case, behavioral + Viettel context, mock interview.

---

## NGÀY 15 — Docker & Kubernetes

### 1. Dockerfile best practices

#### Multi-stage build

Tách build env (nặng) khỏi runtime (mỏng). Image cuối chỉ chứa artifact + runtime tối thiểu.

```dockerfile
# ---- Stage 1: deps ----
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --frozen-lockfile

# ---- Stage 2: builder ----
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

# ---- Stage 3: runner ----
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup -S nodejs -g 1001 && adduser -S nextjs -u 1001

# Next standalone output (next.config.js: output: 'standalone')
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
COPY --from=builder --chown=nextjs:nodejs /app/public ./public

USER nextjs
EXPOSE 3000
ENV PORT=3000 HOSTNAME=0.0.0.0

HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/api/health || exit 1
CMD ["node", "server.js"]
```

#### Layer caching

- COPY `package.json` + lockfile **trước** code → `npm ci` cache lại khi code đổi nhưng deps không đổi.
- Lệnh ít thay đổi → đặt trên đầu.
- Mỗi `RUN` tạo 1 layer → gộp khi logic liên quan: `RUN apt-get update && apt-get install -y x y && rm -rf /var/lib/apt/lists/*`.

#### Non-root user

Container chạy root = security risk (escape container, ghi mount host). Tạo user riêng + `USER`.

#### `.dockerignore`

Loại bỏ khỏi build context:
```
node_modules
.next
.git
.env*
*.log
.vscode
.idea
README.md
coverage
```

Giảm context size + tránh leak secret.

#### Size optimization

- Base alpine (5MB) thay debian (~100MB) khi có thể.
- Distroless (`gcr.io/distroless/nodejs20`) — không shell, attack surface min.
- `npm prune --production` hoặc `npm ci --omit=dev` sau build.
- Multi-stage + `output: 'standalone'` cho Next.js → <200MB.

### 2. Docker Compose (local dev)

```yaml
version: '3.9'
services:
  app:
    build: .
    ports: ['3000:3000']
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/app
      - REDIS_URL=redis://redis:6379
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_started }
    volumes:
      - .:/app
      - /app/node_modules

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: app
    volumes: ['pgdata:/var/lib/postgresql/data']
    healthcheck:
      test: ['CMD', 'pg_isready', '-U', 'user']
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports: ['6379:6379']

volumes:
  pgdata:
```

### 3. K8s objects

#### Pod

Smallest deploy unit. 1+ container share network + storage. Hiếm khi deploy trực tiếp — luôn qua controller (Deployment).

#### Deployment

Quản lý ReplicaSet → đảm bảo N pod replica. Rolling update, rollback.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web }
spec:
  replicas: 3
  selector: { matchLabels: { app: web } }
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: web
          image: registry/web:v1.2.3
          ports: [{ containerPort: 3000 }]
          envFrom:
            - configMapRef: { name: web-config }
            - secretRef: { name: web-secret }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { cpu: 500m, memory: 512Mi }
          livenessProbe:
            httpGet: { path: /api/health, port: 3000 }
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /api/ready, port: 3000 }
            initialDelaySeconds: 5
            periodSeconds: 5
```

#### Service

| Type | Mục đích |
|------|----------|
| **ClusterIP** (default) | Internal-only IP, service-to-service trong cluster |
| **NodePort** | Expose qua port của mỗi node (30000-32767) — dev/test |
| **LoadBalancer** | Cloud LB (AWS ELB, GCP LB), public |
| **ExternalName** | DNS CNAME alias đến external host |

```yaml
apiVersion: v1
kind: Service
metadata: { name: web-svc }
spec:
  type: ClusterIP
  selector: { app: web }
  ports: [{ port: 80, targetPort: 3000 }]
```

#### Ingress

L7 routing (host + path) → 1 LB cho nhiều service. Cần Ingress Controller (nginx-ingress, traefik).

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ing
  annotations: { cert-manager.io/cluster-issuer: letsencrypt }
spec:
  tls: [{ hosts: [app.com], secretName: app-tls }]
  rules:
    - host: app.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: web-svc, port: { number: 80 } } }
```

#### ConfigMap & Secret

- **ConfigMap**: config non-sensitive (env, file).
- **Secret**: base64 (KHÔNG phải encrypt — chỉ encoding). Bật **encryption at rest** + RBAC chặt. Tốt hơn: Sealed Secrets, External Secrets Operator, Vault.

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: web-config }
data:
  NODE_ENV: production
  LOG_LEVEL: info
---
apiVersion: v1
kind: Secret
metadata: { name: web-secret }
type: Opaque
stringData:
  DATABASE_URL: postgresql://...
  JWT_SECRET: super-secret
```

### 4. Liveness vs Readiness probes

| | Liveness | Readiness |
|---|----------|-----------|
| Fail → | Restart container | Remove from Service endpoints (không nhận traffic) |
| Use case | App treo, deadlock | App đang warm-up, đang load cache, đang chờ DB |
| Cẩn thận | Probe quá khắt → restart loop | Probe đúng dependency (DB ping) |

**StartupProbe** (K8s 1.16+): cho app khởi động chậm — disable liveness/readiness đến khi startup pass.

### 5. HPA & Rolling update

#### HPA (Horizontal Pod Autoscaler)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: web-hpa }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: web }
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
    - type: Resource
      resource: { name: memory, target: { type: Utilization, averageUtilization: 80 } }
```

Custom metric (RPS, queue length) → KEDA hoặc Prometheus Adapter.

#### Rolling update strategies

- **RollingUpdate** (default): zero-downtime. `maxSurge` = pod tạo thêm, `maxUnavailable` = pod tối đa unavailable.
- **Recreate**: kill all → create new (downtime, dùng khi 2 version không co-exist).
- **Blue-Green**: deploy parallel, switch traffic.
- **Canary**: route % traffic sang version mới (cần service mesh / Argo Rollouts / Flagger).

### 6. Practice — manifest deploy

```yaml
# k8s/all.yaml
apiVersion: v1
kind: Namespace
metadata: { name: app }
---
apiVersion: v1
kind: ConfigMap
metadata: { name: web-config, namespace: app }
data: { NODE_ENV: production }
---
apiVersion: v1
kind: Secret
metadata: { name: web-secret, namespace: app }
type: Opaque
stringData: { DATABASE_URL: "postgresql://..." }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: web, namespace: app }
spec:
  replicas: 3
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: web
          image: registry/web:1.0.0
          ports: [{ containerPort: 3000 }]
          envFrom:
            - configMapRef: { name: web-config }
            - secretRef: { name: web-secret }
          readinessProbe: { httpGet: { path: /api/ready, port: 3000 }, periodSeconds: 5 }
          livenessProbe:  { httpGet: { path: /api/health, port: 3000 }, periodSeconds: 10 }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits:   { cpu: 500m, memory: 512Mi }
---
apiVersion: v1
kind: Service
metadata: { name: web, namespace: app }
spec:
  selector: { app: web }
  ports: [{ port: 80, targetPort: 3000 }]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: web, namespace: app }
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
```

#### Câu hỏi phỏng vấn

**Q: Liveness probe nên dùng endpoint gì?**
A: Light, không phụ thuộc DB. Chỉ kiểm tra process còn alive (return 200). Readiness mới check dependency (DB, Redis ping). Liveness fail = restart container → check DB sẽ gây restart cascade khi DB down.

**Q: Khác biệt ConfigMap vs Secret?**
A: Cả 2 đều mount env/file. Secret encode base64 (không phải encrypt), được handle riêng (mask trong log, hỗ trợ encryption at rest). Convention: data sensitive → Secret, còn lại → ConfigMap.

---

## NGÀY 16 — CI/CD & GitLab

### 1. GitLab CI fundamentals

`.gitlab-ci.yml` ở root repo. Pipeline = stages → jobs (chạy parallel trong cùng stage).

```yaml
stages: [lint, test, build, security, deploy]

variables:
  NODE_VERSION: '20'
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

cache:
  key: { files: [package-lock.json] }
  paths: [node_modules/, .npm/]

.node_base: &node_base
  image: node:20-alpine
  before_script:
    - npm ci --cache .npm --prefer-offline

lint:
  <<: *node_base
  stage: lint
  script: [npm run lint]

test:
  <<: *node_base
  stage: test
  script: [npm test -- --coverage]
  coverage: '/All files\s*\|\s*([\d.]+)/'
  artifacts:
    reports:
      coverage_report: { coverage_format: cobertura, path: coverage/cobertura-coverage.xml }
      junit: junit.xml
    paths: [coverage/]
    expire_in: 1 week

build:
  stage: build
  image: docker:24
  services: [docker:24-dind]
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build --cache-from $CI_REGISTRY_IMAGE:latest -t $IMAGE -t $CI_REGISTRY_IMAGE:latest .
    - docker push $IMAGE
    - docker push $CI_REGISTRY_IMAGE:latest

sast:
  stage: security
  include: { template: Security/SAST.gitlab-ci.yml }

trivy_scan:
  stage: security
  image: aquasec/trivy:latest
  script:
    - trivy image --severity HIGH,CRITICAL --exit-code 1 $IMAGE

deploy_staging:
  stage: deploy
  image: bitnami/kubectl:latest
  environment: { name: staging, url: https://staging.app.com }
  rules:
    - if: $CI_COMMIT_BRANCH == 'develop'
  script:
    - kubectl config use-context $KUBE_CONTEXT
    - kubectl set image deployment/web web=$IMAGE -n staging
    - kubectl rollout status deployment/web -n staging --timeout=5m

deploy_prod:
  extends: deploy_staging
  environment: { name: production, url: https://app.com }
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
      when: manual
```

#### Key concepts

- **stages**: tuần tự, jobs cùng stage chạy parallel.
- **artifacts**: file pass giữa stage (build output, reports).
- **cache**: tăng tốc job (node_modules), không pass giữa pipeline (artifact mới pass).
- **environments**: track deploy (staging/prod), URL, history rollback.
- **rules / only-except / when**: điều kiện chạy.
- **needs**: DAG pipeline (job chạy ngay khi dependency xong, không cần đợi stage).

### 2. Pipeline pattern: Build → Test → Lint → Security → Deploy

Thứ tự thực tế hay dùng:
1. **Lint** (nhanh, fail sớm).
2. **Unit test** (parallel với lint).
3. **Build** (compile, build image).
4. **Integration test** (chạy với service container).
5. **Security scan** (SAST, DAST, container scan, dependency check).
6. **Deploy staging** (auto).
7. **E2E test trên staging**.
8. **Deploy prod** (manual approval hoặc auto sau gate).

### 3. Trunk-based vs Git Flow

| | Trunk-based | Git Flow |
|---|-------------|----------|
| Branch | Short-lived feature branch + main | main, develop, feature/*, release/*, hotfix/* |
| Merge frequency | Nhiều lần/ngày | Theo release |
| Release cadence | Continuous (multiple/day) | Theo lịch (sprint, monthly) |
| Phù hợp | SaaS, web, CI/CD mạnh | Versioned product, mobile, library |
| Risk | Cần feature flag, test mạnh | Merge conflict, integration hell |

Modern teams → trunk-based + feature flags (LaunchDarkly, GrowthBook).

### 4. SemVer & Conventional Commits

#### Semantic Versioning

```
MAJOR.MINOR.PATCH
  ^     ^     ^
  |     |     └── bug fix, backward compatible
  |     └──────── new feature, backward compatible
  └────────────── breaking change
```

Pre-release: `1.0.0-alpha.1`, `1.0.0-rc.2`. Build metadata: `1.0.0+build.123`.

#### Conventional Commits

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `build`, `ci`.

Breaking change: `feat!:` hoặc footer `BREAKING CHANGE:`.

Tool: `commitlint` + `husky` enforce. `semantic-release` auto bump version + changelog từ commit history.

### 5. Practice — Pipeline NestJS deploy K8s

```yaml
stages: [test, build, deploy]

variables:
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

test:
  image: node:20-alpine
  stage: test
  services:
    - name: postgres:16-alpine
      alias: db
  variables:
    POSTGRES_DB: test
    POSTGRES_USER: test
    POSTGRES_PASSWORD: test
    DATABASE_URL: postgresql://test:test@db:5432/test
  script:
    - npm ci
    - npm run lint
    - npm run test:cov
    - npm run test:e2e

build:
  stage: build
  image: docker:24
  services: [docker:24-dind]
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $IMAGE .
    - docker push $IMAGE
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy:
  stage: deploy
  image: bitnami/kubectl:latest
  environment: { name: production, url: https://api.app.com }
  before_script:
    - echo "$KUBECONFIG_B64" | base64 -d > /tmp/kc
    - export KUBECONFIG=/tmp/kc
  script:
    - kubectl -n prod set image deployment/api api=$IMAGE
    - kubectl -n prod rollout status deployment/api --timeout=5m
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```

---

## NGÀY 17 — Microservices & Kafka

### 1. Monolith vs Microservices — khi nào tách

#### Khi nên monolith (start here)
- Team < 10 dev, sản phẩm chưa ổn định.
- Domain chưa rõ → tách sớm = tách sai.
- Cần velocity, không cần scale độc lập.
- Modular monolith = trung gian tốt (logical boundary nhưng deploy chung).

#### Khi nên microservices
- Team lớn → cần ownership rõ.
- Khác scale profile (search service cần GPU, web không).
- Khác release cadence.
- Khác tech stack hợp lý.
- Compliance / isolation (PCI, data residency).

#### Cost
- Distributed system complexity (network, partial failure, eventual consistency).
- Observability stack bắt buộc.
- Deploy complexity (k8s, service mesh).
- Data consistency (saga, outbox).

### 2. Communication

#### Sync: REST vs gRPC

| | REST | gRPC |
|---|------|------|
| Protocol | HTTP/1.1 + JSON | HTTP/2 + Protobuf |
| Schema | OpenAPI (optional) | .proto (mandatory, type-safe) |
| Browser | Native | Cần grpc-web proxy |
| Performance | Thấp hơn (text, header lớn) | Cao (binary, multiplex, server push) |
| Streaming | SSE / WebSocket riêng | Built-in (4 kiểu) |
| Use case | Public API, BFF | Internal service-to-service |

#### Async: message queue & event-driven

| | Queue (RabbitMQ) | Log (Kafka) |
|---|------------------|-------------|
| Model | Point-to-point, broker giữ msg đến khi ack | Append-only log, consumer pull theo offset |
| Replay | Khó | Native |
| Throughput | Trung bình | Rất cao |
| Use case | Task queue, RPC pattern | Event stream, analytics, integration |

Event-driven: services emit event, không biết ai consume → loose coupling.

### 3. Kafka

#### Core concepts

- **Topic**: category event.
- **Partition**: shard của topic. Ordering chỉ guarantee trong cùng partition. Số partition = đơn vị parallel max cho consumer group.
- **Producer**: gửi msg đến partition (key-based hash → cùng key đi cùng partition).
- **Consumer Group**: nhiều consumer chia partition. 1 partition → 1 consumer trong group tại 1 thời điểm.
- **Offset**: vị trí consumer đang đọc trong partition. Lưu trong topic `__consumer_offsets`.
- **Replication factor**: số copy mỗi partition trên broker khác nhau (RF=3 chịu mất 2 broker với min.insync.replicas=1).

#### Delivery semantics

- **At-most-once**: ack trước process → mất msg khi crash.
- **At-least-once** (default): process trước ack → duplicate khi retry. Idempotent consumer xử lý.
- **Exactly-once**: transactional producer + `read_committed` consumer + idempotent producer. Trade perf.

#### Khi nào Kafka vs RabbitMQ
- Kafka: high throughput, replay, multiple consumer cùng đọc, event sourcing.
- RabbitMQ: routing phức tạp, low latency task, RPC.

### 4. Patterns

#### Saga

Long-running transaction qua nhiều service, không có distributed transaction.
- **Choreography**: mỗi service emit event, service khác react. Loose, khó debug.
- **Orchestration**: 1 orchestrator gọi từng service. Rõ, dễ trace, nhưng coupling.

Compensating action khi 1 step fail (cancel order, refund).

#### CQRS (Command Query Responsibility Segregation)

Tách write model (command) khỏi read model (query). Read model có thể denormalize, dùng store khác (Elasticsearch).

#### Event Sourcing

State = chuỗi event. Không lưu state hiện tại, lưu event log → derive state. Replay được, audit native, nhưng phức tạp.

#### Outbox pattern

Vấn đề: app cần update DB + publish event → 2 system, không atomic.

Giải:
1. Trong transaction DB, ghi business data + ghi row vào `outbox` table.
2. Process riêng (Debezium CDC hoặc poll) đọc `outbox` → publish Kafka → mark sent.

Đảm bảo at-least-once + atomic với DB.

### 5. Service discovery, circuit breaker, retry

#### Service discovery
- **Client-side**: client query registry (Consul, Eureka) → load balance.
- **Server-side**: LB query registry (k8s Service + kube-dns).

K8s built-in: Service + DNS (`web-svc.app.svc.cluster.local`).

#### Circuit breaker (Hystrix/Resilience4j pattern)

3 state:
- **Closed**: request đi qua, đếm failure.
- **Open**: failure > threshold → reject ngay (fail fast), không gọi downstream.
- **Half-open**: sau timeout, cho 1 request thử. Pass → Closed, fail → Open.

Chống cascading failure.

#### Retry với exponential backoff + jitter

```ts
async function retry<T>(fn: () => Promise<T>, max = 5): Promise<T> {
  for (let i = 0; i < max; i++) {
    try { return await fn(); }
    catch (e) {
      if (i === max - 1) throw e;
      const base = Math.min(1000 * 2 ** i, 30_000);
      const jitter = Math.random() * base;
      await new Promise(r => setTimeout(r, base + jitter));
    }
  }
  throw new Error('unreachable');
}
```

Jitter chống thundering herd (all client retry cùng lúc).

### 6. Distributed tracing — OpenTelemetry / Jaeger

3 trụ observability:
- **Logs**: discrete event.
- **Metrics**: time-series số (RED: Rate, Errors, Duration; USE: Util, Sat, Errors).
- **Traces**: 1 request đi qua N service.

**Trace** = root span + child spans. Mỗi span: name, start, duration, attributes, parent. Propagate qua `traceparent` header (W3C).

OpenTelemetry = vendor-neutral SDK + OTLP protocol. Backend: Jaeger, Tempo, Datadog, New Relic.

```ts
import { trace } from '@opentelemetry/api';
const tracer = trace.getTracer('my-app');
await tracer.startActiveSpan('process-order', async (span) => {
  span.setAttribute('order.id', orderId);
  try {
    await doWork();
  } catch (e) {
    span.recordException(e);
    span.setStatus({ code: 2 }); // ERROR
    throw e;
  } finally {
    span.end();
  }
});
```

---

## NGÀY 18-19 — System Design Practice

### Framework trả lời (7 bước, ~45 phút)

1. **Requirement clarification** (~5 phút)
   - Functional: feature nào in/out scope?
   - Non-functional: latency, throughput, availability (SLA), consistency, durability.
   - Ai dùng, scale ban đầu vs target.

2. **Capacity estimation** (~5 phút)
   - DAU/MAU, QPS read/write (peak vs avg), data size/day, bandwidth.
   - Lưu trữ 5 năm: dung lượng tổng.
   - Read:write ratio.

3. **API design** (~5 phút)
   - REST/gRPC, endpoint chính, request/response shape.

4. **Data model** (~5 phút)
   - Table chính + relationship, choice SQL/NoSQL + lý do.

5. **High-level architecture** (~10 phút)
   - Vẽ box: client → LB → API gateway → service → DB/cache/queue/CDN.

6. **Deep-dive 1-2 component** (~10 phút)
   - Interviewer chọn hoặc bạn chọn. Tập trung: algorithm, data structure, trade-off.

7. **Scale & bottleneck** (~5 phút)
   - Bottleneck ở đâu? Sharding, caching, replication, CDN, async.
   - Fault tolerance, monitoring.

---

### Bài 1: URL Shortener (bit.ly)

#### Requirement
- POST long URL → short URL.
- GET short → redirect 301/302.
- Custom alias, expiration, analytics (click count).
- 100M URL/day, 10:1 read:write → 10K writes/s, 100K reads/s.

#### Capacity
- 100M * 365 * 5 = 182B URL trong 5 năm.
- Avg URL ~100 bytes → 18TB.
- Short code 7 ký tự base62 → 62^7 = 3.5 trillion combos.

#### API
```
POST /api/shorten      { url, alias?, ttl? } → { shortUrl }
GET  /:code            → 302 → originalUrl
GET  /api/stats/:code  → { clicks, ... }
```

#### Data model

```sql
CREATE TABLE urls (
  code VARCHAR(10) PRIMARY KEY,
  original_url TEXT NOT NULL,
  user_id UUID,
  created_at TIMESTAMPTZ DEFAULT now(),
  expires_at TIMESTAMPTZ
);
CREATE INDEX idx_user ON urls(user_id);
```

#### Architecture

```
Client → CDN → LB → API Gateway → URL Service → (Cache: Redis) → DB (Postgres / KV)
                                              ↓
                                       Click Analytics → Kafka → ClickHouse
```

#### Deep-dive: code generation

3 cách:

1. **Counter + base62**: dùng distributed counter (Snowflake, ZooKeeper), encode base62. Vấn đề: lộ thứ tự (security/business).
2. **Random + collision check**: sinh 7 ký tự random → check DB tồn tại → retry. Cost: extra read.
3. **Pre-generated pool**: pre-gen 1B code, lưu queue. Worker lấy ra dùng. Nhanh nhất, dễ scale.

Chọn (3) cho production scale.

#### Scale
- DB: KV store (Cassandra, DynamoDB) horizontal scale tốt hơn Postgres cho 100K QPS read.
- Cache LRU hot URL (80/20 rule) → giảm 90% DB read.
- CDN edge cache cho code phổ biến (TTL ngắn).
- Click analytics async qua Kafka, tránh block redirect.

---

### Bài 2: Rate Limiter as a Service

#### Requirement
- Limit per user / IP / API key.
- Distributed (nhiều API server).
- Policy: 100 req/min, hoặc 10 req/s burst.
- Response: 429 + `Retry-After`, `X-RateLimit-*` headers.
- Latency < 10ms.

#### Algorithm
- Token bucket (smooth burst).
- Sliding window log (accurate, expensive).
- Sliding window counter (balance).
- Fixed window (đơn giản, burst at boundary).

Chọn **sliding window counter** cho accuracy + memory hợp lý.

#### Architecture

```
Client → API Gateway → Rate Limiter Service ─→ Redis (counter)
                              │
                              ├── allow → Backend
                              └── deny → 429
```

Hoặc embed lib trong app, gọi Redis trực tiếp (đỡ 1 hop).

#### Data
```
KEY: rl:{userId}:{window}
VALUE: counter (INCR)
TTL: window size
```

Sliding window: keep 2 fixed window, nội suy:
```
count ≈ prevWindow * (1 - elapsed/window) + currWindow
```

#### Lua atomic
```lua
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

local current_window = math.floor(now / window)
local prev_window = current_window - 1
local elapsed = (now % window) / window

local curr = tonumber(redis.call('GET', key .. ':' .. current_window) or 0)
local prev = tonumber(redis.call('GET', key .. ':' .. prev_window) or 0)
local count = prev * (1 - elapsed) + curr

if count >= limit then return {0, count} end

redis.call('INCR', key .. ':' .. current_window)
redis.call('EXPIRE', key .. ':' .. current_window, window * 2)
return {1, count + 1}
```

#### Scale
- Redis cluster sharded theo userId.
- Local cache (LRU) cho user hot, eventual sync.
- Fallback: nếu Redis down → fail-open (allow) hay fail-closed (deny)? Tuỳ business.

---

### Bài 3: News Feed / Timeline

#### Requirement
- User follow user khác. Post text/image. Xem timeline (post của người follow, mới nhất).
- 1B user, 200M DAU. Avg follow 200. Post 50M/day, view 5B/day.
- Latency timeline < 500ms.

#### Approaches: Fan-out

**Fan-out on Write (push)**
- Khi A post → ghi vào feed của tất cả follower.
- Read nhanh (chỉ đọc feed sẵn).
- Write chậm + amplify (celeb 10M follower → 10M writes).

**Fan-out on Read (pull)**
- Khi user load feed → query post của tất cả người follow + merge.
- Write rẻ.
- Read chậm + scan nhiều.

**Hybrid (Facebook)**
- Push cho user thường.
- Pull cho celeb (follower > threshold) → merge lúc read.

#### Architecture

```
Post Service → Kafka (post.created) → Fan-out Worker → Feed Cache (Redis)
                                                     ↘ Feed Store (Cassandra)

Timeline Read → Feed Cache (recent 100) → fallback Feed Store
              ↘ merge celeb posts (pull)
```

#### Data model

Cassandra phù hợp: timeline = wide row, partition key = userId, clustering = timestamp desc.

```
CREATE TABLE feed (
  user_id UUID,
  post_id TIMEUUID,
  author_id UUID,
  PRIMARY KEY (user_id, post_id)
) WITH CLUSTERING ORDER BY (post_id DESC);
```

#### Scale
- Cache hot feed (Redis), TTL 1 ngày, evict cold.
- CDN cho media.
- Ranking (chronological vs algorithmic) — ML service rerank top 100.
- Push notification qua FCM/APNs.

---

### Bài 4: Chat Realtime (WhatsApp lite)

#### Requirement
- 1:1 + group chat, real-time delivery.
- Read receipt, typing indicator.
- Online presence.
- Message ordering trong conversation.
- Offline → push notification.
- 500M user, 100M concurrent.

#### Protocol
- WebSocket (bidirectional, low overhead) — chính.
- HTTP fallback (long polling) cho client cũ.
- MQTT cũng option (mobile, battery efficient).

#### Architecture

```
Client ⇄ WebSocket Gateway (sticky session)
              │
              ├─ Presence Service (Redis: user_id → server_id, TTL heartbeat)
              ├─ Message Service → Kafka (msg.sent) → Storage (Cassandra)
              │                                    → Recipient's WS Gateway → push to client
              └─ Push Notification (offline) → FCM/APNs
```

#### Message ordering

- Per-conversation order quan trọng, per-user không.
- Partition Kafka theo `conversation_id` → ordering trong partition.
- Server-side timestamp (Lamport / hybrid logical clock cho group multi-region).
- Client gửi `client_msg_id` để idempotent + ack.

#### Data model (Cassandra)

```
CREATE TABLE messages (
  conversation_id UUID,
  message_id TIMEUUID,
  sender_id UUID,
  body TEXT,
  PRIMARY KEY (conversation_id, message_id)
) WITH CLUSTERING ORDER BY (message_id ASC);
```

#### Scale
- WebSocket server stateful → sticky LB (consistent hash trên userId).
- Cross-server delivery: Pub/Sub (Redis) hoặc Kafka.
- 100M concurrent / 100K conn/server → 1000 server.
- Group chat lớn → fan-out async qua Kafka.

#### Câu hỏi sâu
**Q: Đảm bảo at-least-once delivery?**
A: Client gửi → server ACK sau khi persist. Client retry nếu không ACK trong T. Server idempotent qua `client_msg_id`. Recipient ACK đã nhận → server đánh dấu delivered.

---

### Bài 5: File Upload Service (chunked + S3 presigned)

#### Requirement
- Upload file đến 5GB.
- Resume khi mất kết nối.
- Concurrent upload nhiều file.
- Virus scan, dedupe.
- 100K upload/day, avg 50MB.

#### Approach

**Presigned URL (recommended)**
- Client → Backend xin presigned URL (S3 SDK sign với credential ngắn hạn).
- Client upload thẳng S3 → giảm tải backend băng thông.
- Backend chỉ track metadata.

**Chunked / Multipart upload (S3 native)**
1. `CreateMultipartUpload` → uploadId.
2. Upload từng part (5MB-5GB) song song, mỗi part presigned URL.
3. `CompleteMultipartUpload` với list ETag.

Resume: client lưu uploadId + part đã xong, gọi `ListParts` để biết còn thiếu.

#### Architecture

```
Client → API (initiate) → return uploadId + presigned URLs (per part)
Client → S3 directly (PUT parts)
Client → API (complete) → S3 CompleteMultipartUpload → emit event Kafka
                                                    ↓
                          ┌─────────────────────────┼──────────┐
                       Virus Scan          Thumbnail Gen   Dedupe (hash)
                          │
                       Metadata DB (Postgres)
```

#### Data

```sql
CREATE TABLE files (
  id UUID PRIMARY KEY,
  user_id UUID,
  s3_key TEXT NOT NULL,
  size_bytes BIGINT,
  content_hash CHAR(64),       -- SHA-256 dedupe
  mime_type TEXT,
  status TEXT,                  -- uploading | scanning | ready | rejected
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_hash ON files(content_hash);
```

#### Scale
- S3 horizontal scale tự nhiên, không cần lo.
- CDN (CloudFront) cho download.
- Virus scan async (queue) — file `status=scanning` không truy cập được public.
- Dedup: client hash file → check exists → server trả existing s3_key, skip upload.

---

## NGÀY 20 — Behavioral & Viettel Context

### 1. STAR framework

**S**ituation — bối cảnh. **T**ask — nhiệm vụ. **A**ction — bạn làm gì cụ thể. **R**esult — kết quả + số liệu.

### 2. Câu hỏi thường gặp + template

#### Q1: Bug khó nhất từng debug

**Template:**
- S: Production prod báo lỗi X, ảnh hưởng Y user, không reproduce được local.
- T: Mình lead debug + fix trong N giờ.
- A:
  - Bước 1: collect log/metric → khoanh vùng service Z.
  - Bước 2: enable tracing chi tiết, repro qua synthetic test.
  - Bước 3: phát hiện race condition trong code A do `…`.
  - Bước 4: viết test reproduce, fix bằng cách `…`, deploy hotfix.
- R: Fix trong M giờ, MTTR giảm K%, viết postmortem + thêm alert tránh tái diễn.

**Tip:** câu chuyện cần có root cause cụ thể (race, memory leak, race condition cache, off-by-one). Tránh "rebuild lại thì hết".

#### Q2: Conflict trong team

**Template:**
- S: Tech lead A đề xuất dùng tech X, mình thấy không phù hợp vì Y.
- T: Cần align để kịp deadline.
- A:
  - Lắng nghe góc nhìn A trước, hiểu motivation.
  - Đưa data: benchmark, case study, cost estimation.
  - Đề xuất POC 1 tuần so sánh.
  - Cùng quyết định dựa trên kết quả POC, không cá nhân.
- R: Team chọn approach Z (có thể không phải của mình), nhưng quyết định dựa trên data → trust tăng.

**Tip:** không "win". Focus vào process + outcome cho team.

#### Q3: Optimize performance — số liệu cụ thể

**Template:**
- S: API endpoint X latency p99 = 3s, user complain.
- T: Đưa về < 500ms.
- A:
  - Profile: New Relic chỉ ra 80% time ở DB query.
  - `EXPLAIN ANALYZE`: full scan trên bảng 50M row, thiếu composite index.
  - Add index `(user_id, created_at DESC)` → query 2s → 50ms.
  - Còn N+1 trong serialization → dùng eager load → giảm thêm 200ms.
  - Cache layer Redis cho query phổ biến (TTL 60s) → cache hit 70%.
- R: p99 từ 3000ms → 180ms (giảm 94%), DB CPU từ 80% → 30%, cost DB instance downgrade tiết kiệm $X/tháng.

**Tip:** số phải cụ thể (% hoặc ms tuyệt đối), nêu cả cost saved nếu có.

#### Q4: Tại sao chọn Viettel AI?

**Research Viettel:**
- **VTCC (Viettel Cyberspace Center)**: tập đoàn con về AI, big data, cyber security.
- Sản phẩm: **Viettel Money** (e-wallet), **Viettel Cloud**, **Viettel AI** (NLP tiếng Việt, ViGPT, computer vision), **Viettel Cyber Security**.
- Hệ sinh thái khổng lồ: 100M+ user (cả Việt Nam + Africa + Lào + Campuchia + Myanmar + Haiti…).
- Đầu tư mạnh AI tiếng Việt: ViGPT, ViBERT, đối trọng với VinAI.

**Template trả lời:**
> "Mình chọn Viettel AI vì 3 lý do: (1) Quy mô user 100M+ → bài toán scale thực, không phải toy problem; (2) AI tiếng Việt còn nhiều dư địa, ViGPT/ViBERT là hướng mình muốn đóng góp, đặc biệt mảng product engineering (build platform serving model); (3) Hệ sinh thái Viettel (Money, Cloud) cho phép apply AI vào product có ảnh hưởng thật, không chỉ research paper."

Tuỳ chỉnh theo background cá nhân + role cụ thể.

#### Q5: Câu hỏi ngược cho interviewer

Chuẩn bị 5 câu, hỏi 2-3:

1. "Team hiện tại đang đối mặt với technical challenge lớn nhất là gì?"
2. "Quy trình review code + deploy ở Viettel AI thế nào — có CI/CD pipeline + staging environment không?"
3. "Lộ trình phát triển 6-12 tháng đầu cho vai trò này anh/chị hình dung ra sao?"
4. "Team có time cho R&D / explore tech mới không, hay 100% delivery feature?"
5. "Anh/chị thấy điểm gì khiến team Viettel AI khác với các team AI khác mình từng tiếp xúc?"

**Tránh**: hỏi lương/benefit ở vòng kỹ thuật, hỏi info đã có trên JD.

---

## NGÀY 21 — Mock Interview tổng

### 1. Tự quay video — 10 câu hỏi mẫu

Frontend / React / Next:
1. Giải thích React reconciliation + vai trò Fiber.
2. Khi nào không nên dùng `useMemo`?
3. Liệt kê 4 caching layer của Next.js 14+ và cách invalidate.
4. RSC khác Client Component về capability + bundle?

Backend / NestJS / DB:
5. NestJS pipeline: Pipe/Guard/Interceptor/Filter thứ tự + use case.
6. Implement rate limiter sliding window log bằng Redis.
7. EXPLAIN ANALYZE output: cách đọc, khi nào cần thêm index?
8. JWT refresh rotation + reuse detection viết flow.

System design / DevOps:
9. Design URL shortener trong 30 phút.
10. K8s liveness vs readiness, vì sao tách?

### 2. LeetCode medium under timer

Khuyến nghị 2 bài:
- **Two pointers / sliding window**: "Longest Substring Without Repeating Characters" (LC 3), "Minimum Window Substring" (LC 76).
- **BFS/DFS graph**: "Course Schedule" (LC 207), "Number of Islands" (LC 200).

Yêu cầu: code sạch + giải thích Big-O + edge case (empty, single elem, all same).

### 3. Review yếu điểm

Checklist tự đánh giá thang 1-5 cho mỗi mục:

| Mục | Tự chấm | Action nếu < 4 |
|-----|---------|----------------|
| JS event loop | _ | Đọc lại Jake Archibald talk |
| React internals (Fiber) | _ | React docs + Lin Clark talk |
| Next.js caching | _ | Next docs Data Fetching section |
| NestJS DI scope | _ | NestJS docs + viết app demo |
| PostgreSQL index | _ | Use The Index Luke (free book) |
| Redis pattern | _ | Redis Labs tutorial |
| Auth flows | _ | OAuth2 simplified diagram |
| K8s probes | _ | kubernetes.io concepts |
| System design | _ | "System Design Interview" Alex Xu |

---

## CHECKLIST TỔNG CUỐI 3 TUẦN

### Knowledge
- [ ] Tự giải thích được mọi mục trong checklist tuần 1 + 2 + 3 không cần nhìn note.
- [ ] Code 4 bài practice (debounce/throttle/deepClone/Promise.all) không nhìn.
- [ ] Vẽ được architecture 5 bài system design.

### Practical
- [ ] Có repo demo: Next.js mini-blog (tuần 1).
- [ ] Có repo demo: NestJS CRUD + JWT (tuần 2).
- [ ] Có Dockerfile + K8s manifest deploy được local (kind/minikube).
- [ ] Có pipeline GitLab CI viết xong.

### Interview prep
- [ ] 3 câu chuyện STAR đã viết (bug, conflict, optimize).
- [ ] Research xong Viettel AI + viết được lý do chọn.
- [ ] 5 câu hỏi ngược chuẩn bị sẵn.
- [ ] Mock interview 1-2 lần (Pramp, bạn, hoặc tự quay).

---

## TÀI LIỆU THAM KHẢO

- Docker best practices: https://docs.docker.com/develop/develop-images/dockerfile_best-practices/
- Kubernetes docs: https://kubernetes.io/docs/concepts/
- GitLab CI: https://docs.gitlab.com/ee/ci/
- Conventional Commits: https://www.conventionalcommits.org/
- Kafka docs: https://kafka.apache.org/documentation/
- "Designing Data-Intensive Applications" — Martin Kleppmann (must-read).
- "System Design Interview" Vol 1+2 — Alex Xu.
- ByteByteGo YouTube channel.
- OpenTelemetry: https://opentelemetry.io/docs/
- Viettel AI: https://viettelai.vn (research sản phẩm thực tế).
- VTCC: https://vtcc.vn
