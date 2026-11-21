# Best Practices

Production recommendations for Laravel API Throttle Smart.

---

## Storage Driver Selection

### Use Redis for Production

```php
'driver' => 'redis',

'drivers' => [
    'redis' => [
        'connection' => 'throttle', // Dedicated connection
        'prefix' => 'throttle:',
        'use_lua' => true,          // Atomic operations
    ],
],
```

### Dedicated Redis Connection

```php
// config/database.php
'redis' => [
    'throttle' => [
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', 6379),
        'database' => 2,  // Separate database
    ],
],
```

---

## Plan Design

### Progressive Limits

Design plans with clear progression:

```php
'plans' => [
    'free' => [
        'requests_per_minute' => 60,
        'requests_per_month' => 10000,
    ],
    'starter' => [
        'requests_per_minute' => 120,   // 2x free
        'requests_per_month' => 50000,  // 5x free
    ],
    'pro' => [
        'requests_per_minute' => 300,   // 5x free
        'requests_per_month' => 500000, // 50x free
    ],
    'enterprise' => [
        'requests_per_minute' => 1000,
        'requests_per_month' => null,   // Unlimited
    ],
],
```

### Include Buffer

Set limits slightly above what you advertise:

```php
// Advertise 100/min, set 110/min
// Prevents edge case frustrations
'free' => [
    'requests_per_minute' => 66,  // Advertise as 60/min
],
```

---

## Error Response Design

### Helpful Error Messages

```php
'response' => [
    'detailed_errors' => env('APP_ENV') !== 'production',
],
```

### Include Upgrade Path

```php
// Custom response transformer
class RateLimitResponseTransformer
{
    public function rateLimitExceeded(array $data): JsonResponse
    {
        return response()->json([
            'error' => [
                'code' => 'RATE_LIMIT_EXCEEDED',
                'message' => $data['message'],
                'retry_after' => $data['retry_after'],
                'upgrade_options' => [
                    'url' => config('app.url') . '/pricing',
                    'message' => 'Upgrade for higher limits',
                ],
            ],
        ], 429);
    }
}
```

---

## Header Best Practices

### Always Include Headers

```php
'headers' => [
    'enabled' => true,
    'rate_limit' => [
        'limit' => 'X-RateLimit-Limit',
        'remaining' => 'X-RateLimit-Remaining',
        'reset' => 'X-RateLimit-Reset',
    ],
],
```

### Document Headers for API Consumers

```markdown
## Rate Limit Headers

| Header | Description |
|--------|-------------|
| X-RateLimit-Limit | Requests allowed per minute |
| X-RateLimit-Remaining | Requests remaining |
| X-RateLimit-Reset | Unix timestamp when limit resets |
| Retry-After | Seconds until retry (on 429) |
```

---

## Monitoring & Alerts

### Enable Analytics

```php
'analytics' => [
    'enabled' => true,
    'track' => [
        'requests' => true,
        'limited' => true,
        'quota_usage' => true,
    ],
    'retention' => 90,
],
```

### Set Up Alerts

```php
'alerts' => [
    'enabled' => true,
    'thresholds' => [
        'warning' => 80,
        'critical' => 95,
    ],
    'channels' => ['slack'],
    'cooldown' => 15,
    'store' => 'redis', // Shared store so the cooldown holds across servers
    'send_notifications' => true,
    'notify' => ['user' => false, 'admin' => true],
    'slack' => ['webhook_url' => env('THROTTLE_SMART_ALERTS_SLACK_WEBHOOK')],
],
```

### Listen to Events

```php
// Log all rate limit events
Event::listen(RateLimitExceeded::class, function ($event) {
    Log::channel('rate_limits')->warning('Rate limit exceeded', [
        'user_id' => $event->user?->id,
        'plan' => $event->plan,
        'limit_type' => $event->limitType,
    ]);
});
```

---

## Security Considerations

### Protect Authentication Endpoints

```php
'endpoints' => [
    'POST /api/auth/login' => [
        'requests_per_minute' => 5,
        'requests_per_hour' => 20,
        'scope' => 'ip',  // Always scope by IP
    ],
    'POST /api/auth/register' => [
        'requests_per_minute' => 3,
        'scope' => 'ip',
    ],
    'POST /api/auth/password/reset' => [
        'requests_per_minute' => 3,
        'scope' => 'ip',
    ],
],
```

### Bypass Carefully

```php
'bypass' => [
    'ips' => [
        '10.0.0.0/8',  // Internal only
    ],
    'users' => [
        'ids' => [],   // Avoid hardcoding
        'attribute' => 'is_system_admin',
    ],
],
```

---

## Testing Strategy

### Test Rate Limits in CI

```php
public function test_rate_limiting_works(): void
{
    $user = User::factory()->create(['plan' => 'free']);

    for ($i = 0; $i < 61; $i++) {
        $response = $this->actingAs($user)->getJson('/api/users');
    }

    $response->assertStatus(429);
}
```

### Use Fake in Feature Tests

```php
protected function setUp(): void
{
    parent::setUp();

    // Disable rate limiting in most tests
    ThrottleSmart::fake();
}
```

---

## Performance Optimization

### Use Sliding Window for Fairness

```php
'sliding_window' => [
    'enabled' => true,
],
```

### Cache Plan Configurations

```php
'cache' => [
    'plans' => [
        'enabled' => true,
        'ttl' => 300,  // 5 minutes
    ],
],
```

### Schedule Cleanup

```php
// app/Console/Kernel.php
$schedule->command('throttle:cleanup --days=30')
    ->daily()
    ->at('03:00');
```

---

## Documentation

### Document Your Limits

```markdown
## API Rate Limits

| Plan | Requests/min | Requests/month |
|------|-------------|----------------|
| Free | 60 | 10,000 |
| Pro | 300 | 500,000 |
| Enterprise | 1,000 | Unlimited |
```

### Provide SDK Examples

```php
// PHP SDK example
try {
    $response = $client->get('/api/users');
} catch (RateLimitException $e) {
    sleep($e->retryAfter);
    $response = $client->get('/api/users');
}
```

---

## Common Mistakes

### Don't

- ❌ Use unlimited limits for any public plan
- ❌ Skip rate limiting on authentication endpoints
- ❌ Hardcode bypass user IDs
- ❌ Use database driver for high-traffic APIs
- ❌ Set limits exactly at advertised values

### Do

- ✅ Use Redis with Lua scripts for production
- ✅ Include upgrade paths in error responses
- ✅ Monitor rate limit events
- ✅ Test rate limiting in CI
- ✅ Document limits for API consumers

---

## Checklist

Before going to production:

- [ ] Redis configured as storage driver
- [ ] Separate Redis connection for throttling
- [ ] Authentication endpoints have strict limits
- [ ] Analytics enabled for monitoring
- [ ] Alerts configured for critical thresholds
- [ ] Error responses include retry information
- [ ] Headers documented for API consumers
- [ ] Rate limits tested in CI pipeline
- [ ] Cleanup scheduled for old data
- [ ] Bypass list reviewed for security

---

## Next Steps

- [Configuration](Configuration) - Full configuration reference
- [Examples](Examples) - Real-world implementations
- [Home](Home) - Back to documentation home
