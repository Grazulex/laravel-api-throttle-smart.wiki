# Plans & Quotas

Configure subscription plans with different rate limits and API quotas.

---

## Plan Structure

Each plan defines limits for multiple time windows:

```php
// config/throttle-smart.php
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
],
```

### Limit Types

| Limit | Description |
|-------|-------------|
| `requests_per_second` | Maximum requests per second |
| `requests_per_minute` | Maximum requests per minute |
| `requests_per_hour` | Maximum requests per hour |
| `requests_per_day` | Maximum requests per 24 hours |
| `requests_per_month` | Monthly quota limit |
| `burst_size` | Token bucket capacity |
| `burst_refill_rate` | Tokens per second refill |
| `concurrent_requests` | Simultaneous request limit |
| `bandwidth_per_day_mb` | Daily response size limit (MB), see [Daily Bandwidth](#daily-bandwidth) |

Use `null` for unlimited.

---

## Concurrent Requests

`concurrent_requests` caps how many requests of the same key (user, IP or custom key from `resolveKeyUsing()`) may run at the same time:

1. Once the rate limits and the quota pass, the middleware reserves a slot.
2. When all slots are taken, the request is rejected with a `429` (`CONCURRENT_LIMIT_EXCEEDED`, `Retry-After: 1`) and a `RateLimitExceeded` event with `limitType` set to `concurrent`.
3. The slot is released in the middleware `terminate()` step, after the response has been sent (or right away if the request throws).
4. A slot that is never released (crashed or killed worker) expires after `concurrency.ttl` seconds (60 by default). See [Configuration](Configuration#concurrency-configuration).

```php
'plans' => [
    'free' => ['concurrent_requests' => 5],
    'pro' => ['concurrent_requests' => 20],
    'internal' => ['concurrent_requests' => null],  // Not limited
],
```

Use `null` (or `0`) to disable the limit. The built-in `redis`, `cache` and `database` drivers support it. A custom driver must also implement `ConcurrencyStoreInterface`, otherwise the limit is not enforced (see [Storage Drivers](Storage-Drivers#custom-drivers)).

Check the number of in-flight requests:

```php
ThrottleSmart::getConcurrentRequests($user);  // 3
```

---

## Daily Bandwidth

`bandwidth_per_day_mb` caps the size of the response bodies sent to the same key (user, IP or custom key from `resolveKeyUsing()`) per day. 1 MB is 1,048,576 bytes.

1. Once the rate limits and the request quota pass, the middleware checks the bandwidth used today. When it has reached the limit, the request is rejected with a `429` (`BANDWIDTH_EXCEEDED`, `Retry-After` set to the seconds left until midnight) and a `QuotaExceeded` event with `quotaType` set to `bandwidth` (authenticated users only).
2. Otherwise the request runs, and the size of its response is added to today's counter in the middleware `terminate()` step, after the response has been sent.
3. The counter starts again at midnight (application timezone).

```php
'plans' => [
    'free' => ['bandwidth_per_day_mb' => 100],
    'pro' => ['bandwidth_per_day_mb' => 1000],
    'enterprise' => ['bandwidth_per_day_mb' => null],  // Not limited
],
```

Use `null` (or `0`) to disable the limit. How the response size is measured:

- the `Content-Length` header when the response has one;
- otherwise the size of the file for file downloads (`BinaryFileResponse`), or the length of the response content;
- streamed responses without a `Content-Length` header count as 0 bytes.

Only the body is counted (not the headers). Responses rejected by the middleware (`429`) and bypassed requests are not counted. Because the size is only known once the response has been sent, the request that crosses the limit is still served in full; the next ones are rejected.

The counters are stored with the quota methods of the storage driver (`incrementQuota()` / `getQuota()`), so all built-in drivers and custom drivers support it. Storage failures are reported and never block the request. With the `database` driver, each key gets one row per day in the quota table.

Check the usage (sizes in bytes, `limit` and `remaining` are `null` when the plan has no limit):

```php
ThrottleSmart::getBandwidth($user);
// [
//     'limit' => 104857600,
//     'used' => 52428800,
//     'remaining' => 52428800,
//     'exceeded' => false,
//     'key' => 'throttle:bandwidth:user:42:2026-11-19',
//     'resets_at' => Carbon (tomorrow, 00:00),
// ]
```

`ThrottleSmart::consumeBandwidth($key, $bytes)` adds bytes to the counter returned in `key`, for example to count data sent outside the middleware.

---

## Example Plans

### Free Tier

```php
'free' => [
    'label' => 'Free Plan',
    'requests_per_minute' => 60,
    'requests_per_hour' => 500,
    'requests_per_day' => 5000,
    'requests_per_month' => 100000,
    'burst_size' => 10,
    'burst_refill_rate' => 1,
],
```

### Pro Tier

```php
'pro' => [
    'label' => 'Pro Plan',
    'requests_per_minute' => 300,
    'requests_per_hour' => 5000,
    'requests_per_day' => 50000,
    'requests_per_month' => 1000000,
    'burst_size' => 50,
    'burst_refill_rate' => 5,
],
```

### Enterprise Tier

```php
'enterprise' => [
    'label' => 'Enterprise Plan',
    'requests_per_minute' => 1000,
    'requests_per_hour' => 20000,
    'requests_per_day' => 200000,
    'requests_per_month' => null,  // Unlimited
    'burst_size' => 200,
    'burst_refill_rate' => 20,
],
```

### Internal Services

```php
'internal' => [
    'label' => 'Internal Services',
    'requests_per_minute' => null,  // No limit
    'requests_per_month' => null,
],
```

---

## Plan Resolution

### From User Attribute (Default)

```php
'plan_resolver' => [
    'type' => 'attribute',
    'attribute' => 'plan',
],

// User model
$user->plan = 'pro';
```

### From User Method

```php
'plan_resolver' => [
    'type' => 'method',
    'method' => 'getApiPlan',
],

// User model
class User extends Authenticatable
{
    public function getApiPlan(): string
    {
        return $this->subscription?->plan ?? 'free';
    }
}
```

### Custom Callback

```php
// In AppServiceProvider
use Grazulex\ThrottleSmart\Facades\ThrottleSmart;

public function boot(): void
{
    ThrottleSmart::resolvePlanUsing(function ($request) {
        $user = $request->user();

        if (!$user) {
            return 'free';
        }

        // Check subscription service
        return app(SubscriptionService::class)
            ->getPlanForUser($user);
    });
}
```

---

## Quota Management

### Configuration

```php
'quotas' => [
    'enabled' => true,
    'reset_day' => 1,           // Reset on 1st of month
    'reset_timezone' => 'UTC',
    'grace_period' => 0,        // Extra days after exceeded
    'grace_percentage' => 0,    // Extra percentage allowed
],
```

### Check Quota

```php
use Grazulex\ThrottleSmart\Facades\ThrottleSmart;

$quota = ThrottleSmart::getQuota($user);

$quota->monthly['limit'];      // 100000
$quota->monthly['used'];       // 45232
$quota->monthly['remaining'];  // 54768
$quota->percentageUsed;        // 45.23
$quota->isExceeded;            // false
$quota->resetsAt;              // Carbon date
```

### Consume Quota

```php
// Manually consume quota (e.g., for expensive operations)
ThrottleSmart::consume(5);  // Costs 5 units

// Or use the QuotaCost attribute
#[QuotaCost(10)]
public function expensiveOperation()
{
    // This costs 10 quota units
}
```

### Grant Bonus Quota

```php
// Via code
ThrottleSmart::addQuota($user, 10000, 'Customer support bonus');

// Via artisan
php artisan throttle:grant-quota --user=123 --amount=10000 --reason="Support"
```

### Reset Quota

```php
// Via code
ThrottleSmart::resetQuota($user);

// Via artisan
php artisan throttle:reset-quota --user=123
```

---

## Multi-Tenant Plans

### Per-Team Limits

```php
'key_resolver' => [
    'primary' => 'team',
    'fallback' => 'user',
],

// User model needs team relationship
class User extends Authenticatable
{
    public function team()
    {
        return $this->belongsTo(Team::class);
    }
}
```

### Per-Tenant Limits

```php
'key_resolver' => [
    'primary' => 'tenant',
    'fallback' => 'user',
],

// User model needs tenant_id
class User extends Authenticatable
{
    // Assumes $user->tenant_id exists
}
```

### Custom Scoping

```php
ThrottleSmart::resolveKeyUsing(function ($request) {
    $user = $request->user();

    // Scope by organization
    if ($user && $user->organization_id) {
        return "org:{$user->organization_id}";
    }

    // Fallback to user
    if ($user) {
        return "user:{$user->id}";
    }

    // Fallback to IP
    return "ip:{$request->ip()}";
});
```

---

## Dynamic Plan Limits

Adjust limits based on context:

```php
ThrottleSmart::resolvePlanUsing(function ($request) {
    $user = $request->user();
    $plan = $user?->plan ?? 'free';

    // Double limits during off-peak hours
    if (now()->hour >= 22 || now()->hour < 6) {
        return "{$plan}_offpeak";  // e.g., 'pro_offpeak'
    }

    return $plan;
});

// Define offpeak plans
'plans' => [
    'pro' => ['requests_per_minute' => 300],
    'pro_offpeak' => ['requests_per_minute' => 600],
],
```

---

## Endpoint Overrides

Override plan limits for specific endpoints:

```php
'endpoints' => [
    'POST /api/auth/login' => [
        'requests_per_minute' => 5,
        'requests_per_hour' => 20,
        'scope' => 'ip',  // Always scope by IP
    ],
    'POST /api/auth/register' => [
        'requests_per_minute' => 3,
        'requests_per_hour' => 10,
        'scope' => 'ip',
    ],
    'POST /api/*/export' => [
        'requests_per_hour' => 5,  // Expensive operation
    ],
],
```

Patterns are `"METHOD /path"` (or `"/path"` for any method) and use `*` as a wildcard; the first matching pattern wins. Windows defined in the override replace the plan limits and use their own counters; other windows keep the plan limits. Use `'scope' => 'ip'` or `'scope' => 'user'` to choose how the endpoint counters are keyed. See [Configuration](Configuration#per-endpoint-overrides) for details.

---

## Alerts

Configure alerts when approaching limits:

```php
'alerts' => [
    'enabled' => true,
    'thresholds' => [
        'warning' => 80,    // 80% used
        'critical' => 95,   // 95% used
    ],
    'channels' => ['slack', 'mail'],
    'cooldown' => 15,  // Minutes between identical alerts
    'send_notifications' => false, // true = deliver through the channels
    'notify' => [
        'user' => true,
        'admin' => false,
    ],
],
```

Events are fired at thresholds:
- `RateLimitApproaching` - Rate limit warning
- `QuotaThresholdReached` - Quota warning

The same alert (same user, limit and level) is fired at most once per `cooldown`. With `send_notifications` enabled, the package also mails and/or posts them to Slack. See [Configuration](Configuration#alerts-configuration).

---

## Next Steps

- [Rate Limiting Algorithms](Rate-Limiting-Algorithms) - Algorithm selection
- [Events](Events) - Handle threshold events
- [Artisan Commands](Artisan-Commands) - Manage quotas via CLI
