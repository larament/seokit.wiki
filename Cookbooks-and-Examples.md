# Cookbooks and Examples

These examples show how SeoKit is typically used in real pages.

## Pages in This Section

- [[Blog Post Example]]
- [[E-commerce Product Example]]
- [[Homepage and Organization Schema Example]]

## Common Pattern

Most examples follow the same sequence:

1. Set base metadata with the `SeoKit` facade.
2. Add channel-specific metadata with `opengraph()`, `twitter()`, or `jsonld()`.
3. Render everything once with `@seoKit` in the layout.
