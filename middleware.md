# Middleware

Middleware sits between a request and a response, allowing you to filter and manipulate HTTP requests. Pollora uses standard Laravel middleware and adds WordPress-specific middleware for seamless integration.

For general Laravel middleware concepts, see the [official Laravel documentation](https://laravel.com/docs/13.x/middleware).

## Pollora Middleware

Pollora includes four WordPress-specific middleware that are automatically applied to WordPress routes:

### WordPressBindings

Injects WordPress objects (`WP_Post`, `WP_Query`, `WP_User`, etc.) into route closures and controller methods based on type hints.

```php
// The $post parameter is automatically resolved from the current WordPress context
Route::wp('single', function (WP_Post $post) {
    return view('post', compact('post'));
});
```

### WordPressHeaders

Manages HTTP headers for WordPress responses:
- Adds `X-Powered-By: Pollora` header
- Controls cache headers
- Removes unnecessary WordPress headers for unauthenticated requests

A visitor who is not logged in receives `Cache-Control: public, must-revalidate, max-age=…` on HTML pages, so a browser, a CDN or a reverse proxy may keep them (`wordpress.cache.*` sets the durations; a page that defines `DONOTCACHEPAGE` is left out), unless the page belongs to that visitor.

#### Pages that belong to one visitor

Since `pollora/framework` 13.45.2, where the middleware would answer `public`, it answers `private, no-cache, must-revalidate` (`no-store` is kept) instead when:

- the response sets a cookie, on the response object or with `setcookie()` or `session_start()`, or a cookie is queued with `Cookie::queue()`;
- the request has a Laravel session, which is the case of a `Route::wp()` route declared in `routes/web.php` unless `wordpress.sessions` is `false` ([Sessions and the `web` group](#sessions-and-the-web-group));
- a `Cache-Control` already sent with PHP's `header()` says `private`, `no-store` or `no-cache`, as WordPress does for a password protected post.

If your front end needs no session, set `'sessions' => false` in `config/wordpress.php`, so that those routes can be kept by a shared cache again. A plugin that sets a cookie for every visitor keeps the pages concerned out of shared caches.

Two cases are yours to handle:

- cache directives your application sets on its response (`setPublic()`, `setMaxAge()`…) are left as they are, even with a cookie;
- a page that changes with a cookie the visitor already holds, without setting one and without a session, cannot be told apart: mark it with the filter below.

When you upgrade from an earlier version with a shared cache in front of the site, purge that cache.

#### Keeping a personal response out of shared caches

Not being logged in does not mean a page is the same for everyone: a guest may have a cart or have chosen a currency, kept in a cookie set earlier. Mark such a response with the `pollora/route/private_response` filter, and a shared cache will not store it:

```php
use Illuminate\Http\Request;
use Pollora\Support\Facades\Filter;

Filter::add(
    'pollora/route/private_response',
    fn (bool $private, Request $request): bool => $private || $request->cookies->has('my_cart'),
    10,
    2
);
```

Return `$private || …`, so that one callback never undoes the mark of another. The third argument is the response.

A marked response is sent `private, no-cache, must-revalidate`:

- this wins over public directives your application had set on it;
- a `no-store` response stays `no-store`;
- `Expires`, `CDN-Cache-Control` and `Surrogate-Control` are removed, as is a `Cache-Control` sent with PHP's `header()`.

The filter applies to the routes that go through this middleware. It is available from `pollora/framework` 13.45.0.

### Body classes on Laravel routes

Not a middleware: a listener on Laravel's `RouteMatched` event, so it also reaches routes that carry none of the middleware above.

WordPress resolves every request against its own rewrite rules first, so a URL only a Laravel route knows (`Route::get('/dashboard/{tab}')`) comes out of it as a 404. On such a route, Pollora clears that verdict — `is_404()` is false, `<body>` loses `error404` and the title is no longer "Page not found" — and adds the route's URI segments as body classes: `/dashboard/settings` gives `dashboard tab-settings`.

A route WordPress answers — `Route::wp()` and the template-hierarchy fallback — is left as WordPress resolved it, so a real 404 keeps its `error404` class.

### WordPressShutdown

Ensures WordPress shutdown hooks (`shutdown` action, output buffer flushing) are properly executed after the Laravel response is sent.

### WordPressTemplateEnhancement

Gives a Blade page what WordPress gives a template it includes: its **template enhancement output buffer**. WordPress 7 relies on it for classic themes — block styles load on demand, are printed at `wp_footer` once the page's blocks are known, then are moved back into the `<head>` with `global-styles` through the `wp_template_enhancement_output_buffer` filter. Without it, those styles end up at the bottom of the page, after the content they style.

The middleware fires `wp_template_enhancement_output_buffer_started` before the view renders, then runs the filter and the `wp_finalized_template_enhancement_output_buffer` action on the HTML of the response. Any plugin built on that filter sees Pollora's pages too. JSON, redirects and streamed responses are left alone, and a site that opted out through `wp_should_output_buffer_template_for_enhancement` keeps its responses as they are. Since v13.34.1.

A plain Laravel route does not get it. If its view prints `wp_head()` and `wp_footer()`, add the middleware yourself:

```php
use Pollora\Route\Infrastructure\Middleware\WordPressTemplateEnhancement;

Route::get('/dashboard', DashboardController::class)
    ->middleware(WordPressTemplateEnhancement::class);
```

## Creating Custom Middleware

Use Artisan to generate a new middleware:

```bash
php artisan make:middleware CheckWordPressCapability
```

```php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class CheckWordPressCapability
{
    public function handle(Request $request, Closure $next, string $capability = 'edit_posts')
    {
        if (! current_user_can($capability)) {
            abort(403);
        }

        return $next($request);
    }
}
```

## Applying Middleware to WordPress Routes

```php
Route::wp('page', fn () => view('page'))
    ->middleware('auth');

Route::wp('single', fn () => view('post'))
    ->middleware(CheckWordPressCapability::class . ':publish_posts');
```

## Middleware Groups

You can group WordPress routes with shared middleware:

```php
Route::middleware(['auth', 'verified'])->group(function () {
    Route::wp('page', fn () => view('page'));
    Route::wp('single', fn () => view('post'));
});
```

## Sessions and the `web` group

Pollora adds no session of its own. Whether a request starts a Laravel session depends on which route answers it:

- **The template hierarchy** (the catch-all `{any}` route that resolves `page.blade.php`, `single.blade.php`, and so on) only gets the four Pollora middleware above. It has no session, no cookie and no CSRF check.
- **`Route::wp()` routes declared in `routes/web.php`** inherit Laravel's `web` group. Every request, anonymous visitors and crawlers included, starts a session: with the `database` driver that is an `INSERT` into the `sessions` table, plus two `Set-Cookie` headers (`<app>_session` and `XSRF-TOKEN`).

On a site where visitors authenticate through WordPress and the pages are served through a cache such as Varnish, that session is rarely useful: since `pollora/framework` 13.45.2 the pages of a route that has a session are sent `private`, so a shared cache does not keep them ([Pages that belong to one visitor](#pages-that-belong-to-one-visitor)). Before 13.45.2 they were sent `public`: upgrade if a shared cache stands in front of such a site.

### Turning the session off for `Route::wp()` routes

Set `sessions` to `false` in `config/wordpress.php` (see [WordPress Configuration](wordpress-config.md#sessions)):

```php
'sessions' => false,
```

`Route::wp()` routes then skip `StartSession`, `ShareErrorsFromSession` and the CSRF middleware (`PreventRequestForgery`, also known as `ValidateCsrfToken`). Routes you declare with `Route::get()`, `Route::post()` and the like keep the full `web` group.

Without a session:

- `csrf_token()` returns an empty string, so a `<meta name="csrf-token">` tag has nothing to show.
- `old()`, `session()`, flash data and `$errors` have nothing to read from.
- A `POST` handled by a `Route::wp()` route is no longer checked for a CSRF token. If a form needs Laravel validation or CSRF protection, declare it with `Route::post()` instead, or leave `sessions` at `true`.

`Auth::once()` (see [Authentication](auth.md)) never relied on the session, and WordPress keeps its own login cookies, so WordPress authentication is not affected.

To remove the session for the whole application instead, remove the three middleware from the `web` group in `bootstrap/app.php`. Do this only if you have no Laravel-native form or authenticated route: it also removes CSRF protection from them.
