# Testing

Laravel API Throttle Smart provides a testing fake and helpers for easy testing.

---

## ThrottleSmartFake

Use the fake to prevent actual rate limiting during tests:

```php
use Grazulex\ThrottleSmart\Facades\ThrottleSmart;

public function test_example(): void
{
    ThrottleSmart::fake();

    // Your test code - no actual rate limiting occurs
}
```

---

## Available Assertions

### assertLimitExceeded

Assert that a key was rate limited:

```php
ThrottleSmart::fake();

// Make requests that exceed limit
// ...

ThrottleSmart::assertLimitExceeded('user:123');
```

### assertNotLimited

Assert that a key was NOT rate limited:

```php
ThrottleSmart::fake();

// Make requests within limit
// ...

ThrottleSmart::assertNotLimited('user:123');
```

### assertQuotaConsumed

Assert specific quota was consumed:

```php
ThrottleSmart::fake();

// Make requests
// ...

ThrottleSmart::assertQuotaConsumed(150);
```

---

## Unit Testing

### Test Rate Limit Logic

```php
use Grazulex\ThrottleSmart\Facades\ThrottleSmart;

public function test_free_plan_has_60_requests_per_minute(): void
{
    ThrottleSmart::fake();

    $user = User::factory()->create(['plan' => 'free']);

    $limits = ThrottleSmart::getLimits($user);

    $this->assertEquals(60, $limits->minute['limit']);
}

public function test_pro_plan_has_higher_limits(): void
{
    ThrottleSmart::fake();

    $freeUser = User::factory()->create(['plan' => 'free']);
    $proUser = User::factory()->create(['plan' => 'pro']);

    $freeLimits = ThrottleSmart::getLimits($freeUser);
    $proLimits = ThrottleSmart::getLimits($proUser);

    $this->assertGreaterThan(
        $freeLimits->minute['limit'],
        $proLimits->minute['limit']
    );
}
```

### Test Quota Logic

```php
public function test_quota_is_tracked(): void
{
    ThrottleSmart::fake();

    $user = User::factory()->create(['plan' => 'free']);

    $initialQuota = ThrottleSmart::getQuota($user);

    ThrottleSmart::forUser($user)->consume(100);

    $updatedQuota = ThrottleSmart::getQuota($user);

    $this->assertEquals(
        $initialQuota->monthly['remaining'] - 100,
        $updatedQuota->monthly['remaining']
    );
}
```

---

## Feature Testing

### Test API Rate Limiting

```php
public function test_api_enforces_rate_limits(): void
{
    $user = User::factory()->create(['plan' => 'free']);

    // Make requests up to the limit
    for ($i = 0; $i < 60; $i++) {
        $response = $this->actingAs($user)
            ->getJson('/api/users');

        $response->assertStatus(200);
    }

    // 61st request should be rate limited
    $response = $this->actingAs($user)
        ->getJson('/api/users');

    $response->assertStatus(429)
        ->assertJson([
            'success' => false,
            'error' => [
                'code' => 'RATE_LIMIT_EXCEEDED',
            ],
        ]);
}
```

### Test Rate Limit Headers

```php
public function test_rate_limit_headers_are_present(): void
{
    $user = User::factory()->create(['plan' => 'pro']);

    $response = $this->actingAs($user)
        ->getJson('/api/users');

    $response->assertStatus(200)
        ->assertHeader('X-RateLimit-Limit', '300')
        ->assertHeader('X-RateLimit-Plan', 'pro')
        ->assertHeaderExists('X-RateLimit-Remaining')
        ->assertHeaderExists('X-RateLimit-Reset');
}
```

### Test Retry-After Header

```php
public function test_retry_after_header_when_rate_limited(): void
{
    $user = User::factory()->create(['plan' => 'free']);

    // Exhaust limit
    for ($i = 0; $i < 61; $i++) {
        $this->actingAs($user)->getJson('/api/users');
    }

    $response = $this->actingAs($user)
        ->getJson('/api/users');

    $response->assertStatus(429)
        ->assertHeaderExists('Retry-After');

    $retryAfter = (int) $response->headers->get('Retry-After');
    $this->assertGreaterThan(0, $retryAfter);
    $this->assertLessThanOrEqual(60, $retryAfter);
}
```

---

## Testing Events

```php
use Grazulex\ThrottleSmart\Events\RateLimitExceeded;
use Illuminate\Support\Facades\Event;

public function test_rate_limit_exceeded_event_is_dispatched(): void
{
    Event::fake([RateLimitExceeded::class]);

    $user = User::factory()->create(['plan' => 'free']);

    // Exceed limit
    for ($i = 0; $i < 61; $i++) {
        $this->actingAs($user)->getJson('/api/users');
    }

    Event::assertDispatched(RateLimitExceeded::class, function ($event) use ($user) {
        return $event->user->id === $user->id
            && $event->limitType === 'minute'
            && $event->limit === 60;
    });
}
```

---

## Testing Bypass

```php
public function test_bypass_ips_are_not_rate_limited(): void
{
    config(['throttle-smart.bypass.ips' => ['192.168.1.100']]);

    $user = User::factory()->create(['plan' => 'free']);

    // Simulate request from bypass IP
    for ($i = 0; $i < 100; $i++) {
        $response = $this->actingAs($user)
            ->withHeader('X-Forwarded-For', '192.168.1.100')
            ->getJson('/api/users');

        $response->assertStatus(200);
    }
}

public function test_admin_users_can_bypass_limits(): void
{
    config(['throttle-smart.bypass.users.attribute' => 'is_admin']);

    $admin = User::factory()->create([
        'plan' => 'free',
        'is_admin' => true,
    ]);

    // Make many requests - should not be limited
    for ($i = 0; $i < 100; $i++) {
        $response = $this->actingAs($admin)
            ->getJson('/api/users');

        $response->assertStatus(200);
    }
}
```

---

## Testing Different Plans

```php
/**
 * @dataProvider planLimitsProvider
 */
public function test_plans_have_correct_limits(string $plan, int $expectedLimit): void
{
    $user = User::factory()->create(['plan' => $plan]);

    $response = $this->actingAs($user)
        ->getJson('/api/users');

    $response->assertHeader('X-RateLimit-Limit', (string) $expectedLimit);
}

public static function planLimitsProvider(): array
{
    return [
        'free plan' => ['free', 60],
        'pro plan' => ['pro', 300],
        'enterprise plan' => ['enterprise', 1000],
    ];
}
```

---

## Resetting Between Tests

```php
use Illuminate\Support\Facades\Cache;

protected function setUp(): void
{
    parent::setUp();

    // Clear rate limit cache before each test
    Cache::flush();
}

// Or use RefreshDatabase trait
use Illuminate\Foundation\Testing\RefreshDatabase;
use RefreshDatabase;
```

---

## Testing Time-Sensitive Logic

```php
use Illuminate\Support\Facades\Date;

public function test_rate_limit_resets_after_window(): void
{
    $user = User::factory()->create(['plan' => 'free']);

    // Exhaust limit
    for ($i = 0; $i < 60; $i++) {
        $this->actingAs($user)->getJson('/api/users');
    }

    // Should be limited
    $this->actingAs($user)
        ->getJson('/api/users')
        ->assertStatus(429);

    // Travel 61 seconds into the future
    Date::setTestNow(now()->addSeconds(61));

    // Should be allowed again
    $this->actingAs($user)
        ->getJson('/api/users')
        ->assertStatus(200);
}
```

---

## Next Steps

- [Best Practices](Best-Practices) - Testing best practices
- [Events](Events) - Testing event dispatching
- [Exceptions](Exceptions) - Testing exception handling
