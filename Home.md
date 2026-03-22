# SeoKit Wiki

SeoKit is a Laravel SEO package for generating:

- Meta tags
- Open Graph tags
- Twitter Cards
- JSON-LD structured data

For most projects, the flow is simple:

1. Install the package.
2. Add `@seoKit` to your layout.
3. Set metadata in your controller, service, or model.

## Quick Start

Install the package:

```bash
composer require larament/seokit
php artisan seokit:install
```

Render SeoKit in your layout:

```blade
<head>
    @seoKit
</head>
```

Set page metadata:

```php
use Larament\SeoKit\Facades\SeoKit;

public function show(Post $post)
{
    SeoKit::title($post->title)
        ->description($post->excerpt)
        ->image($post->featured_image)
        ->canonical(route('posts.show', $post));

    return view('posts.show', compact('post'));
}
```

## Documentation

### Getting Started

- [[Getting Started]]
- [[Requirements]]
- [[Installation]]
- [[Configuration]]

### Core Concepts

- [[Core Concepts]]
- [[Blade Directive]]
- [[SeoKit Facade]]

### Advanced SEO Management

- [[Advanced SEO Management]]
- [[Meta Tags]]
- [[Open Graph]]
- [[Twitter Cards]]
- [[JSON-LD Structured Data]]

### Database-Backed SEO

- [[Database-Backed SEO]]
- [[HasSeo Trait]]
- [[HasSeoData Trait]]
- [[Cornerstone Content and Updates]]
- [[Caching Behavior]]

### Cookbooks and Examples

- [[Cookbooks and Examples]]
- [[Blog Post Example]]
- [[E-commerce Product Example]]
- [[Homepage and Organization Schema Example]]

### Reference

- [[Reference]]
- [[Changelog]]
- [[License]]

## Typical Usage Patterns

SeoKit works well in three common setups:

1. Controller-driven pages where you set tags manually per request.
2. Eloquent models with a related SEO record stored in the database.
3. Eloquent models that derive SEO data from existing attributes.

## Important Details

- `@seoKit(true)` renders minified output.
- If the current route uses Inertia middleware, SeoKit adds the `inertia` attribute to the rendered `<title>` tag.
- If `auto_title_from_url` is enabled, SeoKit can infer a title from the last URL segment when one is not set manually.
