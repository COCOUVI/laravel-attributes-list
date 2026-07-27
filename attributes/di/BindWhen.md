# `#[BindWhen]`

**Description:** Conditionally binds an interface or abstract class to a concrete implementation when a container callback returns `true`.

**Namespace:** `Illuminate\Container\Attributes\BindWhen`

**Added in:** Laravel 13.22

## Usage

```php
// Before (service provider):
$this->app->bind(PaymentGateway::class, function ($container) {
    return $container->make('config')->get('features.payments.beta')
        ? $container->make(BetaPaymentGateway::class)
        : $container->make(StripePaymentGateway::class);
});
```

```php
use Illuminate\Container\Attributes\BindWhen;

// After:
#[BindWhen(BetaPaymentGateway::class, static function ($container) {
    return $container->make('config')->get('features.payments.beta');
})]
interface PaymentGateway
{
}
```

The callback receives the container, so the condition can depend on configuration, feature flags, or another value resolvable at runtime. `#[BindWhen]` is repeatable and conditional bindings are evaluated in declaration order.

> **Note:** Closures in attribute arguments require PHP 8.5.

---

[← Back to README](../../README.md)
