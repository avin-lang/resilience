# resilience

Keeping an Avin program working while what it depends on fails for a while: `retry` runs work again
after a growing, spread-out delay, a `CircuitBreaker` stops calling what keeps failing and lets a
trial call through once it has had time to recover, and a `RateLimiter` holds work to a rate, with a
token bucket for each key.

The package's module is **`dev.avinlang.resilience`**, written in Avin; the import binds
`resilience`. A program depends on it in its `avin.hocon`:

```hocon
dependencies {
  resilience { git = "github.com/avin-lang/resilience", version = "0.0.3" }
}
```

or with `avin add github.com/avin-lang/resilience@0.0.2`. The package needs nothing beyond the
standard library. resilience 0.0.2 needs avin 0.0.49 or later.

```avin
import dev.avinlang.resilience.{RetryPolicy, retry}
import avin.time.millis

main()
  var attempts = 0
  val policy = RetryPolicy(maxAttempts = 5, initialDelay = millis(1))
  val reply: Result[string, string] = retry(policy, () ->
    attempts += 1
    if attempts < 3 then Err("busy") else Ok(s"answered on attempt $attempts"))
  println(reply)  // Ok(answered on attempt 3)
```

## Retrying

```text
class RetryPolicy(
    maxAttempts: int = 3,
    initialDelay: Duration = millis(100),
    maxDelay: Duration = seconds(10),
    multiplier: real = 2.0,
    jitter: real = 1.0,
    maxElapsed: Option[Duration] = None,
    clock: Clock = monotonic,
    pause: Pause = sleep,
    random: Uniform = uniform
)
  backoff(n: int) -> Duration
  delay(n: int) -> Duration
  run[T, E](body: () -> Result[T, E]) -> Result[T, E]
  run[T, E](retryable: (E) -> bool, body: () -> Result[T, E]) -> Result[T, E]

retry[T, E](policy: RetryPolicy, body: () -> Result[T, E]) -> Result[T, E]
retry[T, E](policy: RetryPolicy, retryable: (E) -> bool, body: () -> Result[T, E]) -> Result[T, E]
```

- **`retry` runs the work, and again after each `Err`**, until it answers `Ok`, the policy's last
  attempt is made, or the next wait would end too late. It answers the last result the work gave.
  At most `maxAttempts` attempts are made, the first included, and the first is always made.
- **Each retry waits longer than the one before.** The backoff before retry `n` (the first retry is
  `1`) is `initialDelay × multiplierⁿ⁻¹`, at most `maxDelay`:

  ```avin
  val policy = RetryPolicy(maxAttempts = 8, initialDelay = millis(50), maxDelay = seconds(1))
  policy.backoff(1)  // 50ms
  policy.backoff(2)  // 100ms
  policy.backoff(5)  // 800ms
  policy.backoff(6)  // 1s
  ```

- **A wait is its backoff less a random part of it**, so that many callers that failed together do
  not all come back together. `jitter` says how much may be taken off: `1.0`, the default, any of
  it, so a wait falls anywhere from zero to the backoff; `0.5` up to half; `0.0` none, every wait
  the backoff exactly. `delay(n)` is the wait before retry `n`.
- **Only the errors worth retrying are retried** where `retryable` is given. An error that will not
  pass by waiting is the answer at once:

  ```avin
  retry(policy, e -> e.status >= 500, () -> Err(Busy(403)))  // Err(Busy(403)), after one attempt
  ```

- **A retry is made only while there is time for it.** Where `maxElapsed` is given, a retry whose
  wait would end more than that long after the first attempt began is not made. Where the calling
  code runs under a deadline (`withDeadline`), a retry whose wait would not end before it is not
  made either.
- **What a policy refuses, it refuses where it is made**: a `maxAttempts` below one, a negative
  `initialDelay`, a `maxDelay` shorter than `initialDelay`, a `multiplier` below one or not finite,
  a `jitter` outside zero to one and a negative `maxElapsed` trap. So does a `backoff` or a `delay`
  of a retry counted below one.
- **A policy may be shared**: it is `Sendable` and holds nothing that changes, so many threads retry
  under one policy, each its own work.

## Circuit breaker

```text
class CircuitBreaker(
    failureThreshold: int = 5,
    openFor: Duration = seconds(30),
    trialCalls: int = 1,
    clock: Clock = monotonic,
    onChange: BreakerListener = (nothing)
)
  state -> BreakerState
  failures -> int
  call[T, E](body: () -> Result[T, E]) -> Result[T, BreakerError[E]]
  call[T, E](isFailure: (E) -> bool, body: () -> Result[T, E]) -> Result[T, BreakerError[E]]
  reset()
  trip()

data BreakerState
  Closed
  Open
  HalfOpen

data BreakerError[+E]
  BreakerOpen(retryIn: Duration)
  CallFailed(error: E)

type BreakerListener = @sendable (BreakerState, BreakerState) -> unit
```

```avin
import dev.avinlang.resilience.{BreakerOpen, CallFailed, CircuitBreaker}
import avin.time.seconds

charge(up: bool) -> Result[string, string] = if up then Ok("receipt") else Err("no answer")

pay(payments: CircuitBreaker, up: bool) -> string = payments.call(() -> charge(up)) match
  Ok(receipt) -> receipt
  Err(BreakerOpen(_)) -> "try later"
  Err(CallFailed(e)) -> s"declined: $e"

main()
  val payments = CircuitBreaker(failureThreshold = 2, openFor = seconds(30))
  println(pay(payments, false))  // declined: no answer
  println(pay(payments, false))  // declined: no answer
  println(payments.state)        // Open
  println(pay(payments, true))   // try later
```

