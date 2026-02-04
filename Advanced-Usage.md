# Advanced Usage

Advanced techniques and customizations for Laravel API Throttle Smart.

---

## Custom Plan Resolver

Resolve plans from complex business logic:

```php
use Grazulex\ThrottleSmart\Facades\ThrottleSmart;

// In AppServiceProvider
public function boot(): void
{
    ThrottleSmart::resolvePlanUsing(function ($request) {
        $user = $request->user();

        if (!$user) {
            return $this->resolveGuestPlan($request);
        }

        // Check for temporary upgrades
        if ($upgrade = $user->temporaryUpgrade()->active()->first()) {
            return $upgrade->plan;
        }

        // Check subscription
        if ($subscription = $user->subscription) {
            return $subscription->plan;
        }

        // Check team plan
        if ($user->team && $user->team->plan) {
            return $user->team->plan;
        }

        return 'free';
    });
}

private function resolveGuestPlan($request): string
{
    // Stricter limits for suspected bots
    if ($this->isSuspectedBot($request)) {
        return 'restricted';
    }

    return 'guest';
}
```

---

## Custom Key Resolver

Implement complex scoping strategies:

```php
ThrottleSmart::resolveKeyUsing(function ($request) {
    $user = $request->user();

    // API key based scoping
    if ($apiKey = $request->header('X-API-Key')) {
        return "apikey:" . hash('sha256', $apiKey);
    }

    // Multi-tenant: scope by organization
    if ($user && $user->organization_id) {
        return "org:{$user->organization_id}";
    }

    // Per-user scoping
    if ($user) {
        return "user:{$user->id}";
    }

    // Session-based for guests
    if ($sessionId = $request->session()?->getId()) {
        return "session:{$sessionId}";
    }

    // Fallback to IP
    return "ip:{$request->ip()}";
});
```

---

## Per-Route Rate Limits with Attributes

Use PHP 8 attributes for endpoint-specific limits:

```php
use Grazulex\ThrottleSmart\Attributes\RateLimit;
use Grazulex\ThrottleSmart\Attributes\QuotaCost;

class ApiController extends Controller
{
    // Override plan limits for this endpoint
    #[RateLimit(perMinute: 10, perHour: 100)]
    public function sensitiveAction(Request $request)
    {
        // This endpoint has stricter limits
    }

    // This endpoint costs more quota
    #[QuotaCost(10)]
    public function expensiveOperation(Request $request)
    {
        // Consumes 10 quota units
    }

    // Combined attributes
    #[RateLimit(perMinute: 5)]
    #[QuotaCost(50)]
    public function veryExpensiveOperation(Request $request)
    {
        // Strict rate limit + high quota cost
    }
}
```

---

## Dynamic Limits Based on Context

Adjust limits based on request context:

```php
// In middleware or service provider
ThrottleSmart::resolvePlanUsing(function ($request) {
    $user = $request->user();
    $plan = $user?->plan ?? 'free';

    // Higher limits during off-peak
    if ($this->isOffPeakHours()) {
        return "{$plan}_offpeak";
    }

    // Lower limits during incidents
    if (Cache::get('system_under_load')) {
        return "{$plan}_restricted";
    }

    // Higher limits for premium endpoints
    if (str_starts_with($request->path(), 'api/premium/')) {
        return "{$plan}_premium";
    }

    return $plan;
});

// Define dynamic plans
'plans' => [
    'pro' => ['requests_per_minute' => 300],
    'pro_offpeak' => ['requests_per_minute' => 600],
    'pro_restricted' => ['requests_per_minute' => 100],
    'pro_premium' => ['requests_per_minute' => 500],
],
```

---

## Hierarchical Rate Limits

Implement organization → team → user limits:

```php
class HierarchicalRateLimiter
{
    public function check(Request $request): bool
    {
        $user = $request->user();

        // Check organization limit first
        if ($user->organization_id) {
            if (!$this->checkOrgLimit($user->organization)) {
                return false;
            }
        }

        // Check team limit
        if ($user->team_id) {
            if (!$this->checkTeamLimit($user->team)) {
                return false;
            }
        }

        // Check user limit
        return $this->checkUserLimit($user);
    }

    private function checkOrgLimit(Organization $org): bool
    {
        $key = "org:{$org->id}";
        $limit = $org->api_limit ?? 100000;

        return ThrottleSmart::getRemaining($org, 'day') > 0;
    }
}
```

