## SeoKit Requires

- PHP `8.3+`
- Laravel `11+`

## You only need a database if

- you want to use `HasSeo`
- you want SEO records stored per model

If you use `HasSeoData` or only the facade API, you can use SeoKit without the package migration.

## You should also have

- a working Laravel cache driver for the `HasSeo` workflow
- `APP_NAME` and `APP_URL` configured for cleaner defaults
