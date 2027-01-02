# resilience

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency resilience primitives for the [Lin](https://github.com/linlang-dev/lin) language: deterministic retry/backoff with FullJitter, a three-state circuit breaker, token-bucket and dual-window sliding-window rate limiters with a bounded multi-key limiter, and a channel-based bulkhead. No FFI, no `unsafe`, no hidden wall clock in the core `*At(nowMs)` APIs.

纯 Lin、零依赖的弹性容错原语库，提供确定性重试退避（含 FullJitter）、三态熔断器、令牌桶与双子窗滑动窗口限流器、有界多键限流器（防伪造键 OOM）以及基于 `Channel` 的并发舱壁。零 FFI、零 `unsafe`，核心 `*At(nowMs)` API 不依赖系统时钟。

## Features / 特性

- **Deterministic retry policy (`RetryPolicy`)**:
  - `Fixed`, `Linear`, `Exponential` backoff (`BackoffKind`) with saturating overflow-safe integer math (`shift >= 30` caps immediately; `attempt = 1000` never overflows negative).
  - Optional AWS-style **FullJitter** (enabled by default) driven by an injected `std.rand.Rng` (`NextDelayMs(attempt, var rng)` is pure/deterministic).
  - `maxAttempts` and `maxElapsedMs` budgets via `ShouldRetry(attemptsDone, elapsedMs)` and `NextDelayMsWithin(attempt, elapsedMs, var rng) -> ?I64`.
  - Validation rejects `maxAttempts < 1`, negative delays, `maxDelayMs < baseDelayMs`, and `maxElapsedMs < 1` with `.InvalidConfig`.
- **Three-state circuit breaker (`CircuitBreaker` / `CircuitBreakerCore`)**:
  - `Closed -> Open -> HalfOpen -> Closed/Open` with `BreakerOptions` (`failureThreshold`, `openDurationMs`, `halfOpenMaxProbes`, `successThreshold`).
  - Deterministic `AllowAt(nowMs)`, `RecordSuccessAt(nowMs)`, `RecordFailureAt(nowMs)`, `StateAt(nowMs)`; `StateAt` lazily advances `Open -> HalfOpen` at the exact deadline.
  - `CircuitBreakerCore` is a pure single-threaded value state machine; `CircuitBreaker` wraps it behind an adaptive `core.atomic.Bool` spin+yield mutex (with `!HAS_THREADS` fallback). Default no-arg methods (`Allow()`, `RecordSuccess()`, `RecordFailure()`, `State()`) use the monotonic clock `time.NowNanos() / 1_000_000` (never `SystemTime`), and `*AtInstant(instant)` variants are relative to the creation `Instant`.
  - Clock rollback clamps elapsed time to zero, so an open breaker never expires early; extreme timestamps saturate safely.
- **Rate limiters**:
  - `TokenBucket` (`New(ratePerSec: F64, burst: F64)`, `AllowAt(cost: F64, nowMs: I64)`, `WaitMsAt(cost: F64, nowMs: I64)`, `TokensAt(nowMs: I64)`, `ResetAt(nowMs: I64)`): `F64` token accounting with finite checks, burst capacity cap, and rollback-safe clock handling.
  - `SlidingWindow` (`New(limit: I64, windowMs: I64)`, `AllowAt(nowMs: I64) -> Bool`, `UsedAt(nowMs: I64) -> I64`, `ResetAt(nowMs: I64)`): O(1) dual-window (two-bucket) sliding-window approximation with zero per-request allocation and rollback-safe monotonic clamping.
  - `KeyedLimiter` (`New(limit: I64, windowMs: I64, maxKeys: I64)`, `AllowAt(key: String, nowMs: I64) -> Bool`): per-key `SlidingWindow` behind an adaptive `core.atomic.Bool` spin+yield mutex, with a hard **`maxKeys` cap**, lazy idle expiration (`2 * windowMs`), and oldest-key eviction when full. Forged unique keys can never grow memory past `maxKeys`.
- **Bulkhead (`Bulkhead`)**:
  - `Channel[Bool]` bounded permit pool (with `!HAS_THREADS` single-threaded fallback for `wasm32-wasi` compatibility) with `New(maxConcurrent: I64)`, `TryAcquire()`, `AcquireTimeoutMs(timeoutMs)`, `Release()`, `Capacity()`, `Available()`, `InUse()`.
  - Exactly `maxConcurrent` permits exist; extra releases are ignored at capacity.
- **Structured errors (`ResilienceError`)**:
  - `ResilienceErrorKind`: `.InvalidConfig`, `.LimitExceeded`, `.CircuitOpen`, `.BulkheadFull`, `.Timeout`; `ToString()` always starts with `"resilience: "`.
- **Deterministic everywhere (`*At(nowMs)` APIs)**:
  - All expiry/refill/backoff/breaker logic takes explicit millisecond timestamps and injected RNG; default no-arg breaker wrappers use `time.NowNanos() / 1_000_000`, and bulkhead timeout waits block on `Channel.RecvTimeoutMs` with a monotonic `time.Instant` deadline on threaded targets.
- **`wasm32-wasi` compatibility**:
  - Provides `@file:When(!BuildTarget.HAS_THREADS)` single-threaded fallbacks for synchronization primitives and `Bulkhead` so the package compiles cleanly without threads.

## Installation / 安装

The package is named `resilience` (`0.1.8`), requires Lin `>=0.22.0`, and has zero dependencies (no `[dependencies]` entries, no FFI, no `unsafe`).

```toml
[dependencies]
"lin-community/resilience" = "0.1.8"
```

## Quick Start / 快速开始

```lin
import resilience
import std.rand

pub fun Main() -> I64 {
	// 1. Deterministic retry with saturating exponential backoff and FullJitter.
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

	// 2. Three-state circuit breaker (deterministic *At API).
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

	// 3. Token bucket single-key limiter (ratePerSec: F64, burst: F64).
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

	// 4. Dual-window sliding window single-key limiter.
	let win = match SlidingWindow.New(10, 60000) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	var window = win
	Println("window allow=${window.AllowAt(2000)}")

	// 5. Bounded multi-key limiter (forged IP keys can never grow memory past maxKeys).
	let keyed = match KeyedLimiter.New(20, 60000, 1024) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	let allowed = keyed.AllowAt("203.0.113.7", 2000)
	Println("keyed allowed=${allowed} keys=${keyed.KeyCount()}")

	// 6. Concurrency-safe bulkhead.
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

## Public API

### Errors (`errors.lin`)

- `ResilienceErrorKind`: `.InvalidConfig`, `.LimitExceeded`, `.CircuitOpen`, `.BulkheadFull`, `.Timeout`; `ToString()` returns `"InvalidConfig"` / `"LimitExceeded"` / `"CircuitOpen"` / `"BulkheadFull"` / `"Timeout"`.
- `ResilienceError { kind: ResilienceErrorKind; message: String }`: `New(kind, message)`, `InvalidConfig(message)`, `LimitExceeded(message)`, `CircuitOpen(message)`, `BulkheadFull(message)`, `Timeout(message)`, `Kind()`; `ToString()` -> `"resilience: <Kind>: <message>"` (empty message omits `": <message>"`).

### Retry (`retry.lin`)

- `BackoffKind`: `.Fixed`, `.Linear`, `.Exponential`; `ToString()` -> `"fixed"` / `"linear"` / `"exponential"`.
- `RetryPolicy { maxAttempts = 3; baseDelayMs = 100; maxDelayMs = 5000; maxElapsedMs = 15000; backoff = .Exponential; jitter = true }`.
  - `Default()`, `New(backoff, baseDelayMs, maxDelayMs, maxAttempts, maxElapsedMs, jitter) -> RetryPolicy ! ResilienceError`, `Fixed(baseDelayMs, maxAttempts)`, `Linear(baseDelayMs, maxAttempts)`, `Exponential(baseDelayMs, maxDelayMs, maxAttempts)`, `FullJitter(baseDelayMs, maxDelayMs, maxAttempts, maxElapsedMs)`, `WithJitter(enabled)`.
  - `Validate() -> Unit ! ResilienceError`.
  - `ComputeBaseDelayMs(attempt) -> I64` (pure, saturating cap; exponential shift `>= 30` caps immediately).
  - `NextDelayMs(attempt, var rng: rand.Rng) -> I64` (pure per injected RNG; `attempt` is 1-based retry ordinal; FullJitter returns uniform `[0, rawDelay]`).
  - `ShouldRetry(attemptsDone, elapsedMs) -> Bool` (`attemptsDone` includes the initial call; `maxAttempts = 1` means no retries).
  - `NextDelayMsWithin(attempt, elapsedMs, var rng) -> ?I64` (`.None` when retries exhausted, elapsed at/over budget, or next delay exceeds remaining `maxElapsedMs`).
- `Retry[T, E](policy, var rng, op, isRetryable, onBackoff) -> T ! E`: deterministic sans-IO retry executor enforcing `maxAttempts`, `maxElapsedMs`, FullJitter bounds, and immediate short-circuit on non-retryable errors (`!isRetryable(err)`).

### Circuit Breaker (`breaker.lin`)

- `BreakerState`: `.Closed`, `.Open`, `.HalfOpen`; `ToString()` -> `"Closed"` / `"Open"` / `"HalfOpen"`.
- `BreakerOptions { failureThreshold = 5; openDurationMs = 30000; halfOpenMaxProbes = 2; successThreshold = 2 }`; `Default()`, `Validate()`.
- `MonotonicNowMs() -> I64`: returns `time.NowNanos() / 1_000_000`.
- `CircuitBreakerCore`: pure single-threaded deterministic state machine — `New(opts) -> CircuitBreakerCore ! ResilienceError`, `StateAt(nowMs) -> BreakerState`, `AllowAt(nowMs) -> Bool`, `RecordSuccessAt(nowMs)`, `RecordFailureAt(nowMs)`, `ConsecutiveFailures()`, `HalfOpenInFlight()`, `HalfOpenSuccesses()`, `Options()`, `Reset()`.
- `CircuitBreaker` (concurrency-safe `Channel[Bool]` wrapper, copyable handle):
  - Deterministic: `New(opts) -> CircuitBreaker ! ResilienceError`, `Default()`, `AllowAt(nowMs)`, `RecordSuccessAt(nowMs)`, `RecordFailureAt(nowMs)`, `StateAt(nowMs)`, `Reset()`.
  - Monotonic no-arg defaults (using `MonotonicNowMs()`): `Allow()`, `RecordSuccess()`, `RecordFailure()`, `State()`.
  - Explicit `time.Instant` convenience (relative to the creation instant): `AllowAtInstant(instant)`, `RecordSuccessAtInstant(instant)`, `RecordFailureAtInstant(instant)`, `StateAtInstant(instant)`.

### Token Bucket (`token_bucket.lin`)

- `TokenBucket`: `New(ratePerSec: F64, burst: F64) -> TokenBucket ! ResilienceError`, `RatePerSec() -> F64`, `Burst() -> F64`, `AllowAt(cost: F64, nowMs: I64) -> Bool ! ResilienceError`, `WaitMsAt(cost: F64, nowMs: I64) -> I64 ! ResilienceError`, `TokensAt(nowMs: I64) -> F64`, `ResetAt(nowMs: I64)`.
  - Non-finite or `<= 0` `ratePerSec` / `cost`, or non-finite / `< 1` `burst` -> `.InvalidConfig`; `cost > burst` -> `.LimitExceeded`. Failed attempts consume nothing.

### Sliding Window (`sliding_window.lin`)

- `SlidingWindow`: `New(limit: I64, windowMs: I64) -> SlidingWindow ! ResilienceError`, `Limit() -> I64`, `WindowMs() -> I64`, `AllowAt(nowMs: I64) -> Bool`, `UsedAt(nowMs: I64) -> I64`, `ResetAt(nowMs: I64)`.
  - O(1) dual-window approximation: `estimated = currentCount + floor(previousCount * (windowMs - elapsed) / windowMs)`. Zero per-request allocation.

### Keyed Limiter (`keyed_limiter.lin`)

- `KeyedLimiter`: `New(limit: I64, windowMs: I64, maxKeys: I64) -> KeyedLimiter ! ResilienceError`, `AllowAt(key: String, nowMs: I64) -> Bool`, `KeyCount() -> I64`, `Evictions() -> I64`, `Expirations() -> I64`, `PruneAt(nowMs: I64) -> I64`, `Clear()`.
  - `maxKeys` is a hard cap: on a new key, idle expired keys (`ElapsedMsSince(nowMs, lastSeenMs) >= 2 * windowMs`) are pruned first, then the least-recently-seen key is evicted (deterministic lexicographic tie-break). `KeyCount()` never exceeds `maxKeys`.

### Bulkhead (`bulkhead.lin`)

- `Bulkhead`: `New(maxConcurrent: I64) -> Bulkhead ! ResilienceError`, `Capacity() -> I64`, `Available() -> I64`, `InUse() -> I64`, `TryAcquire() -> Bool`, `AcquireTimeoutMs(timeoutMs: I64) -> Bool` (blocks on `Channel.RecvTimeoutMs` with a monotonic `time.Instant` deadline and no 1 ms polling loop on threaded targets; `timeoutMs <= 0` is a single non-blocking attempt), `Release()`.

## Performance Baselines

Measured with official `Lin 0.22.0` (`--opt speed`, `aarch64-macos`):

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| Benchmark | `0.1.4` Baseline | `0.1.5` | `0.1.8` (`Lin 0.22.0`) | B/op | allocs/op |
|---|---:|---:|---:|---:|---:|
| `BenchCircuitBreakerAllow` | `107.0 ns` | `30.6 ns` | **`15.0 ns`** | `0 B` | `0` |
| `BenchTokenBucketAllow` | `25.2 ns` | `24.9 ns` | **`26.1 ns`** | `0 B` | `0` |
| `BenchRetryDelayCalc` | `22.1 ns` | `19.0 ns` | **`23.0 ns`** | `0 B` | `0` |
| `BenchSlidingWindowAllow` | `45.0 ns` | `35.3 ns` | **`49.4 ns`** | `0 B` | `0` |
| `BenchKeyedLimiterAllow` | `-` | `200.4 ns` | **`80.5 ns`** | `0 B` | `0` |

Notes (honest bottleneck analysis, no benchmark-specific shortcuts):

- All five benchmarks rotate multiple pre-built instances/samples and consume results through `b.Keep` plus a cumulative sink; no input-specific shortcut, hidden cache, or disabled validation exists.
- `BenchTokenBucketAllow`, `BenchSlidingWindowAllow`, `BenchCircuitBreakerAllow`, `BenchRetryDelayCalc`, and `BenchKeyedLimiterAllow` are all **`0 B / 0 allocs`** per operation.
- `CircuitBreaker` uses a lock-free `atomic.I64` fast-path for `Closed` reads/allows/clean successes and an adaptive `core.atomic.Bool` spin+yield lock (`32` spins via `core.arch.SpinHint()` before `std.runtime.Yield()`) for contended state transitions.
- `KeyedLimiter` updates entries in-place via single-lookup boxed `^KeyEntry` pointers behind `ResLock`, cutting per-op latency from `200.4 ns` to `80.5 ns` (`0 B / 0 allocs`).
- `SlidingWindow` avoids 64-bit hardware divisions in `WeightedPrev` (when `(prev | remaining) <= 0x7FFFFFFF`) and single-window boundary advances, and `RetryPolicy.ComputeBaseDelayMs` computes exponential backoff via O(1) shift bounds instead of a loop.

## Verification

- **Layer 1 (functional & golden)**: fixed/linear/exponential golden delays (including `attempt = 1000` overflow safety and `I64_MAX` saturation), FullJitter determinism/range, `ShouldRetry`/`NextDelayMsWithin` budget edges; full circuit-breaker transition graph (`Closed` failure streak/reset, `Open` exact deadline, `HalfOpen` probe cap/success threshold/immediate reopen, stale outcomes, rollback, `Reset`, monotonic no-arg & `time.Instant` convenience, direct core); token-bucket burst/refill/fractional `F64`/exact `WaitMsAt`; dual-window sliding-window golden boundary & `UsedAt`; keyed limiter per-key isolation, idle expiry (`2 * windowMs`), `PruneAt`, `Clear`; bulkhead acquire/release/timeout/extra-release cap.
- **Layer 2 (adversarial)**: invalid-config matrix across every type (including `NaN` / `+Inf` / `-Inf` for `TokenBucket` `ratePerSec`, `burst`, `cost`), `cost > burst` (`.LimitExceeded`), clock rollback clamped without panic or over-issue across bucket/window/breaker/keyed, extreme `I64_MIN`/`I64_MAX` timestamp overflow safety, and `maxKeys + 1000` forged unique keys staying bounded with exact eviction/expiration accounting.
- **Layer 3 (fault-injection, stress + `--race`)**: 26 unit/adversarial/fault/race tests (`src/resilience_s_fault_test.lin`, `src/resilience_stress_test.lin`, etc.) verified under `lin test --no-cache`, `--opt speed`, and `--race` on `Lin 0.22.0`, covering 12-worker thundering-herd bulkhead saturation & fairness with zero permit leaks, 8-worker full circuit-breaker trip -> open reject -> half-open failure re-trip -> recovery cycles, adversarial 2,000-key concurrent floods with bounded eviction/expiration, and retry timeout-budget cancellation & non-retryable fast-abort.
- **S-Tier Sustained Stress & Fault-Injection (`62.0 s`, `aarch64-macos`)**: standalone 8-worker concurrent harness (`--opt speed`) hammered all primitives together across 13 periodic fault-injection waves (`62.001 s` real wall-clock, `13,412,659` composite ops, `216,329 ops/s`, `p50=2.05 us / p95=9.05 us / p99=198 us`, `20.28 MiB` peak RSS, `13` breaker trips & full recovery to `Closed`, `163,942` bulkhead rejections with `0` permit leaks, `345,197` keyed evictions bounded at `maxKeys=64`, `0` unexpected errors/panics). Note: a 24-hour `x86_64-linux` soak was not run on macOS.
- **Layer 4**: five `@Bench` cases in `src/resilience_bench_test.lin` with `b.Keep` and cumulative sink consumption.

## Known Limitations

- **Retry policy does not sleep or execute calls**: `RetryPolicy` is a pure delay/budget calculator (`NextDelayMs`, `NextDelayMsWithin`, `ShouldRetry`); callers own the retry loop and actual waiting/scheduling.
- **Single-key limiters are not internally locked**: `TokenBucket` and `SlidingWindow` are value structs for deterministic use; shared concurrent use should go through `KeyedLimiter` or external synchronization. `CircuitBreaker`, `KeyedLimiter`, and `Bulkhead` are concurrency-safe via `Channel[Bool]`.
- **In-memory only**: breaker state, keyed limits, and bulkhead permits are process-local; there is no distributed coordination, persistence, or crash recovery (use a database/Redis or actor for multi-process quotas).
- **Dual-window approximation**: `SlidingWindow` uses a two-bucket weighted estimate (`O(1)` memory per key), not an exact per-request timestamp log.
- **`KeyedLimiter` eviction policy**: when full of unexpired keys, eviction is oldest `lastSeenMs` (lexicographic tie-break). Choose `maxKeys` and `windowMs` according to expected key cardinality.
- **Circuit breaker `HalfOpen` semantics**: `halfOpenMaxProbes` bounds concurrent in-flight probes, and any failure in `HalfOpen` re-opens immediately with a fresh `openedAtMs`; `RecordSuccessAt`/`RecordFailureAt` while `Open` are ignored (call `AllowAt` first to advance the cooldown). `StateAt(nowMs)` lazily mutates `Open -> HalfOpen` when the cooldown elapsed.
- **`time.Instant` convenience origin**: `CircuitBreaker`'s `*AtInstant` methods are relative to the instant captured at construction; do not mix them with unrelated `Instant` values or with unrelated `*At(nowMs)` time domains. Default no-arg methods use `time.NowNanos() / 1_000_000`.
- **Bulkhead timeout semantics**: On threaded targets, `AcquireTimeoutMs` blocks via `Channel.RecvTimeoutMs` against a monotonic `time.Instant` deadline (no 1 ms polling loop), and `Available()`/`InUse()` are best-effort snapshots from the channel length under concurrency. On `!HAS_THREADS` targets (e.g., `wasm32-wasi`), a single-threaded fallback is used.

## License

Apache-2.0
