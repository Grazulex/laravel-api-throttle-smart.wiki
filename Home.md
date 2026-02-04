# Laravel API Throttle Smart

> Intelligent, plan-aware rate limiting for Laravel APIs - Multi-algorithm, multi-tenant, quota management

[![Latest Version on Packagist](https://img.shields.io/packagist/v/grazulex/laravel-api-throttle-smart.svg?style=flat-square)](https://packagist.org/packages/grazulex/laravel-api-throttle-smart)
[![Tests](https://github.com/grazulex/laravel-api-throttle-smart/actions/workflows/tests.yml/badge.svg)](https://github.com/grazulex/laravel-api-throttle-smart/actions/workflows/tests.yml)
[![Total Downloads](https://img.shields.io/packagist/dt/grazulex/laravel-api-throttle-smart.svg?style=flat-square)](https://packagist.org/packages/grazulex/laravel-api-throttle-smart)

---

## What is Laravel API Throttle Smart?

Laravel API Throttle Smart is a comprehensive rate limiting package designed for **SaaS applications** and **multi-tenant APIs**. It goes beyond basic throttling by providing plan-based limits, quota management, multiple rate limiting algorithms, and detailed analytics.

### The Problem It Solves

Standard Laravel rate limiting lacks the sophistication needed for modern SaaS APIs:

- **No plan-based differentiation** - All users get the same limits
- **Single algorithm only** - Fixed window with boundary burst issues
- **No quota management** - Can't track monthly usage or grant bonuses
- **Limited visibility** - Hard to monitor and debug rate limiting
- **No multi-tenant support** - Can't scope limits by team or organization

### Key Features

- **Plan-Based Limits** - Define different rate limits per subscription plan (Free, Pro, Enterprise)
- **Multiple Algorithms** - Fixed Window, Sliding Window, or Token Bucket
- **Multi-Window Limits** - Per-second, minute, hour, day, and month limits
- **Quota Management** - Daily/monthly API quota with alerts and top-ups
- **Multi-Tenant Scoping** - Scope by user, team, tenant, or IP
- **Multiple Storage Drivers** - Cache, Redis, or Database
- **RFC 7231 Compliant** - Standard rate limit headers
- **Burst Handling** - Token bucket algorithm for controlled bursts
- **Artisan Commands** - Status, analytics, cleanup, and management tools
- **Testing Helpers** - Fluent testing API with `ThrottleSmartFake`

---

## Quick Navigation

| Getting Started | Core Features | Advanced |
|----------------|---------------|----------|
| [Installation](Installation) | [Storage Drivers](Storage-Drivers) | [Plans & Quotas](Plans-and-Quotas) |
| [Getting Started](Getting-Started) | [Middleware](Middleware) | [Rate Limiting Algorithms](Rate-Limiting-Algorithms) |
| [Configuration](Configuration) | [Artisan Commands](Artisan-Commands) | [Events](Events) |
| | | [Exceptions](Exceptions) |
| | | [Testing](Testing) |

---

## Learning Paths

### Beginner Path

1. [Installation](Installation) - Install the package
2. [Getting Started](Getting-Started) - First rate-limited endpoint in 5 minutes
3. [Examples](Examples) - Common use cases

### Intermediate Path

1. [Configuration](Configuration) - Customize behavior
2. [Storage Drivers](Storage-Drivers) - Choose your storage backend
3. [Middleware](Middleware) - Route-level options
4. [Plans & Quotas](Plans-and-Quotas) - Configure subscription plans
5. [Artisan Commands](Artisan-Commands) - CLI tools

### Advanced Path

1. [Rate Limiting Algorithms](Rate-Limiting-Algorithms) - Sliding Window, Token Bucket
2. [Events](Events) - Hook into rate limit events
3. [Advanced Usage](Advanced-Usage) - Custom implementations
4. [Best Practices](Best-Practices) - Production recommendations

---

## Quick Example

```php
// routes/api.php
Route::middleware(['auth:sanctum', 'throttle.smart'])->group(function () {
    Route::get('/users', [UserController::class, 'index']);
    Route::post('/orders', [OrderController::class, 'store']);
});
```

Response headers:

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 58
X-RateLimit-Reset: 1706835600
X-RateLimit-Plan: pro
X-Quota-Remaining: 999542
```

---

## Requirements

- **PHP:** 8.3+
- **Laravel:** 11.x or 12.x

---

## External Resources

- [GitHub Repository](https://github.com/Grazulex/laravel-api-throttle-smart)
- [Packagist](https://packagist.org/packages/grazulex/laravel-api-throttle-smart)
- [Issues & Discussions](https://github.com/Grazulex/laravel-api-throttle-smart/issues)
- [Changelog](https://github.com/Grazulex/laravel-api-throttle-smart/releases)

---

## RFC Standards

This package follows RFC 7231 for rate limit headers and provides standard HTTP 429 responses.

---

## License

The MIT License (MIT). Please see [License File](https://github.com/Grazulex/laravel-api-throttle-smart/blob/main/LICENSE.md) for more information.

## Author

Created by [Jean-Marc Strauven (@Grazulex)](https://github.com/Grazulex)
