# Getting Started

This guide will help you set up plan-based rate limiting in your Laravel API in under 5 minutes.

---

## Step 1: Install the Package

```bash
composer require grazulex/laravel-api-throttle-smart
```

---

## Step 2: Apply the Middleware

Add the middleware to your API routes:

```php
// routes/api.php
use App\Http\Controllers\Api\UserController;
use App\Http\Controllers\Api\OrderController;

Route::middleware(['auth:sanctum', 'throttle.smart'])->group(function () {
    Route::get('/users', [UserController::class, 'index']);
    Route::post('/orders', [OrderController::class, 'store']);
});
```

That's it! The middleware will automatically:
- Detect the authenticated user's plan
- Apply the appropriate rate limits
- Add standard rate limit headers to responses
- Return 429 Too Many Requests when limits are exceeded

---

## Step 3: Add Plan to Your Users

Add a `plan` column to your users table:

```php
// Migration
Schema::table('users', function (Blueprint $table) {
    $table->string('plan')->default('free');
});
```

Set the user's plan:

```php
$user->plan = 'pro';
$user->save();
```

The middleware reads the plan from the user's `plan` attribute by default.

---

## Understanding Response Headers

### Normal Response

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 58
X-RateLimit-Reset: 1706835600
X-RateLimit-Policy: 60;w=60
X-RateLimit-Plan: pro
X-Quota-Limit: 1000000
X-Quota-Remaining: 999542
X-Quota-Reset: 1709251200
```

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Maximum requests allowed in the window |
| `X-RateLimit-Remaining` | Requests remaining in current window |
| `X-RateLimit-Reset` | Unix timestamp when limit resets |
| `X-RateLimit-Policy` | Limit;w=window_seconds format |
| `X-RateLimit-Plan` | User's current plan name |
| `X-Quota-Limit` | Monthly quota limit |
| `X-Quota-Remaining` | Remaining monthly quota |
| `X-Quota-Reset` | When quota resets (next month) |

### Rate Limited Response

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 45
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1706835600
Content-Type: application/json
```

```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please retry after 45 seconds.",
    "type": "rate_limit",
    "limit_type": "minute",
    "limit": 60,
    "retry_after": 45
  }
}
```

---

## Default Plan Limits

Out of the box, the package provides these default plans:

| Plan | Per Minute | Per Hour | Per Day | Per Month |
|------|------------|----------|---------|-----------|
| **Free** | 60 | 500 | 5,000 | 100,000 |
| **Pro** | 300 | 5,000 | 50,000 | 1,000,000 |
| **Enterprise** | 1,000 | 20,000 | 200,000 | Unlimited |

You can customize these in `config/throttle-smart.php`.

---

## Programmatic Usage

Access rate limits and quotas programmatically:

```php
use Grazulex\ThrottleSmart\Facades\ThrottleSmart;

// Get rate limits for current user
$limits = ThrottleSmart::getLimits($user);

if ($limits->isLimited) {
    // User is rate limited
    return response()->json([
        'retry_after' => $limits->retryAfter
    ], 429);
}

echo "Remaining: " . $limits->minute['remaining'];

// Get quota information
$quota = ThrottleSmart::getQuota($user);
echo "Monthly remaining: " . $quota->monthly['remaining'];
echo "Percentage used: " . $quota->percentageUsed . "%";
```

---

## Quick Testing

Test rate limiting with curl:

```bash
# Make a request
curl -i -H "Authorization: Bearer your-token" \
  https://your-api.com/api/users

# Check the headers
# X-RateLimit-Remaining: 59

# Make many requests to trigger limiting
for i in {1..65}; do
  curl -s -o /dev/null -w "%{http_code}\n" \
    -H "Authorization: Bearer your-token" \
    https://your-api.com/api/users
done

# You should see 429 responses after 60 requests
```

---

## Next Steps

- [Configuration](Configuration) - Customize plans and behavior
- [Plans & Quotas](Plans-and-Quotas) - Set up different subscription tiers
- [Middleware](Middleware) - Learn middleware options
- [Examples](Examples) - See common use cases