- **Closed, every call is made**, and `failureThreshold` failures in a row open the breaker. A
  success clears the count. `failures` is the count while closed, and zero in any other state.
- **Open, no call is made**: `call` answers `Err(BreakerOpen(retryIn))` at once, `retryIn` being how
  long until a trial call is let through. This lasts for `openFor`.
- **Half open, trial calls decide.** Once `openFor` has passed, `trialCalls` calls are let through
  at once and the others are answered `BreakerOpen` with a `retryIn` of zero. A trial call that
  fails opens the breaker again for another `openFor`; once `trialCalls` trial calls have
  succeeded, it closes.
- **Every `Err` counts as a failure unless `isFailure` says otherwise.** An error it does not
  accept says the service answered, as a not-found does: it counts as a success, and is still the
  call's error, in `CallFailed`.
- **An outcome counts only in the state its call was let through in.** A call that began while the
  breaker was closed and ends after it opened counts neither way, and so does a call that ends
  without an outcome, cancelled by a deadline for one, which also frees its place as a trial call.
- **`reset` closes the breaker and `trip` opens it**, whatever it stands at: `trip` for `openFor`
  from now, to stop calls to a service known to be down.
- **`onChange` is told of every change of state**, the state left and the one entered, after the
  change and once the breaker is free, so it may log, count or read the breaker.
- **A `BreakerError` is an `Error`** where the call's error is one, a failed call's error being its
  cause, and it displays as `the circuit breaker is open` or `the call failed: ` and the error.
- **A breaker is shared**: it is `Sendable`, and many threads call through one breaker.
- A `failureThreshold` or `trialCalls` below one, and a negative `openFor`, trap.

## Rate limiter

```text
class RateLimiter(
    rate: int,
    per: Duration,
    burst: int = rate,
    maxKeys: int = 10000,
    clock: Clock = monotonic,
    pause: Pause = sleep
)
  admit(key: string) -> Result[unit, Duration]
  admit() -> Result[unit, Duration]
  acquire(key: string) -> bool
  acquire() -> bool
  size -> int
```

```avin
import dev.avinlang.resilience.RateLimiter
import avin.time.seconds

main()
  val outbound = RateLimiter(2, seconds(3600), burst = 3)
  println([outbound.admit("ann"), outbound.admit("ann"), outbound.admit("ann")])  // [Ok(()), Ok(()), Ok(())]
  println(outbound.admit("ann").isErr)                                            // true
  println(outbound.admit("bob"))                                                  // Ok(())

  val steady = RateLimiter(1000, seconds(1), burst = 1)
  var sent = 0
  for _ in 0 ..< 3
    if steady.acquire() then sent += 1
  println(sent)  // 3
```

- **Each key has a token bucket**: `burst` tokens to begin with and at most, filled again at `rate`
  tokens every `per`. A key may take `burst` tokens at once and `rate` every `per` after that. The
  forms without a key use the one bucket of the key `""`.
- **`admit` never waits**: it takes a token and answers `Ok`, or answers `Err` of how long until the
  next token comes.
- **`acquire` waits for a token** and answers `true` once it has one. Where the calling code runs
  under a deadline and the next token comes no sooner than the deadline, it answers `false` at once
  rather than wait for nothing. Waiters take no place in a queue: a token goes to the first to ask
  once it has come.
- **The memory held follows the keys in use.** A bucket full again is the same as a new one, so it
  may be forgotten. At most `maxKeys` buckets are held: making one more first forgets every bucket
  full again, and where none is, the one nearest to full. `size` is how many are held now.
- **A limiter is shared**: it is `Sendable`, and many threads take from one limiter.
- A `rate`, a `burst` or a `maxKeys` below one traps, and so does a `per` too short to give each of
  `rate` tokens a whole microsecond.

## Time of one's own

```text
type Clock = @sendable () -> Duration
type Pause = @sendable (Duration) -> unit
type Uniform = @sendable () -> real

uniform() -> real
```

Each piece reads the time through its `clock`, waits with its `pause` and draws its randomness from
its `random`: the monotonic clock, `threads.sleep` and the shared generator (`uniform`) unless given
others. A test gives its own, and drives a policy, a breaker or a limiter without waiting:

```avin
import dev.avinlang.resilience.{RetryPolicy, retry}
import avin.threads.Atomic
import avin.time.{Duration, seconds}

main()
  val time = Atomic(long(0))
  val policy = RetryPolicy(
    maxAttempts = 4,
    initialDelay = seconds(1),
    jitter = 0.0,
    clock = () -> Duration(time.load()),
    pause = d -> _ = time.add(d.micros)
  )
  val reply: Result[int, string] = retry(policy, () -> Err("down"))
  println(reply)                  // Err(down)
  println(Duration(time.load()))  // 7s
```

## Tests

`avin test .` runs the suite in `tests/`: every piece on time the tests set, what each refuses, the
edges of each, each used by several threads at once, and every example on this page.
