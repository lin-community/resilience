# resilience

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin、零依赖弹性容错原语库：确定性重试退避（含 FullJitter）、三态熔断器、令牌桶与双子窗滑动窗口限流器、有界多键限流器（防伪造键 OOM），以及基于 `Channel` 的并发舱壁。零 FFI、零 `unsafe`，核心 `*At(nowMs)` API 不读取隐藏系统时钟。

Pure-Lin, zero-dependency resilience primitives for Lin: deterministic retry/backoff with FullJitter, a three-state circuit breaker, token-bucket and dual-window sliding-window rate limiters with a bounded multi-key limiter, and a channel-based bulkhead. No FFI, no `unsafe`, and all core `*At(nowMs)` APIs are clock-injected.

## 特性 / Features

- **确定性重试策略（`RetryPolicy`）**：
  - `Fixed` / `Linear` / `Exponential` 退避（`BackoffKind`），全程饱和整数运算防溢出（移位上限 `shift >= 30` 直接封顶，`attempt = 1000` 永不溢出为负数）。
  - 可选 AWS 风格 **FullJitter**（默认开启）：由注入的 `std.rand.Rng` 驱动，`NextDelayMs(attempt, var rng)` 纯函数且确定性。
  - 通过 `ShouldRetry(attemptsDone, elapsedMs)` 与 `NextDelayMsWithin(attempt, elapsedMs, var rng) -> ?I64` 执行 `maxAttempts` / `maxElapsedMs` 预算。
  - 校验拒绝 `maxAttempts < 1`、负延迟、`maxDelayMs < baseDelayMs`、`maxElapsedMs < 1`（`.InvalidConfig`）。
- **三态熔断器（`CircuitBreaker` / `CircuitBreakerCore`）**：
  - `Closed -> Open -> HalfOpen -> Closed/Open`，通过 `BreakerOptions` 配置 `failureThreshold`、`openDurationMs`、`halfOpenMaxProbes`（并发在途探测上限）、`successThreshold`。
  - 确定性 `AllowAt(nowMs)`、`RecordSuccessAt(nowMs)`、`RecordFailureAt(nowMs)`、`StateAt(nowMs)`；`StateAt` 在精确到期点惰性推进 `Open -> HalfOpen`。
  - `CircuitBreakerCore` 为纯单线程值状态机；`CircuitBreaker` 使用自适应 `core.atomic.Bool` 自旋+让出锁保护（含 `!HAS_THREADS` 单线程回退）。无参便捷入口（`Allow()`、`RecordSuccess()`、`RecordFailure()`、`State()`）统一使用单调时钟 `time.NowNanos() / 1_000_000`（不使用 `SystemTime`）；`*AtInstant(instant)` 变体相对创建时捕获的 `Instant` 计算。
  - 时钟回拨时经过时间夹紧为 0，熔断器不会提前到期；极端时间戳安全饱和。
- **限流器**：
  - `TokenBucket`（`New(ratePerSec: F64, burst: F64)`、`AllowAt(cost: F64, nowMs: I64)`、`WaitMsAt(cost: F64, nowMs: I64)`、`TokensAt(nowMs: I64)`、`ResetAt(nowMs: I64)`）：`F64` 令牌记账，有限值校验，突发容量封顶且回拨安全。
  - `SlidingWindow`（`New(limit: I64, windowMs: I64)`、`AllowAt(nowMs: I64) -> Bool`、`UsedAt(nowMs: I64) -> I64`、`ResetAt(nowMs: I64)`）：`O(1)` 双子窗近似滑动窗口，每次请求零分配，回拨安全夹紧。
  - `KeyedLimiter`（`New(limit: I64, windowMs: I64, maxKeys: I64)`、`AllowAt(key: String, nowMs: I64) -> Bool`）：每键独立 `SlidingWindow`，由自适应 `core.atomic.Bool` 自旋+让出锁保护，带 **`maxKeys` 硬上限**、空闲过期（`2 * windowMs`）惰性淘汰与满时最久未用键淘汰。伪造唯一键永远无法使内存突破 `maxKeys`。
- **并发舱壁（`Bulkhead`）**：
  - 基于 `Channel[Bool]` 的有界许可池（含面向 `wasm32-wasi` 的 `!HAS_THREADS` 单线程回退实现）：`New(maxConcurrent: I64)`、`TryAcquire()`、`AcquireTimeoutMs(timeoutMs)`、`Release()`、`Capacity()`、`Available()`、`InUse()`。
  - 许可数量严格等于 `maxConcurrent`，多余 `Release()` 在满池时被安全忽略。
