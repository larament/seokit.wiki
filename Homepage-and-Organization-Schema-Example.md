# Homepage and Organization Schema Example

```php
use Larament\SeoKit\Facades\SeoKit;

public function index()
{
    SeoKit::title(config('app.name'))
        ->description('Discover our products and services.')
        ->canonical(url('/'));

    SeoKit::jsonld()->organization([
        'name' => config('app.name'),
        'url' => config('app.url'),
        'logo' => asset('images/logo.png'),
    ]);

    SeoKit::jsonld()->website([
        'url' => config('app.url'),
        'name' => config('app.name'),
    ]);

    return view('home');
}
```
