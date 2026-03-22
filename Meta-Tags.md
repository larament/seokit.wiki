# Meta Tags

Use `SeoKit::meta()` when you need something beyond title and description.

## Common Methods

```php
SeoKit::meta()
    ->title('Pricing')
    ->description('Compare plans and features.')
    ->keywords(['pricing', 'plans', 'saas'])
    ->robots(['index', 'follow'])
    ->canonical(route('pricing'));
```

## Custom Meta Tags

```php
SeoKit::meta()
    ->addMeta('author', 'Raziul Islam')
    ->addMeta('theme-color', '#111827');
```

## Alternate Languages

```php
SeoKit::meta()
    ->addLanguage('en', 'https://example.com/en/pricing')
    ->addLanguage('fr', 'https://example.com/fr/tarifs');
```

## Pagination

```php
SeoKit::meta()
    ->prev(route('posts.index', ['page' => $page - 1]), $page > 1)
    ->next(route('posts.index', ['page' => $page + 1]), $page < $lastPage);
```

## AMP

```php
SeoKit::meta()->ampHtml('https://example.com/post/amp');
```