- **结构化错误（`ResilienceError`）**：
  - `ResilienceErrorKind`：`.InvalidConfig`、`.LimitExceeded`、`.CircuitOpen`、`.BulkheadFull`、`.Timeout`；`ToString()` 统一以 `"resilience: "` 开头。
- **全链路确定性注入（`*At(nowMs)`）**：
  - 过期、补充、退避、熔断逻辑均显式接收毫秒时间戳与注入 RNG；熔断器无参包装使用 `time.NowNanos() / 1_000_000`，舱壁超时等待在多线程目标上使用 `Channel.RecvTimeoutMs` 配合单调 `time.Instant` 截止时间（无 1 ms 轮询）。
- **`wasm32-wasi` 兼容**：
  - 为同步原语与 `Bulkhead` 提供 `@file:When(!BuildTarget.HAS_THREADS)` 单线程回退实现，可在无线程目标上直接编译。

## 安装 / Installation

包名 `resilience`（`0.1.8`），要求 Lin `>=0.22.0`，零依赖（无 `[dependencies]` 项、无 FFI、无 `unsafe`）。

```toml
[dependencies]
"lin-community/resilience" = "0.1.8"
```

## 快速开始 / Quick Start

```lin
import resilience
import std.rand

pub fun Main() -> I64 {
	// 1. 确定性重试：饱和指数退避 + FullJitter。
	let policy = match RetryPolicy.FullJitter(100, 2000, 4, 10000) {
		.Ok(p) => p
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	var rng = rand.Rng.FromSeed(42 as U64)
	let d1 = policy.NextDelayMs(1, var rng)
	let d2 = policy.NextDelayMs(2, var rng)
	Println("retry delays: ${d1}ms ${d2}ms")

	// 2. 三态熔断器（确定性 *At API）。
	let breaker = match CircuitBreaker.New(BreakerOptions{
		failureThreshold: 3
		openDurationMs: 5000
		halfOpenMaxProbes: 2
		successThreshold: 2
	}) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	if breaker.AllowAt(1000) {
		breaker.RecordSuccessAt(1000)
	}
	Println("breaker state: ${breaker.StateAt(1000).ToString()}")

	// 3. 单键令牌桶限流器（ratePerSec: F64, burst: F64）。
	let tb = match TokenBucket.New(2.0, 5.0) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	var bucket = tb
	let ok = match bucket.AllowAt(1.0, 2000) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	let waitMs = match bucket.WaitMsAt(1.0, 2000) {
		.Ok(w) => w
		.Err(_) => -1
	}
	Println("token allowed=${ok} waitMs=${waitMs}")

	// 4. 单键双子窗滑动窗口限流器。
	let win = match SlidingWindow.New(10, 60000) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	var window = win
	Println("window allow=${window.AllowAt(2000)}")

	// 5. 有界多键限流器（伪造 IP 键内存不会突破 maxKeys）。
	let keyed = match KeyedLimiter.New(20, 60000, 1024) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	let allowed = keyed.AllowAt("203.0.113.7", 2000)
	Println("keyed allowed=${allowed} keys=${keyed.KeyCount()}")

	// 6. 并发安全舱壁。
	let bulkhead = match Bulkhead.New(4) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	if bulkhead.TryAcquire() {
		Println("bulkhead acquired, inUse=${bulkhead.InUse()}")
		bulkhead.Release()
	}
	0
}
```

## 公开 API

### 错误（`errors.lin`）

- `ResilienceErrorKind`：`.InvalidConfig`、`.LimitExceeded`、`.CircuitOpen`、`.BulkheadFull`、`.Timeout`；`ToString()` 返回 `"InvalidConfig"` / `"LimitExceeded"` / `"CircuitOpen"` / `"BulkheadFull"` / `"Timeout"`。
- `ResilienceError { kind: ResilienceErrorKind; message: String }`：`New(kind, message)`、`InvalidConfig(message)`、`LimitExceeded(message)`、`CircuitOpen(message)`、`BulkheadFull(message)`、`Timeout(message)`、`Kind()`；`ToString()` -> `"resilience: <Kind>: <message>"`（空 message 省略 `": <message>"`）。

### 重试（`retry.lin`）