---

## Webhook Rate Limiting

Special handling for webhooks:

```php
// routes/api.php
Route::middleware(['webhook.throttle'])
    ->post('/webhooks/{provider}', [WebhookController::class, 'handle']);

// Custom middleware
class WebhookThrottleMiddleware
{
    public function handle(Request $request, Closure $next)
    {
        $provider = $request->route('provider');
        $signature = $request->header('X-Webhook-Signature');

        // Different limits per provider
        $limits = [
            'stripe' => 1000,
            'github' => 500,
            'slack' => 100,
        ];

        $key = "webhook:{$provider}:" . hash('sha256', $signature ?? $request->ip());
        $limit = $limits[$provider] ?? 100;

        $manager = app(ThrottleSmartManager::class);

        // Use custom check
        if ($manager->wouldLimit($request)) {
            return response()->json(['error' => 'Webhook rate limited'], 429);
        }

        return $next($request);
    }
}
```

---

## Cost-Based Rate Limiting

Charge different costs for different operations:

```php
class CostBasedLimiter
{
    private array $costs = [
        'GET' => 1,
        'POST' => 2,
        'PUT' => 2,
        'DELETE' => 3,
        'export' => 10,
        'import' => 20,
        'report' => 50,
    ];

    public function getCost(Request $request): int
    {
        // Check for expensive operations
        if (str_contains($request->path(), '/export')) {
            return $this->costs['export'];
        }

        if (str_contains($request->path(), '/report')) {
            return $this->costs['report'];
        }

        return $this->costs[$request->method()] ?? 1;
    }
}

// Usage in middleware
$cost = app(CostBasedLimiter::class)->getCost($request);
ThrottleSmart::consume($cost);
```

---

## Circuit Breaker Integration

Combine with circuit breaker for resilience:

```php
use Stancl\Tenancy\Facades\Tenancy;

class ResilientApiMiddleware
{
    public function handle(Request $request, Closure $next)
    {
        $user = $request->user();
        $circuitKey = "circuit:user:{$user->id}";

        // Check if circuit is open (user is problematic)
        if (Cache::get($circuitKey) === 'open') {
            return response()->json([
                'error' => 'Service temporarily unavailable for your account',
            ], 503);
        }

        // Normal rate limiting
        if (ThrottleSmart::wouldLimit($request)) {
            // Track consecutive rate limits
            $violations = Cache::increment("violations:user:{$user->id}");

            // Open circuit after 10 violations
            if ($violations >= 10) {
                Cache::put($circuitKey, 'open', now()->addMinutes(5));
            }

            return response()->json(['error' => 'Rate limited'], 429);
        }

        // Reset violations on success
        Cache::forget("violations:user:{$user->id}");

        return $next($request);
    }
}
```

---

## Distributed Rate Limiting

For microservices architecture:

```php
// Shared Redis instance across services
'drivers' => [
    'redis' => [
        'connection' => 'shared_redis',
        'prefix' => 'global:throttle:',
        'use_lua' => true,
    ],
],

// In each service
ThrottleSmart::resolveKeyUsing(function ($request) {
    $user = $request->user();
    $service = config('app.service_name');

    // Global user limit across all services
    return "global:user:{$user->id}";

    // Or per-service limits
    return "{$service}:user:{$user->id}";
});
```

---

## Graceful Degradation

Degrade gracefully under load:

```php
class GracefulDegradationMiddleware
{
    public function handle(Request $request, Closure $next)
    {
        $limits = ThrottleSmart::getLimits($request->user());

        // Approaching limit - suggest caching
        if ($limits->minute['remaining'] < 10) {
            return $next($request)->withHeaders([
                'X-Suggest-Cache' => 'true',
                'X-Cache-TTL' => '300',
            ]);
        }

        // Very close to limit - return cached if available
        if ($limits->minute['remaining'] < 3) {
            $cacheKey = $this->getCacheKey($request);
            if ($cached = Cache::get($cacheKey)) {
                return response()->json($cached)->withHeaders([
                    'X-Served-From' => 'cache',
                ]);
            }
        }

        return $next($request);
    }
}
```

---

## Next Steps

- [Best Practices](Best-Practices) - Production recommendations
- [Examples](Examples) - Real-world examples
- [Testing](Testing) - Testing advanced scenarios
