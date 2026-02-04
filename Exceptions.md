# Exceptions

Laravel API Throttle Smart provides specific exceptions for different rate limiting scenarios.

---

## Available Exceptions

| Exception | When Thrown |
|-----------|-------------|
| `ThrottleSmartException` | Base exception class |
| `RateLimitExceededException` | Rate limit exceeded |
| `QuotaExceededException` | Quota exceeded |

---

## ThrottleSmartException

Base exception for all package exceptions.

```php
use Grazulex\ThrottleSmart\Exceptions\ThrottleSmartException;

try {
    // Rate limited operation
} catch (ThrottleSmartException $e) {
    // Handle any throttle-related exception
}
```

---

## RateLimitExceededException

Thrown when a rate limit is exceeded.

```php
use Grazulex\ThrottleSmart\Exceptions\RateLimitExceededException;

class RateLimitExceededException extends ThrottleSmartException
{
    public function __construct(
        public string $key,
        public string $limitType,  // 'minute', 'hour', 'day'
        public int $limit,
        public int $retryAfter,
    ) {
        parent::__construct("Rate limit exceeded for {$limitType}");
    }
}
```

### Throwing Manually

```php
use Grazulex\ThrottleSmart\Exceptions\RateLimitExceededException;

throw new RateLimitExceededException(
    key: 'user:123',
    limitType: 'minute',
    limit: 60,
    retryAfter: 45,
);
```

### Catching

```php
use Grazulex\ThrottleSmart\Exceptions\RateLimitExceededException;

try {
    $this->processRequest($request);
} catch (RateLimitExceededException $e) {
    return response()->json([
        'error' => 'Rate limit exceeded',
        'retry_after' => $e->retryAfter,
        'limit_type' => $e->limitType,
    ], 429);
}
```

---

## QuotaExceededException

Thrown when a quota is exceeded.

```php
use Grazulex\ThrottleSmart\Exceptions\QuotaExceededException;

class QuotaExceededException extends ThrottleSmartException
{
    public function __construct(
        public string $quotaType,  // 'daily', 'monthly'
        public int $limit,
        public int $used,
        public ?Carbon $resetsAt,
    ) {
        parent::__construct("Quota exceeded for {$quotaType}");
    }
}
```

### Throwing Manually

```php
use Grazulex\ThrottleSmart\Exceptions\QuotaExceededException;

throw new QuotaExceededException(
    quotaType: 'monthly',
    limit: 100000,
    used: 100000,
    resetsAt: now()->startOfMonth()->addMonth(),
);
```

---

## Exception Handler Integration

### Render as JSON

```php
// app/Exceptions/Handler.php
use Grazulex\ThrottleSmart\Exceptions\RateLimitExceededException;
use Grazulex\ThrottleSmart\Exceptions\QuotaExceededException;

public function register(): void
{
    $this->renderable(function (RateLimitExceededException $e, Request $request) {
        if ($request->expectsJson()) {
            return response()->json([
                'success' => false,
                'error' => [
                    'code' => 'RATE_LIMIT_EXCEEDED',
                    'message' => "Too many requests. Retry after {$e->retryAfter} seconds.",
                    'type' => $e->limitType,
                    'limit' => $e->limit,
                    'retry_after' => $e->retryAfter,
                ],
            ], 429, [
                'Retry-After' => $e->retryAfter,
            ]);
        }
    });

    $this->renderable(function (QuotaExceededException $e, Request $request) {
        if ($request->expectsJson()) {
            return response()->json([
                'success' => false,
                'error' => [
                    'code' => 'QUOTA_EXCEEDED',
                    'message' => "API quota exceeded. Resets on {$e->resetsAt->format('F j, Y')}.",
                    'type' => $e->quotaType,
                    'limit' => $e->limit,
                    'used' => $e->used,
                    'resets_at' => $e->resetsAt->toIso8601String(),
                ],
            ], 429, [
                'X-Quota-Reset' => $e->resetsAt->timestamp,
            ]);
        }
    });
}
```

---

## Custom Exception Responses

### Via Configuration

```php
// config/throttle-smart.php
'response' => [
    'status_code' => 429,
    'detailed_errors' => env('APP_DEBUG', false),
    'transformer' => App\Http\Transformers\RateLimitTransformer::class,
],
```

### Custom Transformer

```php
// app/Http/Transformers/RateLimitTransformer.php
namespace App\Http\Transformers;

use Illuminate\Http\JsonResponse;

class RateLimitTransformer
{
    public function rateLimitExceeded(array $data): JsonResponse
    {
        return response()->json([
            'status' => 'error',
            'code' => 'E_RATE_LIMITED',
            'data' => [
                'message' => $data['message'],
                'retry_in' => $data['retry_after'],
            ],
        ], 429);
    }

    public function quotaExceeded(array $data): JsonResponse
    {
        return response()->json([
            'status' => 'error',
            'code' => 'E_QUOTA_EXCEEDED',
            'data' => [
                'message' => $data['message'],
                'resets' => $data['resets_at'],
            ],
        ], 429);
    }
}
```

---

## Don't Report

Don't log rate limit exceptions to your error tracker:

```php
// app/Exceptions/Handler.php
use Grazulex\ThrottleSmart\Exceptions\ThrottleSmartException;

protected $dontReport = [
    ThrottleSmartException::class,
];

// Or more granular
protected $dontReport = [
    RateLimitExceededException::class,
];
```

---

## Testing Exceptions

```php
use Grazulex\ThrottleSmart\Exceptions\RateLimitExceededException;

public function test_rate_limit_exceeded_exception(): void
{
    $exception = new RateLimitExceededException(
        key: 'user:123',
        limitType: 'minute',
        limit: 60,
        retryAfter: 30,
    );

    $this->assertEquals('minute', $exception->limitType);
    $this->assertEquals(60, $exception->limit);
    $this->assertEquals(30, $exception->retryAfter);
}

public function test_api_returns_429_on_rate_limit(): void
{
    $user = User::factory()->create(['plan' => 'free']);

    // Exhaust rate limit
    for ($i = 0; $i < 61; $i++) {
        $this->actingAs($user)->getJson('/api/users');
    }

    $this->actingAs($user)
        ->getJson('/api/users')
        ->assertStatus(429)
        ->assertJsonPath('error.code', 'RATE_LIMIT_EXCEEDED');
}
```

---

## Next Steps

- [Testing](Testing) - Complete testing guide
- [Events](Events) - Handle events instead of exceptions
- [Best Practices](Best-Practices) - Error handling recommendations