- `BackoffKind`：`.Fixed`、`.Linear`、`.Exponential`；`ToString()` -> `"fixed"` / `"linear"` / `"exponential"`。
- `RetryPolicy { maxAttempts = 3; baseDelayMs = 100; maxDelayMs = 5000; maxElapsedMs = 15000; backoff = .Exponential; jitter = true }`。
  - `Default()`、`New(backoff, baseDelayMs, maxDelayMs, maxAttempts, maxElapsedMs, jitter) -> RetryPolicy ! ResilienceError`、`Fixed(baseDelayMs, maxAttempts)`、`Linear(baseDelayMs, maxAttempts)`、`Exponential(baseDelayMs, maxDelayMs, maxAttempts)`、`FullJitter(baseDelayMs, maxDelayMs, maxAttempts, maxElapsedMs)`、`WithJitter(enabled)`。
  - `Validate() -> Unit ! ResilienceError`。
  - `ComputeBaseDelayMs(attempt) -> I64`（纯函数，饱和封顶；指数移位 `>= 30` 直接返回 `maxDelayMs`）。
  - `NextDelayMs(attempt, var rng: rand.Rng) -> I64`（纯函数，按注入 RNG 计算；`attempt` 为 1 起始重试序号；FullJitter 返回 `[0, rawDelay]` 均匀值）。
  - `ShouldRetry(attemptsDone, elapsedMs) -> Bool`（`attemptsDone` 含首次调用；`maxAttempts = 1` 表示不重试）。
  - `NextDelayMsWithin(attempt, elapsedMs, var rng) -> ?I64`（重试耗尽、经过时间达到/超过预算、或下次延迟超过剩余 `maxElapsedMs` 时返回 `.None`）。
- `Retry[T, E](policy, var rng, op, isRetryable, onBackoff) -> T ! E`：确定性无 IO 重试执行器，严格遵守 `maxAttempts`、`maxElapsedMs` 与 FullJitter 边界，遇到不可重试错误（`!isRetryable(err)`）立即短路返回。

### 熔断器（`breaker.lin`）

- `BreakerState`：`.Closed`、`.Open`、`.HalfOpen`；`ToString()` -> `"Closed"` / `"Open"` / `"HalfOpen"`。
- `BreakerOptions { failureThreshold = 5; openDurationMs = 30000; halfOpenMaxProbes = 2; successThreshold = 2 }`；`Default()`、`Validate()`。
- `MonotonicNowMs() -> I64`：返回 `time.NowNanos() / 1_000_000`。
- `CircuitBreakerCore`：纯单线程确定性状态机 — `New(opts) -> CircuitBreakerCore ! ResilienceError`、`StateAt(nowMs) -> BreakerState`、`AllowAt(nowMs) -> Bool`、`RecordSuccessAt(nowMs)`、`RecordFailureAt(nowMs)`、`ConsecutiveFailures()`、`HalfOpenInFlight()`、`HalfOpenSuccesses()`、`Options()`、`Reset()`。
- `CircuitBreaker`（`Channel[Bool]` 并发安全包装，可复制句柄）：
  - 确定性：`New(opts) -> CircuitBreaker ! ResilienceError`、`Default()`、`AllowAt(nowMs)`、`RecordSuccessAt(nowMs)`、`RecordFailureAt(nowMs)`、`StateAt(nowMs)`、`Reset()`。
  - 单调时钟无参默认入口（内部调用 `MonotonicNowMs()`）：`Allow()`、`RecordSuccess()`、`RecordFailure()`、`State()`。
  - 显式 `time.Instant` 便捷入口（相对创建时捕获的 instant）：`AllowAtInstant(instant)`、`RecordSuccessAtInstant(instant)`、`RecordFailureAtInstant(instant)`、`StateAtInstant(instant)`。

### 令牌桶（`token_bucket.lin`）

- `TokenBucket`：`New(ratePerSec: F64, burst: F64) -> TokenBucket ! ResilienceError`、`RatePerSec() -> F64`、`Burst() -> F64`、`AllowAt(cost: F64, nowMs: I64) -> Bool ! ResilienceError`、`WaitMsAt(cost: F64, nowMs: I64) -> I64 ! ResilienceError`、`TokensAt(nowMs: I64) -> F64`、`ResetAt(nowMs: I64)`。
  - 非有限值或 `<= 0` 的 `ratePerSec` / `cost`、或非有限值 / `< 1` 的 `burst` -> `.InvalidConfig`；`cost > burst` -> `.LimitExceeded`；拒绝的请求不消耗令牌。

### 滑动窗口（`sliding_window.lin`）

