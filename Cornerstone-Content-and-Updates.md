# Cornerstone Content and Updates

SeoKit includes an `is_cornerstone` field on the related SEO record.

```php
$post->seo()->update([
    'is_cornerstone' => true,
]);
```

Read it with:

```php
$post->isCornerstone();
```

## Cache Updates

When the related SEO record is saved, SeoKit clears the cached SEO payload automatically.
