# Artisan Commands

Laravel API Throttle Smart provides several artisan commands for managing rate limits and quotas.

---

## Available Commands

| Command | Description |
|---------|-------------|
| `throttle:status` | View overall rate limit status |
| `throttle:user` | Check specific user's limits |
| `throttle:analytics` | View rate limiting analytics |
| `throttle:reset` | Reset rate limits for a user |
| `throttle:reset-quota` | Reset quota for a user |
| `throttle:grant-quota` | Grant bonus quota to a user |
| `throttle:cleanup` | Cleanup old rate limit data |

---

## throttle:status

View the current rate limiting configuration and status.

```bash
php artisan throttle:status
```

Output:

```
Throttle Smart Status
=====================

Enabled: Yes
Driver: redis
Algorithm: sliding_window

Plans:
┌─────────────┬─────────┬──────────┬────────────┬────────────────┐
│ Plan        │ /minute │ /hour    │ /day       │ /month         │
├─────────────┼─────────┼──────────┼────────────┼────────────────┤
│ free        │ 60      │ 500      │ 5,000      │ 100,000        │
│ pro         │ 300     │ 5,000    │ 50,000     │ 1,000,000      │
│ enterprise  │ 1,000   │ 20,000   │ 200,000    │ unlimited      │
└─────────────┴─────────┴──────────┴────────────┴────────────────┘

Active Users: 1,234
Requests Today: 456,789
Limited Today: 123
```

---

## throttle:user

Check rate limits and quota for a specific user.

```bash
php artisan throttle:user --user=123
```

Options:

| Option | Description |
|--------|-------------|
| `--user=ID` | User ID to check |

Output:

```
User #123 Rate Limit Status
===========================

Plan: pro
Scoped Key: user:123

Rate Limits:
┌─────────────┬───────┬───────────┬─────────────┐
│ Window      │ Limit │ Used      │ Remaining   │
├─────────────┼───────┼───────────┼─────────────┤
│ Per minute  │ 300   │ 45        │ 255         │
│ Per hour    │ 5,000 │ 1,234     │ 3,766       │
│ Per day     │ 50,000│ 12,456    │ 37,544      │
└─────────────┴───────┴───────────┴─────────────┘

Quota:
┌─────────────┬────────────┬───────────┬───────────┬─────────┐
│ Type        │ Limit      │ Used      │ Remaining │ %       │
├─────────────┼────────────┼───────────┼───────────┼─────────┤
│ Monthly     │ 1,000,000  │ 234,567   │ 765,433   │ 23.5%   │
└─────────────┴────────────┴───────────┴───────────┴─────────┘

Resets: March 1, 2024
```

---

## throttle:analytics

View rate limiting analytics and statistics.

Analytics data is recorded by the `throttle.smart` middleware only when `analytics.enabled` is `true` and a persistent driver (`database` or `redis`) is used. See [Configuration](Configuration#analytics-configuration) for the `analytics.track.*` options.

```bash
php artisan throttle:analytics --period=day
```

Options:

| Option | Description | Default |
|--------|-------------|---------|
| `--period=PERIOD` | Time period: hour, day, week, month | day |
| `--plan=PLAN` | Filter by plan | all |

Output:

```
Rate Limit Analytics (Last 24 Hours)
====================================

Total Requests: 1,234,567
Limited Requests: 2,345 (0.19%)
Unique Users: 5,678

By Plan:
┌─────────────┬───────────┬─────────┬─────────┐
│ Plan        │ Requests  │ Limited │ %       │
├─────────────┼───────────┼─────────┼─────────┤
│ free        │ 456,789   │ 1,234   │ 0.27%   │
│ pro         │ 567,890   │ 890     │ 0.16%   │
│ enterprise  │ 209,888   │ 221     │ 0.11%   │
└─────────────┴───────────┴─────────┴─────────┘

Peak Hour: 14:00 UTC (123,456 requests)
Most Limited: free plan users
```

---

## throttle:reset

Reset rate limits for a specific user or all users.

```bash
# Reset specific user
php artisan throttle:reset --user=123

# Reset all limits (careful!)
php artisan throttle:reset --all
```

Options:

| Option | Description |
|--------|-------------|
| `--user=ID` | User ID to reset |
| `--all` | Reset all users (requires confirmation) |

Output:

```
Rate limits reset for user #123
- Minute limit: reset
- Hour limit: reset
- Day limit: reset
```

---

## throttle:reset-quota

Reset quota for a specific user.

```bash
php artisan throttle:reset-quota --user=123
```

Options:

| Option | Description |
|--------|-------------|
| `--user=ID` | User ID to reset quota |

Output:

```
Quota reset for user #123
- Monthly quota reset to 0 used
- Daily quota reset to 0 used
```

---

## throttle:grant-quota

Grant bonus quota to a user.

```bash
php artisan throttle:grant-quota --user=123 --amount=10000 --reason="Customer support"
```

Options:

| Option | Description | Required |
|--------|-------------|----------|
| `--user=ID` | User ID | Yes |
| `--amount=N` | Quota amount to grant | Yes |
| `--reason=TEXT` | Reason for grant | No |

Output:

```
Granted 10,000 additional requests to user #123
Reason: Customer support

New quota status:
- Monthly used: 90,000 → 80,000 (effective)
- Monthly remaining: 10,000 → 20,000
```

---

## throttle:cleanup

Clean up old rate limit data.

```bash
php artisan throttle:cleanup --days=90
```

Options:

| Option | Description | Default |
|--------|-------------|---------|
| `--days=N` | Delete data older than N days | 90 |
| `--dry-run` | Show what would be deleted | false |

Output:

```
Cleaning up data older than 90 days...

Deleted:
- 12,345 rate limit records
- 5,678 analytics records
- 234 expired quota records

Total: 18,257 records cleaned up
```

---

## Scheduling Commands

Add cleanup to your scheduler:

```php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule): void
{
    // Daily cleanup
    $schedule->command('throttle:cleanup --days=90')
        ->daily()
        ->at('03:00');

    // Weekly analytics report
    $schedule->command('throttle:analytics --period=week')
        ->weeklyOn(1, '09:00')
        ->emailOutputTo('admin@example.com');
}
```

---

## Using in Scripts

```php
use Illuminate\Support\Facades\Artisan;

// Grant quota programmatically
Artisan::call('throttle:grant-quota', [
    '--user' => $user->id,
    '--amount' => 5000,
    '--reason' => 'Promotional bonus',
]);

// Get command output
$output = Artisan::output();
```

---

## Next Steps

- [Testing](Testing) - Test your rate limiting
- [Events](Events) - Handle rate limit events
- [Best Practices](Best-Practices) - Production recommendations
