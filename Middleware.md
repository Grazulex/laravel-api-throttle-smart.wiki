# Middleware

The `throttle.smart` middleware is the primary way to apply rate limiting to your routes.

---

## Basic Usage

```php
// routes/api.php
Route::middleware(['auth:sanctum', 'throttle.smart'])->group(function () {
    Route::apiResource('users', UserController::class);
    Route::apiResource('orders', OrderController::class);
});
```

The middleware automatically:
- Resolves the authenticated user's plan
- Applies plan-specific rate limits
- Checks quota usage
- Adds rate limit headers to responses
- Returns 429 when limits are exceeded

---

## Middleware Registration

The middleware is automatically registered by the service provider as `throttle.smart`.

If you need to customize the alias:

```php
// app/Http/Kernel.php
protected $middlewareAliases = [
    // ...
    'throttle.smart' => \Grazulex\ThrottleSmart\Http\Middleware\ThrottleSmartMiddleware::class,
    'api.throttle' => \Grazulex\ThrottleSmart\Http\Middleware\ThrottleSmartMiddleware::class,
];
```

---

## Route Groups

### API Routes

```php
// All API routes with smart throttling
Route::middleware(['auth:sanctum', 'throttle.smart'])
    ->prefix('api')
    ->group(function () {
        Route::apiResource('users', UserController::class);
    });
```

### Specific Routes

```php
Route::middleware('throttle.smart')
    ->post('/api/orders', [OrderController::class, 'store']);
```

### Without Authentication

For unauthenticated routes, the middleware uses IP-based limiting:

```php
Route::middleware('throttle.smart')
    ->post('/api/contact', [ContactController::class, 'store']);
// Uses IP + default 'free' plan limits
```

---

## Combining with Laravel Throttle

You can use both Laravel's built-in throttle and ThrottleSmart:

```php
// Laravel's basic throttle for initial protection
// ThrottleSmart for plan-aware limiting
Route::middleware(['throttle:60,1', 'throttle.smart'])
    ->group(function () {
        // Routes
    });
```

---

## Conditional Application

### Using Middleware Groups

```php
// app/Http/Kernel.php
protected $middlewareGroups = [
    'api' => [
        // ...
        'throttle.smart',
    ],

    'api.internal' => [
        // No throttling for internal services
    ],
];
```

### Controller-Level

```php
class OrderController extends Controller
{
    public function __construct()
    {
        $this->middleware('throttle.smart')->only(['store', 'update']);
    }
}
```

---

## Request Lifecycle

1. **Bypass Check** - Is request from bypassed IP/user?
2. **Plan Resolution** - What plan does the user have?
3. **Rate Limit Check** - Is the user within limits?
4. **Quota Check** - Is quota available?
5. **Bandwidth Check** - Is daily bandwidth (`bandwidth_per_day_mb`) left?
6. **Concurrency Slot** - Reserve a `concurrent_requests` slot
7. **Threshold Events** - Fire warning events if approaching limits
8. **Process Request** - Execute the controller
9. **Add Headers** - Add rate limit headers to response
10. **Terminate** - After the response is sent, release the concurrency slot and add the response size to the daily bandwidth counter

---

## Response Headers

### Successful Request

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 58
X-RateLimit-Reset: 1706835600
X-RateLimit-Policy: 60;w=60
X-RateLimit-Plan: pro
X-Quota-Limit: 1000000
X-Quota-Remaining: 999542
X-Quota-Reset: 1709251200
```

### Rate Limited Response

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 45
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1706835600
Content-Type: application/json

{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please retry after 45 seconds.",
    "type": "rate_limit",
    "limit_type": "minute",
    "limit": 60,
    "retry_after": 45
  }
}
```

### Concurrent Limit Response

Returned when the plan's `concurrent_requests` slots are all in use (see [Plans & Quotas](Plans-and-Quotas#concurrent-requests)). The slot reserved by an allowed request is released by the middleware `terminate()` method once the response has been sent.

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 1
Content-Type: application/json

