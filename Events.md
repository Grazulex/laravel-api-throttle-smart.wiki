# Events

Laravel API Throttle Smart dispatches events at key moments in the rate limiting lifecycle.

---

## Available Events

| Event | When Fired |
|-------|------------|
| `RateLimitExceeded` | User exceeds rate limit |
| `RateLimitApproaching` | User approaching limit threshold |
| `QuotaExceeded` | User exceeds monthly quota or daily bandwidth |
| `QuotaThresholdReached` | User approaching quota threshold |

---

## RateLimitExceeded

Fired when a request is blocked due to rate limiting.

```php
use Grazulex\ThrottleSmart\Events\RateLimitExceeded;

class RateLimitExceeded
{
    public function __construct(
        public string $key,
        public string $plan,
        public string $limitType,  // 'second', 'minute', 'hour', 'day', 'concurrent'
        public int $limit,
        public int $attempted,
        public mixed $user,
        public Request $request,
        public int $retryAfter,
    ) {}
}
```

### Example Listener

```php
use Grazulex\ThrottleSmart\Events\RateLimitExceeded;
use Illuminate\Support\Facades\Log;

class LogRateLimitExceeded
{
    public function handle(RateLimitExceeded $event): void
    {
        Log::warning('Rate limit exceeded', [
            'key' => $event->key,
            'plan' => $event->plan,
            'limit_type' => $event->limitType,
            'limit' => $event->limit,
            'user_id' => $event->user?->id,
            'ip' => $event->request->ip(),
            'path' => $event->request->path(),
            'retry_after' => $event->retryAfter,
        ]);
    }
}
```

---

## RateLimitApproaching

Fired when a user is approaching their rate limit (configurable threshold).

```php
use Grazulex\ThrottleSmart\Events\RateLimitApproaching;

class RateLimitApproaching
{
    public function __construct(
        public string $key,
        public string $plan,
        public string $limitType,
        public int $limit,
        public int $used,
        public float $percentage,
        public mixed $user,
    ) {}
}
```

### Example: Send Warning Notification

```php
use Grazulex\ThrottleSmart\Events\RateLimitApproaching;

class SendRateLimitWarning
{
    public function handle(RateLimitApproaching $event): void
    {
        if ($event->percentage >= 90) {
            $event->user->notify(new RateLimitWarningNotification(
                limitType: $event->limitType,
                percentage: $event->percentage,
                remaining: $event->limit - $event->used,
            ));
        }
    }
}
```

---

## QuotaExceeded

Fired when a user exceeds their monthly API quota, or their daily bandwidth (`bandwidth_per_day_mb`). For bandwidth, `quotaType` is `bandwidth`, `limit` and `used` are in bytes and `resetsAt` is the next midnight.

```php
use Grazulex\ThrottleSmart\Events\QuotaExceeded;

class QuotaExceeded
{
    public function __construct(
        public mixed $user,
        public string $quotaType,  // 'daily', 'monthly', 'bandwidth'
        public int $limit,
        public int $used,
        public ?Carbon $resetsAt,
    ) {}
}
```

### Example: Notify Sales Team

```php
use Grazulex\ThrottleSmart\Events\QuotaExceeded;

class NotifySalesOfQuotaExceeded
{
    public function handle(QuotaExceeded $event): void
    {
        // High-value user exceeded quota - sales opportunity!
        if ($event->user->plan === 'pro') {
            Mail::to('sales@example.com')->send(
                new QuotaExceededSalesAlert($event->user)
            );
        }
    }
}
```

---

## QuotaThresholdReached

Fired when a user approaches their quota threshold.

```php
use Grazulex\ThrottleSmart\Events\QuotaThresholdReached;

class QuotaThresholdReached
{
    public function __construct(
        public mixed $user,
        public string $quotaType,
        public int $limit,
        public int $used,
        public float $percentage,
        public string $threshold,  // 'warning' or 'critical'
    ) {}
}
```

### Example: Send Upgrade Suggestion

```php
use Grazulex\ThrottleSmart\Events\QuotaThresholdReached;

class SendQuotaWarning
{
    public function handle(QuotaThresholdReached $event): void
    {
        if ($event->threshold === 'critical') {
            $event->user->notify(new QuotaCriticalNotification(
                used: $event->used,
                limit: $event->limit,
                upgradeUrl: route('plans.upgrade'),
            ));
        }
    }
}
```

