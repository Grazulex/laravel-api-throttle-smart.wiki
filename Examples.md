# Examples

Real-world examples of using Laravel API Throttle Smart.

---

## SaaS API with Plans

### Configuration

```php
// config/throttle-smart.php
return [
    'enabled' => true,
    'driver' => 'redis',

    'plans' => [
        'free' => [
            'label' => 'Free Tier',
            'requests_per_minute' => 60,
            'requests_per_hour' => 500,
            'requests_per_day' => 5000,
            'requests_per_month' => 100000,
        ],
        'starter' => [
            'label' => 'Starter ($29/mo)',
            'requests_per_minute' => 200,
            'requests_per_hour' => 3000,
            'requests_per_day' => 30000,
            'requests_per_month' => 500000,
        ],
        'growth' => [
            'label' => 'Growth ($99/mo)',
            'requests_per_minute' => 500,
            'requests_per_hour' => 10000,
            'requests_per_day' => 100000,
            'requests_per_month' => 2000000,
        ],
        'enterprise' => [
            'label' => 'Enterprise (Custom)',
            'requests_per_minute' => 2000,
            'requests_per_month' => null,
        ],
    ],
];
```

### Routes

```php
// routes/api.php
Route::middleware(['auth:sanctum', 'throttle.smart'])->group(function () {
    // Standard API routes
    Route::apiResource('projects', ProjectController::class);
    Route::apiResource('tasks', TaskController::class);

    // Webhook endpoints (different limits)
    Route::post('/webhooks/incoming', [WebhookController::class, 'handle']);
});
```

### User Model

```php
class User extends Authenticatable
{
    public function subscription()
    {
        return $this->hasOne(Subscription::class);
    }

    public function getPlanAttribute(): string
    {
        return $this->subscription?->plan ?? 'free';
    }
}
```

---

## E-Commerce API

### Stricter Limits for Sensitive Endpoints

```php
// config/throttle-smart.php
'endpoints' => [
    // Login protection
    'POST /api/auth/login' => [
        'requests_per_minute' => 5,
        'requests_per_hour' => 20,
        'scope' => 'ip',
    ],
    // Cart abuse prevention
    'POST /api/cart/add' => [
        'requests_per_minute' => 30,
    ],
    // Checkout protection
    'POST /api/checkout' => [
        'requests_per_minute' => 5,
        'requests_per_hour' => 20,
    ],
    // Search flood prevention
    'GET /api/products/search' => [
        'requests_per_minute' => 60,
    ],
],
```

### Inventory Check Before Rate Limit

```php
class CheckoutController extends Controller
{
    public function store(Request $request)
    {
        // Check rate limit status first
        $limits = ThrottleSmart::getLimits($request->user());

        if ($limits->minute['remaining'] < 3) {
            // User is close to limit - check cart validity
            if (!$this->cartService->isValid($request->user())) {
                return response()->json([
                    'error' => 'Please review your cart before checkout',
                ], 400);
            }
        }

        // Process checkout
        return $this->processCheckout($request);
    }
}
```

---

## Multi-Tenant Application

### Team-Based Scoping

```php
// config/throttle-smart.php
'key_resolver' => [
    'primary' => 'team',
    'fallback' => 'ip',
],

'plans' => [
    'team_free' => ['requests_per_minute' => 100],
    'team_pro' => ['requests_per_minute' => 500],
    'team_enterprise' => ['requests_per_minute' => 2000],
],
```

### Custom Team Plan Resolution

```php
// AppServiceProvider
ThrottleSmart::resolvePlanUsing(function ($request) {
    $user = $request->user();

    if (!$user || !$user->team) {
        return 'team_free';
    }

    return 'team_' . ($user->team->subscription?->plan ?? 'free');
});
```

---

## Mobile App Backend

### Token Bucket for Sync Bursts

```php
// config/throttle-smart.php
'token_bucket' => [
    'enabled' => true,
],

'plans' => [
    'mobile_free' => [
        'requests_per_minute' => 120,
        'burst_size' => 30,       // Allow sync bursts
        'burst_refill_rate' => 2, // 2 tokens/sec
    ],
    'mobile_premium' => [
        'requests_per_minute' => 300,
        'burst_size' => 60,
        'burst_refill_rate' => 5,
    ],
],
```

