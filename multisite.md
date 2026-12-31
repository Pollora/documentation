# Multisite: what works, what does not

Pollora does not install or manage a WordPress network. A network you create yourself runs, with the limits below. `pollora:doctor` prints them whenever it finds `MULTISITE` (check `multisite`, also in Tools > Site Health).

Unless stated otherwise, measured on a sub-directory network (main site + `/site2/`), WordPress 7.1, SQLite and PHP's built-in server. Anything not listed there is not verified.

## Declare the network

`pollora:install` has no network option. Convert the site with WordPress's own tool, then declare the constants in `config/wordpress.php` (or `public/wp-config.php`):

```php
'constants' => [
    'wp_allow_multisite' => true,
    'multisite' => true,
    'subdomain_install' => false,
    'domain_current_site' => 'example.test',   // with the port if APP_URL has one
    'path_current_site' => '/',
    'site_id_current_site' => 1,
    'blog_id_current_site' => 1,
],
```

`APP_URL`, `DOMAIN_CURRENT_SITE` and `PATH_CURRENT_SITE` must agree, port included.

## What Pollora does when `MULTISITE` is declared

- `WP_HOME` and `WP_SITEURL` are not defined: WordPress ignores them in a network and reads the database. The `home` option of the main site is rewritten to `APP_URL` only when it is exactly `APP_URL` + `/cms` (the value the installer stores). Without this, `home_url()` and the canonical redirect sent visitors to `/cms/...`.
- The console presents `HTTP_HOST` with the port of `APP_URL` and a default `REQUEST_URI`. If WordPress still redirects the command (unknown host), the command exits 1 with a message naming the host and `DOMAIN_CURRENT_SITE`; it used to exit 0 with no output.
- A single site is unchanged: all of this is off unless `MULTISITE` is declared.

## What works (verified)

- Front of the main site and of a sub-site (`/`, `/site2/`), REST (`/site2/wp-json/`), title and theme per site.
- `network_site_url()` points to `/cms/wp-admin/network/`; the network admin works for a super admin.
- `pollora:doctor`, `artisan` commands, when the host matches the network.
- The administration of a sub-site (`/site2/wp-login.php`, then `/site2/wp-admin/`, its assets, `options-general.php`) once the web server rules below are on. Measured on Apache 2.4 + PHP-FPM, WordPress 7.1, a real two-site network.

## What does not work

- **Laravel queries on WordPress tables read the main site's tables** whichever site is served: the installed check and, with `wordpress.api_plugins`, the plugin list of `/api/` requests.
- **The discovery cache is keyed by path, not by site.** Not verified when sites activate different themes or plugins.

## Sign in on a subdomain network with a mapped domain

For an existing subdomain network, set `subdomain_install` to `true` in the example above. In this test, each hostname points to the same Pollora project. WordPress stores the site’s public address in `home` and its WordPress address in `siteurl`:

| Site | home | siteurl |
| --- | --- | --- |
| Main | `https://network.test` | `https://network.test/cms` |
| Subdomain | `https://blue.network.test` | `https://blue.network.test/cms` |
| Mapped domain | `https://orange.test` | `https://orange.test/cms` |

All three homepages can work even when the mapped site cannot sign in. On a subdomain network, [WordPress normally sets the cookie domain](https://developer.wordpress.org/reference/functions/ms_cookie_constants/) to the network domain. In this example the browser accepts a cookie for `.network.test` on the first two hosts and rejects it on `orange.test`. The login page there reports that cookies are blocked.

If separate sign-ins are appropriate, add this entry to the existing `constants` array in `config/wordpress.php`:

```php
'COOKIE_DOMAIN' => '',
```

WordPress then sends cookies without a Domain attribute. **This changes sign-in on the whole network.** A login on `blue.network.test` no longer signs you in on `network.test`. Use a fresh browser session for each case when comparing the two settings.

Tested locally with Pollora 13.46.1, WordPress 7.2, MySQL 8.4 and Chromium over HTTPS. Each host served its own theme and REST index. With separate sign-ins, each dashboard opened under `/cms/wp-admin/`. Network Admin linked to `https://network.test/cms/wp-admin/network/` and required a network administrator. These checks exercised WordPress logins with Laravel sessions disabled on WordPress routes.

## Laravel sessions on a network

The session and CSRF cookies of Laravel (the ones a `Route::wp()` route uses) are separate from the WordPress sign-in cookies, and they do not depend on `COOKIE_DOMAIN`. With `SESSION_DOMAIN` left empty, which is the default, each host gets its own session: the cookie has no `Domain` attribute, so the main site, a subdomain and a mapped domain never share one, and a form token issued on one host is refused (HTTP 419) on another. The `wp` guard follows the WordPress cookies, not the Laravel session.

**Leave `SESSION_DOMAIN` empty on a network that has a mapped domain.** Set to the network domain (for example `.network.test`), it shares one session between the main site and its subdomains, but a browser rejects that cookie on a mapped domain such as `orange.test`: every request starts a new session and every form answers 419. That is how Laravel treats a cookie domain, not something Pollora adds.

Measured with requests sent to the three hosts of the example above through the real session, cookie-encryption and CSRF middleware (database session driver), not in a browser. Only the `database` driver was exercised.

## Administer a sub-site (sub-directory network)

On a sub-directory network the URLs of a sub-site are `/site2/wp-admin/`, `/site2/wp-login.php`, `/site2/wp-includes/...`. WordPress lives in `cms/`, so those paths are not files: the front controller answers. Without a rule, `/site2/wp-login.php` redirects to itself and `/site2/wp-admin/css/...` is a 404. A sub-domain network does not need this.

The fix belongs to the web server: send those paths to `cms/` **keeping the original URL** (`REQUEST_URI`, which WordPress reads to find the site). Only what WordPress asks of a sub-site's own URL is sent: `wp-admin/`, `wp-includes/` (admin and login assets), `wp-login.php`, `wp-signup.php`, `wp-activate.php`, `wp-comments-post.php` (comment form), `wp-cron.php` (cron spawn) and `xmlrpc.php`. `wp-json` and `wp-content` need nothing (the REST API goes through the front controller; `content_url()` has no site prefix).

### Apache (and DDEV with `webserver_type: apache-fpm`)

The skeleton's `public/.htaccess` carries the block, **commented out**: on a single site a child page can be called `wp-admin` (`/about/wp-admin`; WordPress does not reserve the slug), so the rule is not inert there. On a sub-directory network, remove the leading `# ` of its four lines (a skeleton created before this release: copy them from the skeleton's `.htaccess`):

