# TUẦN 1 — Frontend & Fundamentals (Ôn tập chi tiết)

> Tài liệu ôn tập đi kèm `Ke_hoach_on_tap_Fullstack_Viettel_AI.md`. Mỗi mục có: **khái niệm cốt lõi**, **câu hỏi phỏng vấn thường gặp + câu trả lời mẫu**, **code minh hoạ**, **bẫy phỏng vấn**.

---

## NGÀY 1-2 — JavaScript & TypeScript Deep

### 1. Event loop, microtask vs macrotask, promise scheduling

#### Khái niệm

JavaScript là **single-threaded**, nhưng có thể xử lý bất đồng bộ nhờ **Event Loop** kết hợp với:
- **Call Stack**: nơi function được push/pop để thực thi đồng bộ.
- **Web APIs / Node APIs**: xử lý các tác vụ async (setTimeout, fetch, fs.readFile…).
- **Task Queue (Macrotask Queue)**: chứa `setTimeout`, `setInterval`, `setImmediate` (Node), I/O, UI rendering, MessageChannel.
- **Microtask Queue**: chứa `Promise.then/catch/finally`, `queueMicrotask`, `MutationObserver`, `process.nextTick` (Node — ưu tiên cao hơn cả microtask thường).

**Quy tắc thực thi:**
1. Lấy 1 task từ macrotask queue → chạy đến khi call stack rỗng.
2. **Drain toàn bộ microtask queue** trước khi lấy macrotask tiếp theo.
3. Render (nếu là trình duyệt).
4. Lặp lại.

→ Microtask **luôn ưu tiên** hơn macrotask.

#### Code minh hoạ

```js
console.log('1'); // sync

setTimeout(() => console.log('2'), 0); // macrotask

Promise.resolve().then(() => console.log('3')); // microtask

queueMicrotask(() => console.log('4')); // microtask

console.log('5'); // sync

// Output: 1, 5, 3, 4, 2
```

**Bài tập kinh điển — đoán output:**

```js
async function foo() {
  console.log('A');
  await bar();
  console.log('B');
}
async function bar() {
  console.log('C');
}
console.log('D');
foo();
console.log('E');

// Output: D, A, C, E, B
// Lý do: await tạm dừng foo, mọi thứ sau await trở thành microtask.
```

#### Câu hỏi phỏng vấn

**Q: Sự khác biệt giữa microtask và macrotask?**
A: Microtask (Promise, queueMicrotask, MutationObserver) được drain hết sau mỗi macrotask; macrotask (setTimeout, I/O, setImmediate) chỉ chạy 1 cái mỗi vòng loop. Microtask ưu tiên cao hơn nhưng có thể gây starvation cho macrotask nếu lặp vô hạn.

**Q: `process.nextTick` khác `setImmediate` ra sao trong Node.js?**
A: `process.nextTick` chạy ngay sau operation hiện tại, **trước cả microtask Promise**. `setImmediate` chạy ở phase "check" của event loop, sau I/O. Lạm dụng `nextTick` có thể block I/O.

**Q: Tại sao `setTimeout(fn, 0)` không thực sự là 0ms?**
A: HTML spec ấn định mức tối thiểu 4ms (sau 5 nested timers). Engine có thể clamp tuỳ ngữ cảnh. Ngoài ra phải chờ call stack rỗng + microtask drain xong.

---

### 2. Closures, scope, `this` binding, prototype chain

#### Closures

Closure = function nhớ được scope nơi nó được **định nghĩa** (lexical scope), không phải nơi gọi.

```js
function counter() {
  let count = 0;
  return () => ++count;
}
const c = counter();
c(); // 1
c(); // 2
// 'count' vẫn tồn tại nhờ closure.
```

