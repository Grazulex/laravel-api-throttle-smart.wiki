# Configuration

Complete reference for all configuration options in `config/throttle-smart.php`.

---

## Enable/Disable

```php
'enabled' => env('THROTTLE_SMART_ENABLED', true),
```

Set to `false` to completely bypass all rate limiting.

---

## Storage Driver

```php
'driver' => env('THROTTLE_SMART_DRIVER', 'cache'),
```

Available drivers:
- `cache` - Uses Laravel's cache system (default)
- `redis` - Direct Redis connection with Lua scripts
- `database` - Database-backed storage

See [Storage Drivers](Storage-Drivers) for detailed configuration.

---

## Driver Configuration

```php
'drivers' => [
    'redis' => [
        'connection' => env('THROTTLE_SMART_REDIS_CONNECTION', 'default'),
        'prefix' => 'throttle:',
        'use_lua' => true, // Atomic operations with Lua scripts
    ],
    'cache' => [
        'store' => env('THROTTLE_SMART_CACHE_STORE', 'default'),
        'prefix' => 'throttle:',
    ],
    'database' => [
        'connection' => env('DB_CONNECTION'),
        'table' => 'rate_limits',
        'quota_table' => 'api_quotas',
        'analytics_table' => 'api_rate_limit_analytics',
    ],
],
```

---

## Plan Definitions

Define rate limits for each subscription plan:

```php
'plans' => [
    'free' => [
        'label' => 'Free Plan',
        'requests_per_second' => 5,
        'requests_per_minute' => 60,
        'requests_per_hour' => 500,
        'requests_per_day' => 5000,
        'requests_per_month' => 100000,
        'burst_size' => 10,
        'burst_refill_rate' => 1,
        'concurrent_requests' => 5,
        'bandwidth_per_day_mb' => 100,
    ],

    'pro' => [
        'label' => 'Pro Plan',
        'requests_per_second' => 20,
        'requests_per_minute' => 300,
        'requests_per_hour' => 5000,
        'requests_per_day' => 50000,
        'requests_per_month' => 1000000,
        'burst_size' => 50,
        'burst_refill_rate' => 5,
        'concurrent_requests' => 20,
        'bandwidth_per_day_mb' => 1000,
    ],

    'enterprise' => [
        'label' => 'Enterprise Plan',
        'requests_per_second' => 100,
        'requests_per_minute' => 1000,
        'requests_per_hour' => 20000,
        'requests_per_day' => 200000,
        'requests_per_month' => null, // Unlimited
        'burst_size' => 200,
        'burst_refill_rate' => 20,
        'concurrent_requests' => 100,
        'bandwidth_per_day_mb' => null, // Unlimited
    ],

    'internal' => [
        'label' => 'Internal Services',
        'requests_per_minute' => null, // No limit
        'requests_per_month' => null,
    ],
],
```

Use `null` for unlimited.

---

## Default Plan

```php
'default_plan' => 'free',
```

Plan used when user has no plan attribute or for unauthenticated requests.

---

## Plan Resolver

How to determine a user's plan:

```php
'plan_resolver' => [
    'type' => 'attribute',    // 'attribute', 'method', or 'callback'
    'attribute' => 'plan',    // For 'attribute' type
    'method' => 'getApiPlan', // For 'method' type
],
```

### Attribute (Default)
Reads from `$user->plan`.

### Method
Calls `$user->getApiPlan()`.

### Callback
Use a custom resolver:

```php
// In AppServiceProvider
ThrottleSmart::resolvePlanUsing(function ($request) {
    $user = $request->user();
    return $user?->subscription?->plan ?? 'free';
});
```

---

## Key Resolver (Scoping)

How to scope rate limits:

```php
'key_resolver' => [
    'primary' => 'user',      // 'user', 'team', 'tenant', 'ip'
    'fallback' => 'ip',       // Fallback for unauthenticated
    'include_route' => true,  // Include route in key
],
```

### Scoping Options

