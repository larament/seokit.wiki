# Blade Directive

Render SeoKit in your layout with:

```blade
@seoKit
```

Place it inside the `<head>` tag:

```blade
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    @seoKit
</head>
```

## What It Renders

Depending on what you have set, SeoKit outputs:

- The page title
- Meta tags
- Open Graph tags
- Twitter tags
- JSON-LD script tags

## Minified Output

If you want compact output:

```blade
@seoKit(true)
```

## Best Practice

Keep rendering in the layout and set metadata in controllers, services, or models.