**Bẫy kinh điển:**

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// Output: 3, 3, 3 — var hoisted, share cùng biến.

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// Output: 0, 1, 2 — let tạo block scope mới mỗi vòng.
```

#### Scope

- **Global scope**: window/global.
- **Function scope**: `var` (function-scoped), `function`.
- **Block scope**: `let`, `const` (ES6+).
- **Lexical scope**: scope dựa trên vị trí code, không phải call site.

#### `this` binding — 4 quy tắc theo thứ tự ưu tiên

1. **`new` binding**: `new Foo()` → `this` = object mới.
2. **Explicit binding**: `.call(obj)`, `.apply(obj)`, `.bind(obj)`.
3. **Implicit binding**: `obj.method()` → `this` = `obj`.
4. **Default binding**: `func()` → `this` = `undefined` (strict) hoặc `globalThis`.

**Arrow function** không có `this` riêng, kế thừa từ lexical scope.

```js
const obj = {
  name: 'A',
  regular: function () { return this.name; },
  arrow: () => this?.name,
};
obj.regular(); // 'A'
obj.arrow();   // undefined (this từ scope ngoài)
```

#### Prototype chain

Mỗi object có `[[Prototype]]` (`__proto__`) trỏ đến object cha. Truy cập property → engine duyệt chuỗi prototype cho đến khi gặp hoặc đến `null`.

```js
function Animal(name) { this.name = name; }
Animal.prototype.speak = function () { return `${this.name} speaks`; };

const dog = new Animal('Rex');
dog.speak(); // 'Rex speaks'
// dog → Animal.prototype → Object.prototype → null
```

**`class` ES6 chỉ là syntactic sugar** trên prototype.

#### Câu hỏi phỏng vấn

**Q: Khác nhau giữa `__proto__` và `prototype`?**
A: `prototype` là property của **constructor function**, dùng để gán methods cho instance. `__proto__` là property của **instance**, trỏ đến `Constructor.prototype`. `instance.__proto__ === Constructor.prototype`.

**Q: Vì sao arrow function không dùng được làm method?**
A: Arrow không có `this` riêng → `this` lấy từ enclosing scope (thường là global/module), không phải object chứa nó.

---

### 3. TypeScript: generics, utility types, discriminated unions, `as const`

#### Generics

```ts
function identity<T>(value: T): T { return value; }
identity<string>('hi'); // T = string

function pluck<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
pluck({ a: 1, b: 'x' }, 'b'); // type: string
```

#### Utility types (phải nhớ)

| Type | Mục đích | Ví dụ |
|------|----------|-------|
| `Partial<T>` | Toàn bộ field optional | `Partial<User>` → `{ id?: number; name?: string }` |
| `Required<T>` | Toàn bộ field required | Ngược của Partial |
| `Pick<T, K>` | Chọn 1 số field | `Pick<User, 'id' \| 'name'>` |
| `Omit<T, K>` | Bỏ 1 số field | `Omit<User, 'password'>` |
| `Record<K, V>` | Object map | `Record<string, number>` |
| `ReturnType<F>` | Lấy return type | `ReturnType<typeof fn>` |
| `Parameters<F>` | Lấy tuple params | `Parameters<typeof fn>` |
| `Readonly<T>` | Immutable | `Readonly<User>` |
| `Awaited<T>` | Unwrap Promise | `Awaited<Promise<string>>` → `string` |

#### Discriminated Unions

```ts
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'square'; side: number };

function area(s: Shape) {
  switch (s.kind) {
    case 'circle': return Math.PI * s.radius ** 2;
    case 'square': return s.side ** 2;
    default:
      const _exhaustive: never = s; // ép exhaustive check
      return _exhaustive;
  }
}
```

#### `as const`

Biến literal thành readonly + literal type.

```ts
const colors = ['red', 'green'] as const;
// type: readonly ['red', 'green']  (không phải string[])

