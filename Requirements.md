# Requirements

## Runtime Requirements

- PHP `8.3+`
- Laravel `11+`

## You Only Need a Database If

- You want to use `HasSeo`
- You want SEO records stored per model

If you use `HasSeoData` or only the facade API, you can use SeoKit without the package migration.

## Recommended Environment

- A working Laravel cache driver for the `HasSeo` workflow
- `APP_NAME` configured for better default titles and site names
- `APP_URL` configured for cleaner canonical and schema defaults
