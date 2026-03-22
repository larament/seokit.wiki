## Installation

Install the package with Composer:

```bash
composer require larament/seokit
```

SeoKit uses Laravel package discovery, so no manual provider registration is needed.

## Quick setup

SeoKit ships with an install command that publishes the config and migration:

```bash
php artisan seokit:install
```

Then add the directive to your main layout:

```blade
<head>
    @seoKit
</head>
```

And set a title in any controller:

```php
use Larament\SeoKit\Facades\SeoKit;

SeoKit::title('Welcome');
```

That is enough to get your first working output.

## Manual setup

If you prefer explicit control, publish the files yourself:

```bash
php artisan vendor:publish --tag="seokit-config"
php artisan vendor:publish --tag="seokit-migrations"
php artisan migrate
```

## Quick verification

Create a test route:

```php
use Illuminate\Support\Facades\Route;
use Larament\SeoKit\Facades\SeoKit;

Route::get('/docs', function () {
    SeoKit::title('Docs');

    return view('docs');
});
```

If the page renders a `<title>` tag, SeoKit is working.

## When you can skip migrations

You can skip the migration if you only want:

- the facade API
- the Blade directive
- Open Graph, Twitter, and JSON-LD helpers

You only need the migration for the `HasSeo` trait.