const config = { mode: 'dev' } as const;
// config.mode: 'dev'  (không phải string)
```

Hữu dụng khi tạo enum-like, action types Redux.

#### Câu hỏi phỏng vấn

**Q: Khác nhau `interface` và `type`?**
A: `interface` có thể **declaration merging** (khai báo nhiều lần cùng tên → gộp lại), thường dùng cho object/class shape. `type` linh hoạt hơn: union, intersection, tuple, mapped types, conditional types. Convention: dùng `interface` cho public API, `type` cho union/computed.

**Q: `unknown` vs `any`?**
A: `unknown` an toàn type-check: phải narrow trước khi dùng. `any` tắt hoàn toàn type-check → nên tránh.

---

### 4. Practice — implement từ scratch

#### debounce

```ts
function debounce<T extends (...args: any[]) => void>(fn: T, delay: number) {
  let timer: ReturnType<typeof setTimeout> | null = null;
  return function (this: unknown, ...args: Parameters<T>) {
    if (timer) clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
```

**Use case:** search input, resize handler.

#### throttle

```ts
function throttle<T extends (...args: any[]) => void>(fn: T, limit: number) {
  let lastCall = 0;
  let timer: ReturnType<typeof setTimeout> | null = null;
  return function (this: unknown, ...args: Parameters<T>) {
    const now = Date.now();
    const remaining = limit - (now - lastCall);
    if (remaining <= 0) {
      lastCall = now;
      fn.apply(this, args);
    } else if (!timer) {
      timer = setTimeout(() => {
        lastCall = Date.now();
        timer = null;
        fn.apply(this, args);
      }, remaining);
    }
  };
}
```

**Use case:** scroll, mousemove. Khác debounce: throttle đảm bảo gọi đều đặn, debounce chỉ gọi sau khi ngưng.

#### deepClone

```ts
function deepClone<T>(value: T, seen = new WeakMap()): T {
  if (value === null || typeof value !== 'object') return value;
  if (value instanceof Date) return new Date(value) as unknown as T;
  if (value instanceof RegExp) return new RegExp(value) as unknown as T;
  if (seen.has(value as object)) return seen.get(value as object);

  const clone: any = Array.isArray(value) ? [] : {};
  seen.set(value as object, clone);

  for (const key of Reflect.ownKeys(value as object)) {
    clone[key] = deepClone((value as any)[key], seen);
  }
  return clone;
}
```

**Lưu ý phỏng vấn:** xử lý circular reference (WeakMap), Date, RegExp, Symbol keys, Map/Set. Nếu được phép → `structuredClone(value)` (built-in từ Node 17+/modern browser).

#### Promise.all

```ts
function promiseAll<T>(promises: Iterable<Promise<T>>): Promise<T[]> {
  return new Promise((resolve, reject) => {
    const arr = [...promises];
    const result: T[] = new Array(arr.length);
    let done = 0;
    if (arr.length === 0) return resolve([]);
    arr.forEach((p, i) => {
      Promise.resolve(p).then(
        (val) => {
          result[i] = val;
          if (++done === arr.length) resolve(result);
        },
        reject // fail-fast
      );
    });
  });
}
```

**Variants nên biết:**
- `Promise.allSettled` — không fail-fast, trả `{status, value/reason}[]`.
- `Promise.race` — resolve/reject ngay khi có 1 settle đầu tiên.
- `Promise.any` — resolve khi có 1 fulfilled, reject khi tất cả rejected.

---

## NGÀY 3-4 — React Deep

### 1. Hooks

#### `useEffect`

- Chạy **sau commit phase** (sau khi DOM update).
- Dependency array:
  - Không truyền → chạy mỗi render.
  - `[]` → chạy 1 lần khi mount (cleanup khi unmount).
  - `[a, b]` → chạy khi a hoặc b thay đổi (reference equality).
- **Cleanup function** chạy trước effect tiếp theo + khi unmount.

```tsx
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id); // cleanup
}, []);
```

**Bẫy phỏng vấn:**
- Dùng object/array làm dependency → mỗi render là reference mới → infinite loop. Dùng `useMemo` hoặc primitive.
- Strict Mode (dev): effect chạy 2 lần → bắt buộc viết cleanup đúng.
- Race condition khi fetch:

```tsx
useEffect(() => {
  let cancelled = false;
  fetch(url).then(r => r.json()).then(data => {
    if (!cancelled) setData(data);
  });
  return () => { cancelled = true; };
}, [url]);
```

#### `useMemo` / `useCallback` — khi nào KHÔNG nên dùng

- **Không nên** dùng cho mọi giá trị: bản thân nó cũng có cost (so sánh deps, lưu cache).
- Chỉ dùng khi:
  - Tính toán **thực sự nặng** (lọc/sort list lớn).
  - Truyền xuống component đã `memo`/`PureComponent` và cần stable reference.
  - Là dependency của hook khác.
- Tránh "premature optimization": với primitive/computation nhẹ → bỏ qua.
- React 19 + React Compiler sẽ auto-memo → tương lai có thể bỏ tay luôn.

#### `useRef`

- Lưu giá trị mutable không gây re-render.
- Truy cập DOM node: `<input ref={inputRef} />`.
- Lưu giá trị "previous": `const prevRef = useRef<T>(); useEffect(() => { prevRef.current = value; });`.

#### `useReducer`

- Phù hợp khi state phức tạp (nhiều field liên quan), logic chuyển trạng thái rõ ràng.
- Pattern Redux thu nhỏ.

```tsx
type Action = { type: 'inc' } | { type: 'dec' } | { type: 'set'; payload: number };
function reducer(state: number, action: Action) {
  switch (action.type) {
    case 'inc': return state + 1;
    case 'dec': return state - 1;
    case 'set': return action.payload;
  }
}
const [count, dispatch] = useReducer(reducer, 0);
```

#### Custom hooks — quy tắc

- Tên bắt đầu bằng `use`.
- Đóng gói logic stateful tái sử dụng.
- Không gọi hook trong điều kiện/loop.

```ts
function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [error, setError] = useState<Error | null>(null);
  const [loading, setLoading] = useState(true);
  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    fetch(url)
      .then(r => { if (!r.ok) throw new Error(r.statusText); return r.json(); })
      .then(d => { if (!cancelled) setData(d); })
      .catch(e => { if (!cancelled) setError(e); })
      .finally(() => { if (!cancelled) setLoading(false); });
    return () => { cancelled = true; };
  }, [url]);
  return { data, error, loading };
}
```

---

### 2. Reconciliation, Virtual DOM, Keys, Fiber

#### Virtual DOM

- VDOM là object JS mô tả UI. React diff VDOM cũ vs mới → patch DOM thật ở chỗ cần thiết.
- Lý do: thao tác DOM trực tiếp đắt; batching + diffing giảm số lần touch DOM.

#### Reconciliation — Heuristics

1. **Khác type** (`<div>` → `<span>`) → unmount & mount lại toàn bộ subtree.
2. **Cùng type** → giữ instance, update props.
3. **List** → dùng `key` để match element. Không có `key` → index → re-render sai khi reorder/insert.

```tsx
{items.map(it => <Row key={it.id} {...it} />)} // tốt
{items.map((it, i) => <Row key={i} {...it} />)} // dở khi list thay đổi thứ tự
```

#### Fiber (khái niệm)

- Fiber là **đơn vị công việc** trong reconciler mới (React 16+).
- Cho phép **interruptible rendering**: chia render thành nhiều chunk, có thể pause/resume/abort → Concurrent Mode, Suspense, transitions.
- 2 phase: **render phase** (pure, có thể abort) + **commit phase** (apply DOM, sync, không abort).

#### Câu hỏi phỏng vấn

**Q: Key nên là gì? Vì sao không dùng index?**
A: Key nên là **unique stable identifier** (id từ data). Index không ổn định khi insert/remove/reorder → React tưởng "phần tử ở vị trí i đã thay đổi" → re-render sai, state component bị gán nhầm.

---

### 3. Context vs State Management

#### Context

- Truyền data xuyên component tree, tránh prop drilling.
- **Hạn chế**: mọi consumer re-render khi context value đổi. Chia nhỏ context theo domain hoặc dùng selector lib.
- Phù hợp: theme, locale, auth user. Không phù hợp: state thay đổi liên tục (form, real-time).

#### So sánh state management

| Lib | Mental model | Bundle | Khi nào dùng |
|-----|-------------|--------|--------------|
| **Redux Toolkit** | Single store, reducer, action, middleware | Lớn hơn | App lớn, cần devtools, time-travel, middleware (thunk/saga) |
| **Zustand** | Hook + store đơn giản, no boilerplate | Nhỏ | App nhỏ-vừa, muốn nhanh gọn |
| **Jotai** | Atom-based (như Recoil), bottom-up | Nhỏ | Cần fine-grained reactivity, derived state |
| **Context + useReducer** | Built-in | 0 | Đơn giản, ít cập nhật |
| **TanStack Query** | Server-state cache | Vừa | Quản lý data fetch + cache + revalidate (KHÔNG phải client state) |

**Note quan trọng:** Server state (API data) và client state (UI state) nên tách. TanStack Query/SWR cho server, Zustand/Redux cho client.

---

### 4. Error boundaries, Suspense, code splitting

#### Error boundaries

- Chỉ **class component** mới làm được (chưa có hook chính thức).
- Bắt error trong render, lifecycle, constructor của children. **KHÔNG** bắt: event handler, async, SSR, error trong chính boundary.

```tsx
class ErrorBoundary extends React.Component<{ children: React.ReactNode }, { error: Error | null }> {
  state = { error: null };
  static getDerivedStateFromError(error: Error) { return { error }; }
  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // log to Sentry/etc
  }
  render() {
    if (this.state.error) return <div>Something broke</div>;
    return this.props.children;
  }
}
```

#### Suspense

- Render fallback khi child "suspend" (Promise chưa resolve).
- Hỗ trợ: `React.lazy`, data fetching libs (Relay, TanStack Query với `suspense: true`), RSC.

```tsx
const Lazy = React.lazy(() => import('./Heavy'));
<Suspense fallback={<Spinner />}>
  <Lazy />