```apache
RewriteRule ^(?!cms/)([_0-9a-zA-Z-]+)/wp-admin$ /$1/wp-admin/ [R=301,L]
RewriteCond %{DOCUMENT_ROOT}/cms/$1 -f [OR]
RewriteCond %{DOCUMENT_ROOT}/cms/$1 -d
RewriteRule ^(?!cms/)[_0-9a-zA-Z-]+/((?:wp-admin|wp-includes)(?:/.*)?|(?:wp-login|wp-signup|wp-activate|wp-comments-post|wp-cron|xmlrpc)\.php)$ cms/$1 [L]
```

They stay before the trailing-slash and front-controller rules. `cms/` is excluded so that `/cms/wp-admin/` is not rewritten twice; a path whose target does not exist in `cms/` still goes to the front controller (its 404). Because the first segment is any `[_0-9a-zA-Z-]+`, `/anything/wp-admin/` also reaches WordPress (the login of the main site) once on.

Verified on Apache 2.4.67 + PHP-FPM 8.4 with a real two-site network (`multi.test`, site `/site2/`): before, `/site2/wp-login.php` 302 to itself, assets 404; after, login page titled "Site Two", login then dashboard "Dashboard < Site Two", `options-general.php` shows "Site Two", `/site2/wp-admin` 301 to `/site2/wp-admin/`, assets 200, `/cms/wp-login.php` and `/cms/wp-admin/` unchanged, a missing file stays a 404 of the site, and with the block commented out every answer is identical to before.

### nginx

Enable these rules **only on a sub-directory network**, not on a single site or a subdomain network. As with Apache, a normal single-site page can use the slug `wp-admin` under another page, so the rule is not inert.

In the `server` block, before `location /`:

```nginx
rewrite ^/(?!cms/)([_0-9a-zA-Z-]+)/wp-admin$ /$1/wp-admin/ permanent;
set $pollora_ms_target "";
if ($uri ~ "^/(?!cms/)[_0-9a-zA-Z-]+/((?:wp-admin|wp-includes)(?:/.*)?|(?:wp-login|wp-signup|wp-activate|wp-comments-post|wp-cron|xmlrpc)\.php)$") {
    set $pollora_ms_target /cms/$1;
}
if (-e $document_root$pollora_ms_target) {
    rewrite ^/(?!cms/)[_0-9a-zA-Z-]+/((?:wp-admin|wp-includes)(?:/.*)?|(?:wp-login|wp-signup|wp-activate|wp-comments-post|wp-cron|xmlrpc)\.php)$ /cms/$1 last;
}
```

The first rule adds the slash to a sub-site's admin directory. The file-existence guard keeps missing targets on the existing server's route; `rewrite ... last` restarts the location search on `/cms/...`. Ensure the ordinary `location /` serves static assets and the directory index (for example, `index index.php; try_files $uri $uri/ /index.php?$query_string;`). In the tested PHP location, `try_files $uri /index.php?$query_string;` sends missing scripts to the front controller instead, and `fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;` identifies the resolved script. If the PHP location instead uses `try_files $uri =404;`, a missing PHP path can produce the web server's own 404. Keep the rest of the server configuration intact.

`$request_uri` is not changed by `rewrite`, so with `fastcgi_param REQUEST_URI $request_uri;` (in `fastcgi_params`), WordPress sees the original `/site2/...` URL and chooses the correct site.

Verified locally on nginx 1.30.9 + PHP-FPM 8.6.1, MySQL 8.4.13, WordPress 7.2.0 and the Pollora v13.50.1 skeleton against the framework development branch. A real two-site network reproduced the login self-redirect and CSS 404 without the rules. With the rules, the network owner and the site administrator both signed in through the sub-site login, saw Site Two's dashboard and name in General Settings, and loaded its stylesheet. The owner could open Site Two's record in Network Admin; the site administrator was refused with WordPress's permission message. The main site's admin paths and REST index were unchanged, and missing files remained 404 through the tested front-controller fallback. The disabled configuration also left a real single-site page `/about/wp-admin` unchanged; enabling the rule changed its response, which is why it must stay opt-in.

With DDEV (`nginx-fpm`), the intended location for a server-block snippet is `.ddev/nginx/` followed by `ddev restart`; that placement has not been verified here. Production hosting, proxy behavior and other server configurations remain outside this test.

## Not verified

The `--network` option of the schedule commands (read in code, not run), subdomain configurations beyond the three-host test above, WP-CLI with `--url`, WooCommerce and other plugins in a network, a real browser across real hostnames for the Laravel session cookie, session drivers other than `database`, the DDEV nginx placement, Apache with `mod_php` or CGI (only PHP-FPM was run), sites with a path that contains a dot or a capital (`[_0-9a-zA-Z-]` as WordPress's own network rules).