| Value | Key Format |
|-------|------------|
| `user` | `user:{user_id}` |
| `team` | `team:{team_id}` |
| `tenant` | `tenant:{tenant_id}` |
| `ip` | `ip:{ip_address}` |

---

## Per-Endpoint Overrides

Override limits for specific endpoints:

```php
'endpoints' => [
    'POST /api/*/login' => [
        'requests_per_minute' => 5,
        'requests_per_hour' => 20,
        'scope' => 'ip',
    ],
    'POST /api/*/register' => [
        'requests_per_minute' => 3,
        'requests_per_hour' => 10,
        'scope' => 'ip',
    ],
    'POST /api/*/password/reset' => [
        'requests_per_minute' => 3,
        'scope' => 'ip',
    ],
],
```

---

## Sliding Window

```php
'sliding_window' => [
    'enabled' => true,
    'precision' => 1, // Sub-window precision
],
```

See [Rate Limiting Algorithms](Rate-Limiting-Algorithms) for details.

---

## Token Bucket

```php
'token_bucket' => [
    'enabled' => true,
    'initial_tokens' => null, // Start with full bucket
],
```

See [Rate Limiting Algorithms](Rate-Limiting-Algorithms) for details.

---

## Quota Configuration

```php
'quotas' => [
    'enabled' => true,
    'reset_day' => 1,           // Day of month to reset
    'reset_timezone' => 'UTC',
    'grace_period' => 0,        // Days after quota exceeded
    'grace_percentage' => 0,    // Extra percentage allowed
],
```

---

## Response Configuration

```php
'response' => [
    'status_code' => 429,
    'detailed_errors' => env('APP_DEBUG', false),
    'transformer' => null, // Custom response transformer class
],
```

When `detailed_errors` is true, responses include plan information and upgrade URL.

---

## Headers Configuration

```php
'headers' => [
    'enabled' => true,
    'rate_limit' => [
        'limit' => 'X-RateLimit-Limit',
        'remaining' => 'X-RateLimit-Remaining',
        'reset' => 'X-RateLimit-Reset',
        'policy' => 'X-RateLimit-Policy',
    ],
    'quota' => [
        'enabled' => true,
        'limit' => 'X-Quota-Limit',
        'remaining' => 'X-Quota-Remaining',
        'reset' => 'X-Quota-Reset',
    ],
    'retry_after' => [
        'enabled' => true,
        'format' => 'seconds', // 'seconds' or 'http-date'
    ],
    'plan' => [
        'enabled' => true,
        'header' => 'X-RateLimit-Plan',
    ],
],
```

---

## Bypass Configuration

```php
'bypass' => [
    'ips' => [
        '127.0.0.1',
        '::1',
    ],
    'api_keys' => [],
    'users' => [
        'ids' => [],
        'attribute' => null, // e.g., 'is_admin'
    ],
],
```

---

## Alerts Configuration

```php
'alerts' => [
    'enabled' => env('THROTTLE_SMART_ALERTS', false),
    'thresholds' => [
        'warning' => 80,   // Percentage
        'critical' => 95,
    ],
    'channels' => ['slack', 'mail'],
    'cooldown' => 15, // Minutes between alerts
    'notify' => [
        'user' => true,
        'admin' => false,
    ],
],
```

---

## Analytics Configuration

```php
'analytics' => [
    'enabled' => env('THROTTLE_SMART_ANALYTICS', false),
    'driver' => 'database',
    'track' => [
        'requests' => true,
        'limited' => true,
        'quota_usage' => true,
        'bandwidth' => false,
    ],
    'retention' => 90, // Days
    'aggregation' => 'hourly', // 'hourly' or 'daily'
],
```

---

## Cache Configuration

```php
'cache' => [
    'plans' => [
        'enabled' => true,
        'ttl' => 300, // 5 minutes
    ],
],
```

Cache plan configurations to reduce database lookups.

---

## Next Steps

- [Storage Drivers](Storage-Drivers) - Configure your storage backend
- [Plans & Quotas](Plans-and-Quotas) - Deep dive into plan configuration
- [Rate Limiting Algorithms](Rate-Limiting-Algorithms) - Choose the right algorithm
