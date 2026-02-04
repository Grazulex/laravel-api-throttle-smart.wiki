# Rate Limiting Algorithms

Laravel API Throttle Smart supports three rate limiting algorithms, each with different characteristics.

---

## Algorithm Comparison

| Algorithm | Burst Handling | Memory | Accuracy | Best For |
|-----------|----------------|--------|----------|----------|
| **Fixed Window** | Allows 2x at boundary | Low | Moderate | Simple apps |
| **Sliding Window** | Smooth distribution | Moderate | High | Most APIs |
| **Token Bucket** | Controlled bursts | Moderate | High | Burst-tolerant APIs |

---

## Fixed Window (Default)

Simple counter-based limiting with discrete time windows.

### How It Works

1. Divide time into fixed windows (e.g., 0:00-0:59, 1:00-1:59)
2. Count requests within each window
3. Reset counter when window ends

### Configuration

```php
// Default - no special config needed
'sliding_window' => ['enabled' => false],
'token_bucket' => ['enabled' => false],
```

### Pros & Cons

**Pros:**
- Simple to understand and implement
- Low memory overhead (single counter per window)
- Fast performance

**Cons:**
- **Boundary Problem**: User can make 60 requests at 0:59 and 60 more at 1:00 = 120 requests in 2 seconds

### When to Use

- Simple applications
- When exact limiting isn't critical
- Development/testing

---

## Sliding Window

Weighted average across current and previous windows for smoother rate limiting.

### How It Works

1. Track requests in current and previous windows
2. Calculate weighted count based on position in current window
3. Formula: `weighted = (previous × overlap%) + current`

### Example

At 1:30 (50% into the minute):
- Previous window (0:00-0:59): 40 requests
- Current window (1:00-1:59): 20 requests
- Overlap: 50% (30 seconds remain from previous window)
- Weighted count: (40 × 0.5) + 20 = 40 requests

### Configuration

```php
'sliding_window' => [
    'enabled' => true,
    'precision' => 1,  // Sub-window precision
],
```

### Pros & Cons

**Pros:**
- Eliminates boundary burst problem
- Smoother rate limiting
- More accurate enforcement

**Cons:**
- Slightly higher memory (2 counters per window)
- Marginally more complex

### When to Use

- Production APIs
- When consistent rate limiting is important
- Public APIs with many clients

---

## Token Bucket

Allows controlled bursts while maintaining average rate over time.

### How It Works

1. Bucket starts with `burst_size` tokens
2. Each request consumes 1 token
3. Tokens refill at `burst_refill_rate` per second
4. Request allowed if tokens >= 1

### Example

With `burst_size: 10` and `refill_rate: 1`:
- Start with 10 tokens
- User makes 10 rapid requests → 0 tokens
- After 5 seconds → 5 tokens available
- User can burst 5 more requests

### Configuration

```php
'token_bucket' => [
    'enabled' => true,
    'initial_tokens' => null,  // Start with full bucket
],

// In plan definition
'plans' => [
    'pro' => [
        'burst_size' => 50,        // Bucket capacity
        'burst_refill_rate' => 5,  // Tokens per second
    ],
],
```

### Understanding Burst + Rate Limits

Token bucket works **alongside** rate limits:

```php
'pro' => [
    'requests_per_minute' => 300,  // Average rate: 5/sec
    'burst_size' => 50,            // Can burst 50
    'burst_refill_rate' => 5,      // Refill 5/sec
],
```

This means:
- Can make 50 requests instantly (burst)
- Then must wait for refill (5/sec)
- Overall average is 300/minute

### Pros & Cons

**Pros:**
- Handles legitimate bursts (page load with many API calls)
- Maintains average rate over time
- Good user experience for bursty workloads

**Cons:**
- More complex to understand
- Higher memory for bucket state
- May allow temporary overload

### When to Use

- APIs consumed by frontends (bursty by nature)
- Mobile apps with sync operations
- When user experience matters more than strict limits

---

## Using the Limiter Factory

Programmatically select algorithms:

```php
use Grazulex\ThrottleSmart\Limiters\LimiterFactory;

$factory = new LimiterFactory($driver, config('throttle-smart'));

// Auto-resolve based on config
$limiter = $factory->make();

// Or explicitly
$limiter = $factory->make('sliding_window');
$limiter = $factory->make('token_bucket');
$limiter = $factory->make('fixed_window');

// Check a limit
$result = $limiter->attempt('user:123', limit: 60, windowSeconds: 60);
// Returns: ['allowed' => bool, 'remaining' => int, 'reset' => int, 'limit' => int]
```

---

## Algorithm Selection Guide

### E-Commerce API

```php
// Sliding window for consistent protection
'sliding_window' => ['enabled' => true],

// Tight limits on checkout
'endpoints' => [
    'POST /api/checkout' => ['requests_per_minute' => 5],
],
```

### Mobile App Backend

```php
// Token bucket for sync bursts
'token_bucket' => ['enabled' => true],

'plans' => [
    'mobile' => [
        'requests_per_minute' => 120,
        'burst_size' => 30,      // Allow sync bursts
        'burst_refill_rate' => 2,
    ],
],
```

### Public API

```php
// Sliding window for fairness
'sliding_window' => ['enabled' => true],

'plans' => [
    'free' => ['requests_per_minute' => 60],
    'paid' => ['requests_per_minute' => 600],
],
```

### Internal Microservices

```php
// Simple fixed window is fine
'sliding_window' => ['enabled' => false],
'token_bucket' => ['enabled' => false],

'plans' => [
    'internal' => ['requests_per_minute' => null], // Unlimited
],
```

---

## Custom Limiter Implementation

Implement the `RateLimiterInterface`:

```php
use Grazulex\ThrottleSmart\Contracts\RateLimiterInterface;

class LeakyBucketLimiter implements RateLimiterInterface
{
    public function attempt(string $key, int $limit, int $windowSeconds): array
    {
        // Your implementation
        return [
            'allowed' => true,
            'remaining' => 58,
            'reset' => time() + 60,
            'limit' => 60,
        ];
    }

    public function remaining(string $key, int $limit): int
    {
        // Return remaining requests
    }

    public function resetAt(string $key): int
    {
        // Return reset timestamp
    }

    public function reset(string $key): bool
    {
        // Reset the limiter
    }
}
```

---

## Next Steps

- [Configuration](Configuration) - Full configuration reference
- [Storage Drivers](Storage-Drivers) - Choose your storage
- [Best Practices](Best-Practices) - Production recommendations
