SeoKit is a Laravel SEO package for generating:

- Meta tags
- Open Graph tags
- Twitter Cards
- JSON-LD structured data

For most projects, the flow is simple:

1. Install the package.
2. Add `@seoKit` blade directive to your layout.
3. Set metadata in your controller with the `SeoKit` facade.

## Basic example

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

```blade
<head>
    @seoKit
</head>
```

## When to go deeper

Use the lower-level APIs only when you need them:

- `SeoKit::meta()` for meta-specific tags
- `SeoKit::opengraph()` for social sharing tags
- `SeoKit::twitter()` for Twitter cards
- `SeoKit::jsonld()` for structured data

If your SEO data comes from models, use:

- `HasSeo` to store it in a related table
- `HasSeoData` to compute it from model attributes

## Typical usage patterns

SeoKit works well in three common setups:

1. Controller-driven pages where you set tags manually per request.
2. Eloquent models with a related SEO record stored in the database.
3. Eloquent models that derive SEO data from existing attributes.

## Defaults matter

SeoKit applies configuration defaults as soon as the manager is created. That means a page can already have:

- A title
- A canonical URL
- A robots tag
- Open Graph defaults such as site name, type, locale, and URL
- Twitter defaults such as card type, site handle, and creator handle
- Optional default JSON-LD

That default-first behavior is useful, but it also means later calls override earlier values inside the same request.

## Good fit

Use SeoKit when you want:

- One package for standard SEO output and social preview metadata
- A consistent API across Blade views, controllers, and models
- Database-backed SEO for content-heavy applications
- Structured data without wiring script tags manually

## A few important details

- The Blade directive supports minified output: `@seoKit(true)`.
- If the current route uses Inertia middleware, SeoKit adds the `inertia` attribute to the rendered `<title>` tag.
- When `auto_title_from_url` is enabled, the package infers a title from the last URL segment if you have not explicitly set one.
