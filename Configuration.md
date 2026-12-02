# Configuration

Complete reference for all configuration options in `config/throttle-smart.php`.

---

## Enable/Disable

```php
'enabled' => env('THROTTLE_SMART_ENABLED', true),
```

Set to `false` to completely bypass all rate limiting.

---

## Mode (Shadow Mode)

```php
'mode' => env('THROTTLE_SMART_MODE', 'enforce'),

'shadow' => [
    'log_channel' => env('THROTTLE_SMART_SHADOW_LOG_CHANNEL'),       // null = default log channel
    'log_level' => env('THROTTLE_SMART_SHADOW_LOG_LEVEL', 'warning'), // PSR-3 level
],
```

| Mode | Behavior |
|------|----------|
| `enforce` (default) | Requests over a limit are rejected with a 429. |
| `shadow` | Every limit is evaluated and counted as usual, but a request that would have been rejected is logged and served normally. |

Use shadow mode to try new limits in production without blocking real clients: deploy the new plan limits with `THROTTLE_SMART_MODE=shadow`, watch the logs, then switch back to `enforce`. See [Middleware](Middleware#shadow-mode) for the logged data.

An invalid `log_level` falls back to `warning`.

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

### How patterns are matched

- A key is `"METHOD /path"` or just `"/path"` (any HTTP method).
- Several methods can be listed with a pipe: `'GET|POST /api/reports/*'`. `*` matches any method.
- The path is compared to the request path with `Str::is()`, so `*` is a wildcard. Leading and trailing slashes are ignored.
- Patterns are checked in the order they are declared; the **first match wins**.

### How limits are applied

- Supported keys: `requests_per_second`, `requests_per_minute`, `requests_per_hour`, `requests_per_day`.
- Windows set in the override replace the plan limits for that window. Windows not set (or set to `null`) keep the plan limits and the shared plan counters.
- Overridden windows use their own counters, dedicated to the matching pattern, so traffic on the endpoint does not consume the plan counters for those windows, and vice versa.
- Monthly quotas are not affected by endpoint overrides.

### Scope

| Value | Counter scoped by |
|-------|-------------------|
| `ip` | Client IP address, even for authenticated users |
| `user` | Authenticated user, falling back to the IP address |
| *(not set)* | Same key as the plan limits (custom key resolver, user, then IP) |

Overrides are applied by the `throttle.smart` middleware (through `ThrottleSmart::getLimits()`) and by `ThrottleSmart::wouldLimit($request)`.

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

## Concurrency Configuration

```php
'concurrency' => [
    'ttl' => env('THROTTLE_SMART_CONCURRENCY_TTL', 60),  // Seconds
],
```

The middleware enforces each plan's `concurrent_requests` limit: it reserves a slot before the request runs and releases it once the response has been sent. `ttl` is a safety net: a slot that is never released (crashed or killed worker) expires after this many seconds. Keep it above your longest request duration, otherwise a long request loses its slot early and the limit is under-counted. See [Plans & Quotas](Plans-and-Quotas#concurrent-requests).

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
    'cooldown' => 15, // Minutes between identical alerts (0 = no deduplication)
    'store' => env('THROTTLE_SMART_ALERTS_STORE'), // Cache store for the cooldown (null = default)
    'send_notifications' => env('THROTTLE_SMART_ALERTS_NOTIFICATIONS', false),
    'notify' => [
        'user' => true,
        'admin' => false,
    ],
    'mail' => [
        'to' => env('THROTTLE_SMART_ALERTS_MAIL_TO'), // Admin addresses (array or comma separated)
    ],
    'slack' => [
        'webhook_url' => env('THROTTLE_SMART_ALERTS_SLACK_WEBHOOK'),
    ],
],
```

| Option | Description |
|--------|-------------|
| `enabled` | Dispatch `RateLimitApproaching` and `QuotaThresholdReached` once the `warning` threshold is reached. |
| `thresholds` | Percentages for the `warning` and `critical` levels. |
| `cooldown` | Minutes during which the same alert is not dispatched again. An alert is identified by the user, the limit (minute rate limit or monthly quota) and the level, so reaching `critical` still fires during the cooldown of a `warning` alert. `0` dispatches on every request above the threshold. |
| `store` | Cache store holding the cooldown entries. Use a shared store (redis, database...) when several servers handle the traffic. |
| `send_notifications` | When `true`, the built-in listener delivers the alerts through `channels`. Off by default: the events are dispatched either way, for your own listeners. |
| `channels` | Delivery channels used by the built-in listener: `mail` and/or `slack`. |
| `notify.user` | Mail the alert to the `email` attribute of the user (`mail` channel). |
| `notify.admin` | Mail the alert to `mail.to` (`mail` channel) and post it to `slack.webhook_url` (`slack` channel). |

Mails are sent one per recipient with Laravel's mailer, Slack messages through an [incoming webhook](https://api.slack.com/messaging/webhooks). A delivery failure is reported to the exception handler and never fails the request. See [Events](Events#built-in-notifications).

---

## Analytics Configuration

```php
'analytics' => [
    'enabled' => env('THROTTLE_SMART_ANALYTICS', false),
    'driver' => 'database',
    'track' => [
        'requests' => true,     // Requests that were allowed
        'limited' => true,      // Requests rejected by a rate limit
        'quota_usage' => true,  // Requests rejected because the quota is exceeded
        'bandwidth' => false,   // Not recorded in analytics yet (the daily bandwidth quota is enforced regardless)
    ],
    'retention' => 90, // Days
    'aggregation' => 'hourly', // 'hourly' or 'daily'
],
```

When `enabled` is `true`, the `throttle.smart` middleware records every request it handles once the throttling decision is made, by calling `recordAnalytics()` on the active storage driver:

| Outcome | Controlled by | Recorded as limited |
|---------|---------------|---------------------|
| Request allowed | `track.requests` | No |
| Rejected by a rate limit (429) | `track.limited` | Yes |
| Rejected because the quota is exceeded (429) | `track.quota_usage` | Yes |

Each record contains the rate limit key (`user:{id}` or `ip:{address}`, or the value of a custom key resolver), the resolved plan and the endpoint as `METHOD /route/uri` (for example `GET /api/users/{user}`; the request path is used when no route is matched).

Notes:

- Bypassed requests and requests handled while throttling is disabled are not recorded.
- Analytics are stored by the storage driver selected in `driver`: the `database` driver writes to the `analytics_table`, the `redis` driver keeps hourly counters, and the `cache` driver does not persist analytics.
- A failure while recording (for example a missing analytics table) is reported through the exception handler and never fails the request.
- You can check whether an outcome is tracked with `ThrottleSmart::shouldTrackAnalytics('allowed')` (`'allowed'`, `'rate_limited'` or `'quota_exceeded'`).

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