### Sync Endpoint

```php
class SyncController extends Controller
{
    #[QuotaCost(0)] // Don't count sync against quota
    public function sync(Request $request)
    {
        // Mobile app syncs many items at once
        // Token bucket allows the burst

        return response()->json([
            'synced' => $this->syncService->sync($request->user()),
        ]);
    }
}
```

---

## Public API with Keys

### API Key Based Limits

```php
// Custom plan resolver
ThrottleSmart::resolvePlanUsing(function ($request) {
    $apiKey = $request->header('X-API-Key');

    if (!$apiKey) {
        return 'public_anonymous';
    }

    $key = ApiKey::where('key', hash('sha256', $apiKey))->first();

    if (!$key) {
        return 'public_anonymous';
    }

    return $key->plan;
});

// Custom key resolver
ThrottleSmart::resolveKeyUsing(function ($request) {
    $apiKey = $request->header('X-API-Key');

    if ($apiKey) {
        return 'apikey:' . hash('sha256', $apiKey);
    }

    return 'ip:' . $request->ip();
});
```

### Plans

```php
'plans' => [
    'public_anonymous' => [
        'requests_per_minute' => 10,
        'requests_per_day' => 100,
    ],
    'public_free' => [
        'requests_per_minute' => 60,
        'requests_per_day' => 1000,
    ],
    'public_pro' => [
        'requests_per_minute' => 300,
        'requests_per_day' => 10000,
    ],
],
```

---

## Webhook Receiver

### Handling External Webhooks

```php
class WebhookController extends Controller
{
    public function handle(Request $request, string $provider)
    {
        // Validate webhook signature first (before rate limit check)
        if (!$this->validateSignature($request, $provider)) {
            return response()->json(['error' => 'Invalid signature'], 401);
        }

        // Different limits per provider
        $key = "webhook:{$provider}:" . $request->ip();
        $limits = $this->getProviderLimits($provider);

        // Manual rate check for webhooks
        $check = ThrottleSmart::forKey($key)->check($limits);

        if (!$check['allowed']) {
            // Queue webhook for later processing
            WebhookJob::dispatch($request->all())->delay(
                now()->addSeconds($check['retry_after'])
            );

            return response()->json(['status' => 'queued'], 202);
        }

        // Process webhook
        return $this->processWebhook($request, $provider);
    }
}
```

---

## GraphQL API

### Query Complexity Limits

```php
class GraphQLMiddleware
{
    public function handle(Request $request, Closure $next)
    {
        // Calculate query cost
        $cost = $this->calculateQueryCost($request->input('query'));

        // Check if user can afford this query
        $quota = ThrottleSmart::getQuota($request->user());

        if ($quota->monthly['remaining'] < $cost) {
            return response()->json([
                'errors' => [[
                    'message' => 'Quota exceeded',
                    'extensions' => [
                        'cost' => $cost,
                        'remaining' => $quota->monthly['remaining'],
                    ],
                ]],
            ], 429);
        }

        // Consume based on cost
        ThrottleSmart::consume($cost);

        return $next($request);
    }

    private function calculateQueryCost(string $query): int
    {
        // Simple cost calculation
        $cost = 1;
        $cost += substr_count($query, '{') * 2;
        $cost += substr_count(strtolower($query), 'connection') * 5;

        return min($cost, 100);
    }
}
```

---

## Internal Microservices

### Service-to-Service Limits

```php
// config/throttle-smart.php
'plans' => [
    'internal_service' => [
        'requests_per_minute' => null, // Unlimited
    ],
],

'bypass' => [
    'ips' => [
        '10.0.0.0/8',     // Internal network
        '172.16.0.0/12',
    ],
],
```

### Service Authentication

```php
ThrottleSmart::resolvePlanUsing(function ($request) {
    // Internal service token
    if ($request->header('X-Service-Token') === config('services.internal_token')) {
        return 'internal_service';
    }

    // Normal user resolution
    return $request->user()?->plan ?? 'free';
});
```

---

## Next Steps

- [Best Practices](Best-Practices) - Production recommendations
- [Configuration](Configuration) - Full configuration reference
- [Testing](Testing) - Test these scenarios
