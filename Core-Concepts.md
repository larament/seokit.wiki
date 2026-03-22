# Core Concepts

These pages cover the two ideas you use most often with SeoKit:

- Render all SEO output once in your layout with `@seoKit`
- Set metadata through the `SeoKit` facade or one of its component accessors

## Pages in This Section

- [[Blade Directive]]
- [[SeoKit Facade]]

## Mental Model

SeoKit applies defaults first, then lets you override them during the request.

That means a page can already have:

- A title
- A canonical URL
- A robots tag
- Open Graph defaults such as site name, type, locale, and URL
- Twitter defaults such as card type, site handle, and creator handle
- Optional default JSON-LD

Later calls override earlier values inside the same request.