---

## Registering Listeners

### Via EventServiceProvider

```php
// app/Providers/EventServiceProvider.php
use Grazulex\ThrottleSmart\Events\RateLimitExceeded;
use Grazulex\ThrottleSmart\Events\RateLimitApproaching;
use Grazulex\ThrottleSmart\Events\QuotaExceeded;
use Grazulex\ThrottleSmart\Events\QuotaThresholdReached;

protected $listen = [
    RateLimitExceeded::class => [
        LogRateLimitExceeded::class,
        NotifyUserOfRateLimit::class,
    ],
    RateLimitApproaching::class => [
        SendRateLimitWarning::class,
    ],
    QuotaExceeded::class => [
        NotifyUserOfQuotaExceeded::class,
        NotifySalesOfQuotaExceeded::class,
    ],
    QuotaThresholdReached::class => [
        SendQuotaWarning::class,
    ],
];
```

### Via Closure

```php
// app/Providers/AppServiceProvider.php
use Grazulex\ThrottleSmart\Events\RateLimitExceeded;
use Illuminate\Support\Facades\Event;

public function boot(): void
{
    Event::listen(RateLimitExceeded::class, function ($event) {
        // Handle inline
    });
}
```

---

## Configuring Thresholds

Events are fired based on configuration:

```php
// config/throttle-smart.php
'alerts' => [
    'enabled' => true,
    'thresholds' => [
        'warning' => 80,   // Fire at 80% usage
        'critical' => 95,  // Fire at 95% usage
    ],
    'cooldown' => 15,  // Minutes between identical events (0 = every request)
    'store' => null,   // Cache store tracking the cooldown (null = default store)
],
```

`RateLimitApproaching` and `QuotaThresholdReached` are deduplicated: once dispatched, the same alert is not dispatched again before `cooldown` minutes. An alert is identified by the user, the limit (minute rate limit or monthly quota) and the level (`warning` or `critical`), so going from `warning` to `critical` still fires right away. If the cache store cannot be reached, the event is dispatched.

---

## Built-in Notifications

The package ships a listener, `Grazulex\ThrottleSmart\Listeners\SendThrottleAlert`, registered for `RateLimitApproaching` and `QuotaThresholdReached`. It does nothing until you turn on `send_notifications`:

```php
'alerts' => [
    'enabled' => true,
    'send_notifications' => true,
    'channels' => ['slack', 'mail'],
    'notify' => [
        'user' => true,   // Mail the user (email attribute)
        'admin' => true,  // Mail alerts.mail.to and post to the Slack webhook
    ],
    'mail' => [
        'to' => 'ops@example.com, cto@example.com',
    ],
    'slack' => [
        'webhook_url' => 'https://hooks.slack.com/services/...',
    ],
],
```

- `mail` sends a `Grazulex\ThrottleSmart\Mail\ThrottleAlertMail` with Laravel's mailer, one mail per recipient.
- `slack` posts the alert to the Slack incoming webhook (admins only).
- Delivery failures are reported to the exception handler and never fail the request.

Since the events are deduplicated by the cooldown, each alert is delivered at most once per cooldown. Keep `send_notifications` off if you prefer your own listeners (see below).

---

## Queuing Listeners

For better performance, queue your listeners:

```php
use Illuminate\Contracts\Queue\ShouldQueue;

class SendRateLimitWarning implements ShouldQueue
{
    public $queue = 'notifications';

    public function handle(RateLimitApproaching $event): void
    {
        // This runs in the background
    }
}
```

---

## Testing Events

```php
use Grazulex\ThrottleSmart\Events\RateLimitExceeded;
use Illuminate\Support\Facades\Event;

public function test_rate_limit_exceeded_event_is_fired(): void
{
    Event::fake([RateLimitExceeded::class]);

    $user = User::factory()->create(['plan' => 'free']);

    // Make 61 requests (exceeds 60/min limit)
    for ($i = 0; $i < 61; $i++) {
        $this->actingAs($user)->getJson('/api/users');
    }

    Event::assertDispatched(RateLimitExceeded::class, function ($event) use ($user) {
        return $event->user->id === $user->id
            && $event->limitType === 'minute';
    });
}
```

---

## Next Steps

- [Exceptions](Exceptions) - Handle rate limit exceptions
- [Testing](Testing) - Complete testing guide
- [Best Practices](Best-Practices) - Production recommendations