{
  "success": false,
  "error": {
    "code": "CONCURRENT_LIMIT_EXCEEDED",
    "message": "Too many concurrent requests. Please retry after 1 second.",
    "type": "rate_limit",
    "limit_type": "concurrent",
    "limit": 5,
    "retry_after": 1
  }
}
```

### Bandwidth Exceeded Response

Returned when the response sizes counted today have reached the plan's `bandwidth_per_day_mb` (see [Plans & Quotas](Plans-and-Quotas#daily-bandwidth)). `limit` and `used` are in bytes; `Retry-After` is the number of seconds until midnight.

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 3600
Content-Type: application/json

{
  "success": false,
  "error": {
    "code": "BANDWIDTH_EXCEEDED",
    "message": "Daily bandwidth quota exceeded. Please retry after 3600 seconds.",
    "type": "quota",
    "quota_type": "bandwidth",
    "limit": 104857600,
    "used": 104900000,
    "resets_at": "2026-11-20T00:00:00+00:00",
    "retry_after": 3600
  }
}
```

### Quota Exceeded Response

```http
HTTP/1.1 429 Too Many Requests
X-Quota-Limit: 100000
X-Quota-Remaining: 0
X-Quota-Reset: 1709251200
Content-Type: application/json

{
  "success": false,
  "error": {
    "code": "QUOTA_EXCEEDED",
    "message": "Monthly API quota exceeded. Quota resets on March 1, 2024.",
    "type": "quota",
    "quota_type": "monthly",
    "limit": 100000,
    "used": 100000,
    "resets_at": "2024-03-01T00:00:00+00:00"
  }
}
```

---

## Shadow Mode

Set `mode` to `shadow` (or `THROTTLE_SMART_MODE=shadow`) to evaluate the limits without enforcing them. See [Configuration](Configuration#mode-shadow-mode).

In shadow mode, the middleware:

- Evaluates and counts the rate limits, monthly quota, daily bandwidth and concurrent requests exactly as in `enforce` mode, so the counters reflect real traffic.
- Never returns a 429: a request that would have been rejected is passed to the controller.
- Writes one log entry per limit that would have rejected the request, on `shadow.log_channel` at `shadow.log_level` (default `warning`).
- Does not dispatch `RateLimitExceeded` or `QuotaExceeded`, and records the request as allowed in analytics, since it was served. `RateLimitApproaching` and `QuotaThresholdReached` are still dispatched when alerts are enabled.
- Adds the usual rate limit headers to the response (`X-RateLimit-Remaining` is then `0`).

Example log entry:

```
[2026-12-01 10:00:00] production.WARNING: Throttle shadow mode: request would have been limited. {"type":"rate_limit","key":"user:42","plan":"free","method":"GET","path":"/api/users","limit_type":"minute","limit":60,"retry_after":45}
```

| Context key | Description |
|-------------|-------------|
| `type` | Limit that was reached: `rate_limit`, `quota` (monthly), `bandwidth` (daily) or `concurrent` |
| `key` | `user:{id}` or `ip:{address}` |
| `plan` | Resolved plan |
| `method`, `path` | Request method and path |
| `limit_type`, `limit`, `retry_after` | For `rate_limit`: window that was exceeded (`second`, `minute`, `hour`, `day`), its limit and the seconds until it resets |
| `quota_type`, `limit`, `used` | For `quota`: `monthly`, the monthly limit and usage |
| `limit`, `used` | For `bandwidth`: the daily limit and usage, in bytes |
| `limit` | For `concurrent`: the `concurrent_requests` limit |

A logging failure is reported through the exception handler and never fails the request.

---

## Disable for Routes

### Using Configuration Bypass

```php
// config/throttle-smart.php
'bypass' => [
    'ips' => ['10.0.0.1'],  // Internal services
],
```

### Using Route Without Middleware

```php
// Routes without throttle.smart
Route::get('/health', fn() => 'ok');

// Routes with throttling
Route::middleware('throttle.smart')->group(function () {
    // ...
});
```

---

## Testing

```php
public function test_rate_limit_headers_are_present(): void
{
    $user = User::factory()->create(['plan' => 'pro']);

    $response = $this->actingAs($user)
        ->getJson('/api/users');

    $response->assertHeader('X-RateLimit-Limit', '300')
        ->assertHeader('X-RateLimit-Plan', 'pro');
}

public function test_returns_429_when_rate_limited(): void
{
    $user = User::factory()->create(['plan' => 'free']);

    // Exhaust the limit (60 requests for free plan)
    for ($i = 0; $i < 61; $i++) {
        $response = $this->actingAs($user)->getJson('/api/users');
    }

    $response->assertStatus(429)
        ->assertJsonPath('error.code', 'RATE_LIMIT_EXCEEDED');
}
```

---

## Next Steps

- [Plans & Quotas](Plans-and-Quotas) - Configure plan limits
- [Events](Events) - Hook into rate limit events
- [Testing](Testing) - Testing strategies
