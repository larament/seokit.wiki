# HasSeoData Trait

Use `HasSeoData` when SEO can be derived from the model itself.

```php
use Larament\SeoKit\Concerns\HasSeoData;
use Larament\SeoKit\Data\SeoData;

class Post extends Model
{
    use HasSeoData;

    public function toSeoData(): SeoData
    {
        return new SeoData(
            title: $this->title,
            description: $this->excerpt,
            canonical: route('posts.show', $this),
            og_image: $this->featured_image,
        );
    }
}
```

## Apply It

```php
$post->prepareSeoTags();
```

## Good Fit

Use this when you want fewer tables and your model already contains the right SEO data.
