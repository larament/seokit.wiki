# Caching Behavior

Caching applies to the `HasSeo` workflow.

SeoKit stores the related SEO payload using Laravel cache and clears it when:

- The related `Seo` record is saved
- The owning model is deleted

## Cache Key Format

```text
seokit.App.Models.Post.123
```

In most applications, you do not need to manage this manually.