</Suspense>
```

#### Code splitting

- `React.lazy` + `Suspense` → route-level / component-level splitting.
- Next.js dynamic import: `const Cmp = dynamic(() => import('./Cmp'), { ssr: false, loading: () => <Spinner /> });`
- Bundle analyzer: `@next/bundle-analyzer`.

---

### 5. Practice: infinite-scroll + custom `useFetch`

#### IntersectionObserver-based infinite scroll

```tsx
function useInfiniteScroll(fetchMore: () => void, hasMore: boolean) {
  const sentinelRef = useRef<HTMLDivElement | null>(null);
  useEffect(() => {
    if (!sentinelRef.current || !hasMore) return;
    const obs = new IntersectionObserver(entries => {
      if (entries[0].isIntersecting) fetchMore();
    }, { rootMargin: '200px' });
    obs.observe(sentinelRef.current);
    return () => obs.disconnect();
  }, [fetchMore, hasMore]);
  return sentinelRef;
}

function List() {
  const [items, setItems] = useState<Item[]>([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(true);

  const load = useCallback(async () => {
    const res = await fetch(`/api/items?page=${page}`).then(r => r.json());
    setItems(prev => [...prev, ...res.items]);
    setHasMore(res.hasMore);
    setPage(p => p + 1);
  }, [page]);

  useEffect(() => { load(); /* initial */ }, []); // eslint-disable-line

  const sentinelRef = useInfiniteScroll(load, hasMore);

  return (
    <>
      {items.map(it => <Row key={it.id} {...it} />)}
      <div ref={sentinelRef} />
    </>
  );
}
```

**Phỏng vấn hay hỏi:** vì sao dùng IntersectionObserver thay vì scroll event? → Hiệu năng (không cần listen scroll + throttle), API trình duyệt native, ít gây jank.

---

## NGÀY 5-7 — Next.js

### 1. App Router vs Pages Router

| Tiêu chí | Pages Router (`pages/`) | App Router (`app/`) — Next 13+ |
|----------|------------------------|-------------------------------|
| Default component | Client component | **Server component** (RSC) |
| Data fetching | `getStaticProps`, `getServerSideProps`, `getStaticPaths` | `fetch()` trong async server component + `revalidate`/`cache` options |
| Layouts | `_app.tsx`, `_document.tsx`, không nested | **Nested layouts** với `layout.tsx`, shared state across routes |
| Loading state | Tự xử | `loading.tsx` (Suspense built-in) |
| Error UI | Tự xử | `error.tsx`, `not-found.tsx`, `global-error.tsx` |
| Route handler | `pages/api/*` (API routes) | `app/**/route.ts` (Web Request/Response) |
| Streaming | Không native | **Streaming SSR** + Suspense |
| Server Actions | Không | Có (`'use server'`) |
| File conventions | `index.tsx`, `[id].tsx` | `page.tsx`, `[id]/page.tsx`, `(group)/`, `@parallel/`, `(.)intercept/` |

**Khi nào dùng Pages Router?** Legacy app, ecosystem chưa migrate (1 số lib chưa hỗ trợ RSC), team chưa quen. **Mặc định dự án mới → App Router**.

#### Câu hỏi phỏng vấn

**Q: Lý do Vercel push App Router?**
A: RSC cho phép fetch data ở server, giảm bundle JS client, streaming HTML từng phần, nested layout giữ state, co-locate UI + data. Tốt hơn cho perf (TTFB, LCP) và DX.

---

### 2. Rendering: SSR, SSG, ISR, CSR, RSC

| Mode | Render khi nào | Use case | Latency / Build |
|------|---------------|----------|-----------------|
| **CSR** | Client (browser) | Dashboard sau login, app tương tác cao | TTI chậm, FCP nhanh sau lần load đầu |
| **SSR** | Mỗi request, server | Trang cá nhân hoá theo user, data thay đổi liên tục | TTFB phụ thuộc server, tốt SEO |
| **SSG** | Build time | Marketing, blog tĩnh | Cực nhanh (CDN), không có data realtime |
| **ISR** | Build time + revalidate theo TTL/on-demand | Blog có cập nhật, e-commerce | Cân bằng nhanh + tươi |
| **RSC** | Server (mỗi request hoặc cached) | Hầu hết UI trong App Router | Giảm JS bundle, streaming |

#### Server Components vs Client Components (App Router)

- **Server Component (default)**:
  - Chạy trên server, không gửi JS sang client.
  - Có thể `async`, đọc DB/file system, dùng secret.
  - **Không** dùng được: `useState`, `useEffect`, event handler, browser API.
- **Client Component** (`'use client'` ở đầu file):
  - Hydrate ở browser, có state, effect, event.
  - Vẫn được render trên server lần đầu (cho HTML).
  - Có thể nhận RSC làm children (composition pattern).

**Pattern quan trọng:** RSC làm shell, Client Component làm island tương tác. Truyền RSC qua `children` props vào Client.

```tsx
// app/page.tsx (Server)
import Interactive from './Interactive';
export default async function Page() {
  const data = await fetch('https://api/...').then(r => r.json());
  return <Interactive>{<div>{data.title}</div>}</Interactive>;
}
```

---

### 3. Data fetching

#### App Router: `fetch()` với options

```ts
// Static (SSG-like) — cache vô thời hạn
await fetch(url, { cache: 'force-cache' });

// Dynamic (SSR-like) — không cache
await fetch(url, { cache: 'no-store' });

// ISR — revalidate sau N giây
await fetch(url, { next: { revalidate: 60 } });

// Tag-based revalidate
await fetch(url, { next: { tags: ['posts'] } });
// trigger: revalidateTag('posts') trong server action
```

**Next 15 lưu ý:** `fetch` mặc định **không còn cache** (trước đó là cache mặc định). Phải opt-in `force-cache` hoặc `revalidate`.

#### Pages Router

```ts
// SSG
export const getStaticProps: GetStaticProps = async () => {
  const data = await fetchPosts();
  return { props: { data }, revalidate: 60 }; // ISR
};

// SSG dynamic
export const getStaticPaths: GetStaticPaths = async () => {
  const ids = await fetchIds();
  return { paths: ids.map(id => ({ params: { id } })), fallback: 'blocking' };
};

// SSR
export const getServerSideProps: GetServerSideProps = async (ctx) => {
  const data = await fetch(...);
  return { props: { data } };
};
```

**`fallback` options:**
- `false`: path không có → 404.
- `true`: render fallback UI, build static khi visit lần đầu.
- `'blocking'`: SSR lần đầu, sau đó static.

#### `generateStaticParams` (App Router thay `getStaticPaths`)

```ts
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetchPosts();
  return posts.map(p => ({ slug: p.slug }));
}
export const dynamicParams = true; // hoặc false → 404 cho slug không có trong list
```

---

### 4. Caching layers — Next.js 14+ (4 tầng)

#### a) Request Memoization

- Trong **1 request**, nhiều `fetch()` cùng URL → chỉ gọi 1 lần (dedupe).
- Phạm vi: cùng React render pass.
- Tự động cho `fetch`, mở rộng được cho hàm khác bằng `React.cache`.

#### b) Data Cache

- Cache **persistent** trên server (giữa các request, giữa các deploy nếu cùng).
- Điều khiển bằng `fetch` options (`cache`, `next.revalidate`, `next.tags`).
- Invalidate: `revalidateTag('tag')`, `revalidatePath('/path')`.

#### c) Full Route Cache

- HTML + RSC payload của route static được cache build-time → serve từ CDN.
- Invalidate: redeploy, hoặc `revalidatePath`/tag chạy → route bị đẩy về dynamic tạm thời.
- Route trở thành dynamic nếu dùng: `cookies()`, `headers()`, `searchParams`, `cache: 'no-store'`, `noStore()`.

#### d) Router Cache (client-side)

- Cache RSC payload của route đã visit ở **client** (memory) → navigation back/forward instant.
- TTL: dynamic 30s, static 5 phút (Next 14); Next 15 đã đổi → mặc định 0 cho dynamic, có thể config `staleTimes`.
- Invalidate: `router.refresh()`, server action với revalidate.

#### Câu hỏi phỏng vấn

**Q: Khi nào route bị "dynamic"?**
A: Khi dùng các dynamic functions/APIs (`cookies()`, `headers()`, `draftMode()`, `searchParams`), hoặc bất kỳ `fetch` nào với `cache: 'no-store'`/`revalidate: 0`. Lúc đó Full Route Cache bị bỏ, render mỗi request.

---

### 5. Middleware, Route Handlers, Parallel & Intercepting Routes

#### Middleware (`middleware.ts` ở root)

- Chạy **trước khi request đến route**, Edge runtime.
- Use case: auth check, redirect, A/B test, geo, rewrite, set header.
- Trả `NextResponse.next()` / `redirect()` / `rewrite()`.

```ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(req: NextRequest) {
  const token = req.cookies.get('token')?.value;
  if (!token && req.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', req.url));
  }
  return NextResponse.next();
}
export const config = { matcher: ['/dashboard/:path*'] };
```

#### Route Handlers (`app/**/route.ts`)

- Thay thế `pages/api/*`.
- Export `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `HEAD`.
- Tham số: `Request`/`NextRequest`. Trả `Response`/`NextResponse`.

```ts
export async function GET(req: NextRequest) {
  const data = await db.query(...);
  return NextResponse.json(data, { headers: { 'Cache-Control': 's-maxage=60' } });
}
```

#### Parallel Routes

- Render **nhiều page slot** trong cùng layout.
- Convention: thư mục `@slot` cạnh `page.tsx`.

```
app/
  layout.tsx
  @dashboard/page.tsx
  @analytics/page.tsx
```

Layout nhận props: `{ children, dashboard, analytics }`. Use case: split-pane dashboard, modal độc lập route.

#### Intercepting Routes

- Intercept navigation để render route khác cùng layout (modal pattern).
- Convention: `(.)folder`, `(..)folder`, `(...)folder` (cấp folder lên).

Use case: click ảnh trong feed → mở modal preview, URL đổi nhưng vẫn ở feed; refresh → render full page.

---

### 6. Image/Font optimization, dynamic imports, lazy loading

#### `next/image`

```tsx
import Image from 'next/image';
<Image src="/hero.jpg" alt="" width={1200} height={600} priority />
```

- Auto: lazy load (loading="lazy"), responsive `srcset`, format WebP/AVIF, blur placeholder (`placeholder="blur"`).
- `priority` cho LCP image (above-the-fold).
- `sizes` prop quan trọng cho responsive: `sizes="(max-width: 768px) 100vw, 50vw"`.
- Domain remote: cấu hình `remotePatterns` trong `next.config.js`.

#### `next/font`

```tsx
import { Inter } from 'next/font/google';
const inter = Inter({ subsets: ['latin'], display: 'swap' });
<html className={inter.className}>...</html>
```

- Self-host tự động (không request đến Google ở runtime → GDPR + perf).
- `display: 'swap'` tránh FOIT.
- Subset hợp lý giảm size (latin, latin-ext, vietnamese).

#### Dynamic import

```ts
const Chart = dynamic(() => import('./Chart'), {
  ssr: false,            // tắt SSR cho component dùng window
  loading: () => <Spinner />,
});
```

#### Lazy loading

- Default `next/image` lazy.
- `React.lazy` + `Suspense` cho component.
- Route-level: App Router tự code-split theo segment.

---

### 7. SEO: metadata API, sitemap, robots, Core Web Vitals

#### Metadata API (App Router)

```ts
// Static
export const metadata: Metadata = {
  title: 'My Blog',
  description: '...',
  openGraph: { title: '...', images: ['/og.png'] },
  twitter: { card: 'summary_large_image' },
};

// Dynamic
export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await getPost(params.slug);
  return { title: post.title, description: post.excerpt };
}
```

#### Dynamic OG image

```ts
// app/og/route.tsx
import { ImageResponse } from 'next/og';
export const runtime = 'edge';
export async function GET(req: Request) {
  const { searchParams } = new URL(req.url);
  const title = searchParams.get('title') ?? 'Default';
  return new ImageResponse(
    <div style={{ fontSize: 64, display: 'flex' }}>{title}</div>,
    { width: 1200, height: 630 }
  );
}
```

#### sitemap.ts & robots.ts

```ts
// app/sitemap.ts
export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getPosts();
  return [
    { url: 'https://site.com', lastModified: new Date() },
    ...posts.map(p => ({ url: `https://site.com/blog/${p.slug}`, lastModified: p.updatedAt })),
  ];
}

// app/robots.ts
export default function robots(): MetadataRoute.Robots {
  return {
    rules: [{ userAgent: '*', allow: '/', disallow: '/admin' }],
    sitemap: 'https://site.com/sitemap.xml',
  };
}
```

#### Core Web Vitals

| Metric | Đo gì | Mục tiêu | Cải thiện bằng |
|--------|-------|----------|----------------|
| **LCP** (Largest Contentful Paint) | Thời gian render element lớn nhất viewport | < 2.5s | `priority` cho hero image, preconnect, font swap, giảm JS blocking, server response nhanh |
| **INP** (Interaction to Next Paint) — thay FID từ 2024 | Latency tương tác lớn nhất | < 200ms | Giảm long task (>50ms), break work bằng `scheduler.yield`, code split, đẩy logic sang server |
| **CLS** (Cumulative Layout Shift) | Layout dịch chuyển bất ngờ | < 0.1 | Set width/height cho image/video, reserve space cho ads/embed, `font-display: optional/swap` + matching fallback |

**Đo bằng:** Lighthouse, PageSpeed Insights, `web-vitals` lib, real user monitoring (Vercel Analytics, Sentry).

---

### 8. Practice — Mini-blog

#### Cấu trúc gợi ý

```
app/
  layout.tsx
  page.tsx                 // SSG: list bài (revalidate khi publish)
  blog/
    [slug]/
      page.tsx             // ISR: revalidate: 60 hoặc on-demand
      opengraph-image.tsx  // dynamic OG
  sitemap.ts
  robots.ts
  api/
    revalidate/route.ts    // POST từ CMS webhook → revalidateTag
```

#### List (SSG-like)

```tsx
// app/page.tsx
export const revalidate = 3600; // ISR 1h
export default async function Home() {
  const posts = await fetch('https://cms/api/posts', { next: { tags: ['posts'] } }).then(r => r.json());
  return (
    <ul>
      {posts.map(p => <li key={p.slug}><Link href={`/blog/${p.slug}`}>{p.title}</Link></li>)}
    </ul>
  );
}
```

#### Detail (ISR)

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch('https://cms/api/posts').then(r => r.json());
  return posts.map(p => ({ slug: p.slug }));
}

export const revalidate = 60;

export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await getPost(params.slug);
  return { title: post.title, description: post.excerpt };
}

export default async function Post({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug);
  return <article><h1>{post.title}</h1><div dangerouslySetInnerHTML={{ __html: post.html }} /></article>;
}
```

#### On-demand revalidate

```ts
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache';
export async function POST(req: Request) {
  const { secret, tag } = await req.json();
  if (secret !== process.env.REVALIDATE_SECRET) return new Response('forbidden', { status: 403 });
  revalidateTag(tag);
  return Response.json({ revalidated: true });
}
```

#### Dynamic OG

```tsx
// app/blog/[slug]/opengraph-image.tsx
import { ImageResponse } from 'next/og';
export const runtime = 'edge';
export const size = { width: 1200, height: 630 };
export const contentType = 'image/png';
export default async function OG({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug);
  return new ImageResponse(
    <div style={{ fontSize: 72, color: 'white', background: '#111', width: '100%', height: '100%', display: 'flex', alignItems: 'center', justifyContent: 'center' }}>
      {post.title}
    </div>,
    size
  );
}
```

---

## CHECKLIST TỰ KIỂM TRA (cuối tuần 1)

### JavaScript / TypeScript
- [ ] Giải thích event loop + dự đoán output bài async hỗn hợp.
- [ ] Phân biệt closure, scope, this.
- [ ] Viết `debounce`, `throttle`, `deepClone`, `Promise.all` không nhìn tài liệu.
- [ ] Dùng utility types thành thạo + discriminated union.

### React
- [ ] Giải thích `useEffect` cleanup, race condition pattern.
- [ ] Biết khi nào KHÔNG dùng `useMemo`/`useCallback`.
- [ ] Phân biệt Context, Zustand, Redux Toolkit, TanStack Query.
- [ ] Hiểu Fiber, reconciliation, vai trò của key.

### Next.js
- [ ] Phân biệt rõ App Router vs Pages Router (cú pháp + capabilities).
- [ ] Liệt kê được 4 caching layers + cách invalidate.
- [ ] Biết khi nào dùng SSR/SSG/ISR/RSC.
- [ ] Cấu hình metadata + sitemap + dynamic OG.
- [ ] Biết 3 Core Web Vitals + cách cải thiện.

---

## TÀI LIỆU THAM KHẢO

- React docs: https://react.dev
- Next.js docs: https://nextjs.org/docs
- TypeScript handbook: https://www.typescriptlang.org/docs/handbook/intro.html
- web.dev (Core Web Vitals): https://web.dev/vitals
- Pattern.dev: https://www.patterns.dev
- TanStack Query docs: https://tanstack.com/query
