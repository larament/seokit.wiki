# HasSeo Trait

Use `HasSeo` when you want SEO data stored in the database.

```php
use Larament\SeoKit\Concerns\HasSeo;

class Post extends Model
{
    use HasSeo;
}
```

## Create Related SEO Data

```php
$post->seo()->create([
    'title' => 'Custom SEO Title',
    'description' => 'Search-focused summary.',
    'canonical' => route('posts.show', $post),
    'og_image' => asset('images/posts/share.jpg'),
    'twitter_image' => asset('images/posts/twitter.jpg'),
    'is_cornerstone' => true,
]);
```

## Apply It

```php
public function show(Post $post)
{
    $post->prepareSeoTags();

    return view('posts.show', compact('post'));
}
```

## Good Fit

Use this when editors need page-specific SEO overrides without changing core model fields.
