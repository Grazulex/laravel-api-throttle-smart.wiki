# Installation

This guide covers how to install and set up Laravel API Throttle Smart in your Laravel application.

---

## Requirements

Before installation, ensure your system meets these requirements:

- **PHP:** 8.3 or higher
- **Laravel:** 11.x or 12.x
- **Cache/Redis:** For optimal performance (Redis recommended for production)

---

## Install via Composer

```bash
composer require grazulex/laravel-api-throttle-smart
```

The package will auto-register its service provider.

---

## Publish Configuration

Publish the configuration file to customize behavior:

```bash
php artisan vendor:publish --tag="throttle-smart-config"
```

This creates `config/throttle-smart.php` with all available options.

---

## Database Setup (Optional)

If you want to use the database driver for rate limiting, quotas, or analytics:

```bash
php artisan vendor:publish --tag="throttle-smart-migrations"
php artisan migrate
```

This creates three tables:
- `rate_limits` - Stores rate limit counters
- `api_quotas` - Tracks quota usage per user
- `api_rate_limit_analytics` - Stores analytics data

---

## Register Middleware

The middleware is automatically registered as `throttle.smart`. You can use it immediately in your routes:

```php
// routes/api.php
Route::middleware(['auth:sanctum', 'throttle.smart'])->group(function () {
    Route::apiResource('users', UserController::class);
});
```

---

## Verify Installation

Run the status command to verify the package is working:

```bash
php artisan throttle:status
```

You should see output confirming the driver and configuration.

---

## Environment Variables

Add these to your `.env` file to customize behavior:

```env
# Enable/disable throttling
THROTTLE_SMART_ENABLED=true

# Storage driver: cache, redis, or database
THROTTLE_SMART_DRIVER=cache

# Redis connection (if using redis driver)
THROTTLE_SMART_REDIS_CONNECTION=default

# Cache store (if using cache driver)
THROTTLE_SMART_CACHE_STORE=default

# Enable analytics
THROTTLE_SMART_ANALYTICS=false

# Enable alerts
THROTTLE_SMART_ALERTS=false

# Deliver alerts by mail / Slack (optional)
THROTTLE_SMART_ALERTS_NOTIFICATIONS=false
THROTTLE_SMART_ALERTS_MAIL_TO=ops@example.com
THROTTLE_SMART_ALERTS_SLACK_WEBHOOK=
```

---

## Next Steps

- [Getting Started](Getting-Started) - Create your first rate-limited endpoint
- [Configuration](Configuration) - Explore all configuration options
- [Storage Drivers](Storage-Drivers) - Choose the best storage driver for your needs
