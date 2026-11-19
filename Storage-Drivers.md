# Storage Drivers

Laravel API Throttle Smart supports multiple storage backends for rate limit counters and quota tracking.

---

## Available Drivers

| Driver | Best For | Performance | Atomic | Distributed |
|--------|----------|-------------|--------|-------------|
| **Cache** | Development, small apps | Good | Depends on store | Depends on store |
| **Redis** | Production, high traffic | Excellent | Yes (Lua) | Yes |
| **Database** | Audit trails, analytics | Moderate | No | Yes |

---

## Cache Driver (Default)

Uses Laravel's cache system. Good for development and small applications.

```php
'driver' => 'cache',

'drivers' => [
    'cache' => [
        'store' => 'default',  // Laravel cache store name
        'prefix' => 'throttle:',
    ],
],
```

### Supported Cache Stores

- **Array** - Development only (not persistent)
- **File** - Single server, low traffic
- **Redis** - Recommended for production
- **Memcached** - Good for production
- **DynamoDB** - AWS applications

---

## Redis Driver (Recommended)

Direct Redis connection with Lua scripts for atomic operations.

```php
'driver' => 'redis',

'drivers' => [
    'redis' => [
        'connection' => 'default',
        'prefix' => 'throttle:',
        'use_lua' => true,  // Atomic operations
    ],
],
```

### Why Redis?

1. **Atomic Operations** - Lua scripts ensure increment + TTL are atomic
2. **Performance** - Sub-millisecond response times
3. **Distributed** - Works across multiple app servers
4. **TTL Support** - Automatic key expiration

### Redis Configuration

```php
// config/database.php
'redis' => [
    'client' => env('REDIS_CLIENT', 'phpredis'),

    'throttle' => [
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', 6379),
        'database' => env('REDIS_THROTTLE_DB', 2),
    ],
],
```

Then in throttle-smart.php:

```php
'drivers' => [
    'redis' => [
        'connection' => 'throttle',
    ],
],
```

### Token Bucket with Redis

The Redis driver includes a Lua-based token bucket implementation:

```lua
-- Atomic token acquisition
local tokens = redis.call('hget', key, 'tokens')
local last_refill = redis.call('hget', key, 'last_refill')
-- Calculate refill, check availability, update atomically
```

---

## Database Driver

Stores rate limits in database tables. Useful for audit trails and analytics.

```php
'driver' => 'database',

'drivers' => [
    'database' => [
        'connection' => null,  // Default connection
        'table' => 'rate_limits',
        'quota_table' => 'api_quotas',
        'analytics_table' => 'api_rate_limit_analytics',
    ],
],
```

### Publish Migrations

```bash
php artisan vendor:publish --tag="throttle-smart-migrations"
php artisan migrate
```

### Table Structures

**rate_limits**
```sql
CREATE TABLE rate_limits (
    id BIGINT PRIMARY KEY,
    key VARCHAR(255),
    count INT,
    reset_at TIMESTAMP,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    INDEX (key)
);
```

**api_quotas**
```sql
CREATE TABLE api_quotas (
    id BIGINT PRIMARY KEY,
    user_id BIGINT,
    plan VARCHAR(50),
    monthly_used INT DEFAULT 0,
    daily_used INT DEFAULT 0,
    bonus_quota INT DEFAULT 0,
    last_reset_at TIMESTAMP,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    INDEX (user_id)
);
```

### When to Use Database

- Need audit trail of all rate limit checks
- Want to query historical data
- Building custom analytics dashboards
- Compliance requirements

---

## Choosing a Driver

### Development
```php
'driver' => 'cache',
'drivers' => ['cache' => ['store' => 'array']],
```

### Single Server Production
```php
'driver' => 'cache',
'drivers' => ['cache' => ['store' => 'redis']],
```

### Multi-Server Production
```php
'driver' => 'redis',
'drivers' => ['redis' => ['connection' => 'throttle', 'use_lua' => true]],
```

### With Analytics
```php
'driver' => 'database',
// or combine redis for speed + database for analytics
```

---

## Custom Drivers

Implement `StorageDriverInterface` for custom storage:

```php
use Grazulex\ThrottleSmart\Contracts\StorageDriverInterface;

class CustomDriver implements StorageDriverInterface
{
    public function increment(string $key, int $windowSeconds): array
    {
        // Return ['count' => int, 'reset' => timestamp]
    }

    public function get(string $key): ?int
    {
        // Return current count or null
    }

    public function ttl(string $key): int
    {
        // Return seconds until reset
    }

    public function reset(string $key): bool
    {
        // Delete the key
    }

    public function acquireToken(string $key, int $maxTokens, float $refillRate): array
    {
        // Token bucket implementation
        // Return ['allowed' => bool, 'tokens' => int, 'reset' => timestamp]
    }

    // ... quota and analytics methods
}
```

To enforce the plan `concurrent_requests` limit, the driver must also implement the optional `ConcurrencyStoreInterface`. Without it, the limit is ignored. Each slot must expire on its own after `$ttl` seconds so that slots left by crashed workers are reclaimed:

```php
use Grazulex\ThrottleSmart\Contracts\ConcurrencyStoreInterface;

class CustomDriver implements StorageDriverInterface, ConcurrencyStoreInterface
{
    public function acquireConcurrencySlot(string $key, int $limit, int $ttl): ?string
    {
        // Return a unique slot token, or null when $limit slots are active
    }

    public function releaseConcurrencySlot(string $key, string $token): void
    {
        // Remove the slot
    }

    public function getConcurrentCount(string $key): int
    {
        // Return the number of active (non-expired) slots
    }
}
```

The built-in drivers track slots with a sorted set (`redis`), a cache entry guarded by a cache lock (`cache`) and one row per slot in the `rate_limits` table (`database`).

Register in service provider:

```php
$this->app->bind(StorageDriverInterface::class, CustomDriver::class);
```

---

## Next Steps

- [Configuration](Configuration) - Full configuration reference
- [Rate Limiting Algorithms](Rate-Limiting-Algorithms) - Algorithm selection
- [Best Practices](Best-Practices) - Production recommendations
