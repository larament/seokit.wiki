# E-commerce Product Example

```php
use Larament\SeoKit\Facades\SeoKit;

public function show(Product $product)
{
    SeoKit::title($product->name)
        ->description($product->short_description)
        ->image($product->primary_image)
        ->canonical(route('products.show', $product));

    SeoKit::twitter()->card('summary_large_image');

    SeoKit::jsonld()->product([
        'name' => $product->name,
        'description' => $product->description,
        'offers' => [
            '@type' => 'Offer',
            'priceCurrency' => 'USD',
            'price' => $product->price,
        ],
    ]);

    return view('products.show', compact('product'));
}
```