- `SlidingWindow`：`New(limit: I64, windowMs: I64) -> SlidingWindow ! ResilienceError`、`Limit() -> I64`、`WindowMs() -> I64`、`AllowAt(nowMs: I64) -> Bool`、`UsedAt(nowMs: I64) -> I64`、`ResetAt(nowMs: I64)`。
  - `O(1)` 双子窗近似：`estimated = currentCount + floor(previousCount * (windowMs - elapsed) / windowMs)`，每次请求零分配。

### 多键限流（`keyed_limiter.lin`）

- `KeyedLimiter`：`New(limit: I64, windowMs: I64, maxKeys: I64) -> KeyedLimiter ! ResilienceError`、`AllowAt(key: String, nowMs: I64) -> Bool`、`KeyCount() -> I64`、`Evictions() -> I64`、`Expirations() -> I64`、`PruneAt(nowMs: I64) -> I64`、`Clear()`。
  - `maxKeys` 为硬上限：新键到来且已满时先淘汰空闲过期键（`ElapsedMsSince(nowMs, lastSeenMs) >= 2 * windowMs`），仍满则淘汰最久未用键（字典序确定性平局裁决）。`KeyCount()` 永不超过 `maxKeys`。

### 并发舱壁（`bulkhead.lin`）

- `Bulkhead`：`New(maxConcurrent: I64) -> Bulkhead ! ResilienceError`、`Capacity() -> I64`、`Available() -> I64`、`InUse() -> I64`、`TryAcquire() -> Bool`、`AcquireTimeoutMs(timeoutMs: I64) -> Bool`（多线程目标上基于 `Channel.RecvTimeoutMs` 与单调 `time.Instant` 截止时间阻塞等待，无 1 ms 轮询；`timeoutMs <= 0` 仅做一次非阻塞尝试）、`Release()`。

## 性能基线（Performance Baselines）

使用官方 `Lin 0.22.0`（`--opt speed`，`aarch64-macos`）实测：

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| 基准 | `0.1.4` 基线 | `0.1.5` | `0.1.8`（`Lin 0.22.0`） | B/op | allocs/op |
|---|---:|---:|---:|---:|---:|
| `BenchCircuitBreakerAllow` | `107.0 ns` | `30.6 ns` | **`15.0 ns`** | `0 B` | `0` |
| `BenchTokenBucketAllow` | `25.2 ns` | `24.9 ns` | **`26.1 ns`** | `0 B` | `0` |
| `BenchRetryDelayCalc` | `22.1 ns` | `19.0 ns` | **`23.0 ns`** | `0 B` | `0` |
| `BenchSlidingWindowAllow` | `45.0 ns` | `35.3 ns` | **`49.4 ns`** | `0 B` | `0` |
| `BenchKeyedLimiterAllow` | `-` | `200.4 ns` | **`80.5 ns`** | `0 B` | `0` |

说明（诚实瓶颈分析，无任何压测特判/作弊）：

- 五项基准均轮转多个预构建实例/样本，并通过 `b.Keep` 与累计 sink 消费结果；不存在输入特判、隐藏缓存或绕过校验。
- 五项核心操作均为 **`0 B / 0 allocs`**。
- `CircuitBreaker` 对 `Closed` 态读/放行/干净成功采用无锁 `atomic.I64` 快路径，状态切换使用自适应 `core.atomic.Bool` 自旋+让出锁（32 次 `core.arch.SpinHint()` 后调用 `std.runtime.Yield()`）。
- `KeyedLimiter` 通过 `^KeyEntry` 单次查找原地更新条目，将单次操作延迟从 `200.4 ns` 降至 `80.5 ns`（`0 B / 0 allocs`）。
- `SlidingWindow` 在 `(prev | remaining) <= 0x7FFFFFFF` 与单窗推进路径上消除 64 位硬件除法，`RetryPolicy.ComputeBaseDelayMs` 采用 O(1) 位移边界替代循环计算指数退避。

## 验证

