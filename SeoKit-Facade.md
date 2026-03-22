# SeoKit Facade

Most pages only need four methods:

```php
SeoKit::title('About')
    ->description('About our company')
    ->image(asset('images/share.jpg'))
    ->canonical(route('about'));
```

These update the right tags across meta, Open Graph, and Twitter output.

## Component Accessors

Use these when you need more control:

- `SeoKit::meta()`
- `SeoKit::opengraph()`
- `SeoKit::twitter()`
- `SeoKit::jsonld()`

## Typical Controller Example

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

## When to Use Lower-Level APIs

- `meta()` for robots, alternates, prev/next, or custom meta tags
- `opengraph()` for article, profile, video, or book metadata
- `twitter()` for card type or player data
- `jsonld()` for schema objects

## DTO-Based Setup

If your model returns a `SeoData` object, pass it through:

```php
SeoKit::fromSeoData($post->toSeoData());
```

That is the bridge used by the `HasSeo` and `HasSeoData` workflows.
