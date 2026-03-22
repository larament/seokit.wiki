# Open Graph

Use `SeoKit::opengraph()` for social sharing tags.

## Basic Setup

```php
SeoKit::opengraph()
    ->type('website')
    ->url(route('posts.show', $post))
    ->title($post->title)
    ->description($post->excerpt)
    ->siteName(config('app.name'))
    ->image($post->featured_image);
```

## Article Pages

```php
SeoKit::opengraph()->article(
    publishedTime: $post->published_at?->toIso8601String(),
    modifiedTime: $post->updated_at?->toIso8601String(),
    authors: [$post->author->profile_url],
    section: $post->category->name,
    tags: $post->tags->pluck('name')->all()
);
```

## Other Supported Helpers

SeoKit also supports:

- `profile()`
- `book()`
- `musicSong()`
- `musicAlbum()`
- `musicPlaylist()`
- `musicRadioStation()`
- `videoMovie()`
- `videoEpisode()`
- `videoTvShow()`
- `videoOther()`

## Custom Properties

```php
SeoKit::opengraph()
    ->add('product:price:amount', $product->price)
    ->add('product:price:currency', 'USD');
```