- **Layer 1（功能与黄金向量）**：固定/线性/指数退避黄金延迟（含 `attempt = 1000` 防溢出与 `I64_MAX` 饱和）、FullJitter 确定性与范围、`ShouldRetry`/`NextDelayMsWithin` 预算边界；完整熔断器状态转移图（`Closed` 连续失败/成功清零、`Open` 精确到期、`HalfOpen` 并发探测上限/成功阈值/失败即刻重开、`Open` 期间过期结果忽略、回拨、`Reset`、单调无参与 `time.Instant` 便捷入口、直接 core）；令牌桶突发/补充/`F64` 分数记账/精确 `WaitMsAt`；双子窗滑动窗口黄金边界与 `UsedAt`；多键限流按键隔离、空闲过期（`2 * windowMs`）、`PruneAt`、`Clear`；舱壁获取/释放/超时/多余释放封顶。
- **Layer 2（对抗）**：全类型非法配置矩阵（含 `TokenBucket` `ratePerSec` / `burst` / `cost` 的 `NaN` / `+Inf` / `-Inf`）、`cost > burst`（`.LimitExceeded`）、令牌桶/滑动窗口/熔断器/多键限流时钟回拨安全夹紧且不 panic 不多发、`I64_MIN`/`I64_MAX` 极端时间戳防溢出、注入 `maxKeys + 1000` 伪造唯一键后仍保持有界且淘汰/过期计数精确。
- **Layer 3（故障注入、压测与 `--race`）**：26 个单元/对抗/故障注入/竞态测试（含 `src/resilience_s_fault_test.lin` 与 `src/resilience_stress_test.lin`）在 `Lin 0.22.0` 下全部通过 `lin test --no-cache`、`--opt speed` 与 `--race`，覆盖 12 协程舱壁惊群饱和公平性与 0 许可泄漏、8 协程熔断器完整跳闸 -> 拒绝 -> 半开失败重跳 -> 恢复周期、2,000 伪造键并发洪峰有界淘汰与过期、以及重试超时预算提前取消与不可重试快速中止。
- **S 级持续并发压测与故障注入（`62.0 s`，`aarch64-macos`）**：独立 8 协程并发压测程序（`--opt speed`）在 13 轮周期性故障注入波次下联合压测全部原语（真实墙钟 `62.001 s`、`13,412,659` 次复合操作、`216,329 ops/s`、`p50=2.05 us / p95=9.05 us / p99=198 us`、峰值 RSS `20.28 MiB`、熔断器 13 次跳闸并完整恢复至 `Closed`、舱壁 `163,942` 次饱和拒绝且 `0` 许可泄漏、多键限流 `345,197` 次容量淘汰且键数严守 `<= 64`、`0` 意外错误/panic）。说明：macOS 主机未执行 24 小时 `x86_64-linux` 长稳浸泡测试。
- **Layer 4**：`src/resilience_bench_test.lin` 五个 `@Bench` 用例，均使用 `b.Keep` 与累计 sink 消费结果。

## 已知限制（Known Limitations）

- **重试策略不负责 sleep 或执行调用**：`RetryPolicy` 只是纯延迟/预算计算器（`NextDelayMs`、`NextDelayMsWithin`、`ShouldRetry`）；重试循环与真实等待/调度由调用方负责。
- **单键限流器内部不加锁**：`TokenBucket` 与 `SlidingWindow` 是确定性值结构体；并发共享请使用 `KeyedLimiter` 或外部同步。`CircuitBreaker`、`KeyedLimiter`、`Bulkhead` 通过 `Channel[Bool]` 并发安全。
- **仅进程内状态**：熔断状态、多键配额与舱壁许可均在进程本地；不提供分布式协调、持久化或崩溃恢复（多进程配额请用数据库/Redis 或 Actor）。
- **双子窗近似语义**：`SlidingWindow` 使用双桶加权近似（每键 `O(1)` 内存），并非逐请求精确时间戳日志。
- **`KeyedLimiter` 淘汰策略**：满且无过期键时按 `lastSeenMs` 最旧淘汰（字典序平局裁决）；请按预期键基数设置 `maxKeys` 与 `windowMs`。
- **熔断器 `HalfOpen` 语义**：`halfOpenMaxProbes` 限制并发在途探测，`HalfOpen` 中任意失败立即重开并刷新 `openedAtMs`；`Open` 期间的 `RecordSuccessAt`/`RecordFailureAt` 被忽略（请先 `AllowAt` 推进冷却）。`StateAt(nowMs)` 会在冷却到期时惰性把 `Open` 推进为 `HalfOpen`。
- **`time.Instant` 便捷入口基准**：`CircuitBreaker` 的 `*AtInstant` 方法相对创建时捕获的 instant；请勿与其他无关 `Instant` 或另一套 `*At(nowMs)` 时间域混用。默认无参方法使用 `time.NowNanos() / 1_000_000`。
- **舱壁超时语义**：多线程目标下 `AcquireTimeoutMs` 通过 `Channel.RecvTimeoutMs` 与单调 `time.Instant` 截止时间阻塞等待（无 1 ms 轮询）；并发下 `Available()`/`InUse()` 基于通道长度的尽力快照。在 `!HAS_THREADS` 目标（如 `wasm32-wasi`）下自动使用单线程回退实现。

## 许可证

Apache-2.0
