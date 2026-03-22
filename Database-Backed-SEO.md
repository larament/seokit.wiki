# Database-Backed SEO

SeoKit supports two model-driven workflows:

- `HasSeo` stores SEO data in a related table
- `HasSeoData` derives SEO data from existing model attributes

## Pages in This Section

- [[HasSeo Trait]]
- [[HasSeoData Trait]]
- [[Cornerstone Content and Updates]]
- [[Caching Behavior]]

## Which One to Use

Use `HasSeo` when editors need page-specific overrides stored separately from the model.

Use `HasSeoData` when your model already has the fields needed to generate SEO output.
