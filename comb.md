# WordPress Cleanup (Comb)

[`pollora/comb`](https://github.com/Pollora/comb) cleans WordPress up: it turns off the features a site does not use and trims what WordPress prints in every page. It runs on Pollora, on a classic WordPress and on Bedrock, with nothing to activate: requiring the package is enough.

## Install

```bash
composer require pollora/comb
```

Requires PHP 8.3 and WordPress 6.9 or later.

## What it turns off

Four modules are **on by default**, because nothing known breaks without what they remove:

| Module | What goes |
|---|---|
| `random_content` | The `/random/` redirect of WordPress 7.2 (`/random/`, `/random/category/x/`, `/?random=1`): a public URL whose every visit reaches PHP and queries the database, on a response no cache keeps. Its rewrite rules are flushed once, when the module is turned on or off. Not applicable before 7.2. |
| `head_links` | The shortlink (`<link>` and `Link` header), the REST API discovery (`<link>` and `Link` header; the API stays open), the comments and extra feed links (the main feed link stays), and `X-Redirect-By`. |
| `emoji` | The emoji detection script and styles, on the site and in embeds. Option `admin` (off) does the same in the administration and the classic editor. Emojis in feeds and e-mails keep their images. |
| `self_pings` | Pingbacks a post sends to another post of the same site, which WordPress 7.1 and later approve on their own. |

Seven are **off by default**, because something may rely on them:

| Module | What goes | Turn it on when |
|---|---|---|
| `feeds` | RSS, RDF and Atom feeds answer a 404 (WordPress's own), and their links go. | no aggregator or podcast app reads the site |
| `embeds` | The site can no longer be embedded elsewhere: `/embed/` pages answer a 404, no oEmbed discovery link, no host script. The site still embeds others (YouTube, another WordPress), and the editor's oEmbed proxy stays. | nobody embeds the site's posts |
| `pings` | Pingbacks and trackbacks sent (`outgoing`) and received (`incoming`, with the `/trackback/` rules), and the HEAD requests sent to every media link on publication (`enclosures`). XML-RPC methods are left alone. | the site uses no ping service |
| `comments` | Comments and pings closed (`close`), and the Comments menu, admin bar entry, dashboard widget and Recent Comments widget gone (`hide_ui`), on every content type except those of `keep` (`['product']`: WooCommerce reviews). The `/wp/v2/comments` route stays: the editor's notes use it. | the site takes no comments |
| `nice_search` | `/?s=terms` moves to `/search/terms/` (301), and Yoast SEO advertises that URL. A search with other parameters keeps its URL. Needs pretty permalinks. | caches and analytics can follow the new URL |
| `admin` | The administration, lighter: the Events and News widget (a request to wordpress.org each time it loads) and the welcome panel (`dashboard`), the footer text and the version and update notice (`footer`), the assets WordPress 7.2 prefetches from the login screen and the dashboard (`prefetch`), the Post via email settings (`post_by_email`), the WordPress menu of the admin bar (`wp_logo`), the first entry of the Tools menu, Available Tools (`available_tools`; Import, Export and Site Health stay). Option `admin_bar` (off) also hides the admin bar on the site, never in the administration. The Heartbeat is left alone: it keeps the editing locks and the autosave. | nobody needs these screens; updates stay on the Updates screen |
| `menu` | The side menu with fewer entries. On by default once the module is on, option `content` gathers the post types that have an entry of their own into one (pages first), named by `content_label` (`'Content'`, shown as `Contenus` in French, `Inhalte` in German, and so on). Media stay apart. `content_exclude` keeps post types out (`['product']`); `content_only` names the ones to gather (`['post', 'page', 'attachment']`) and turns the automatic choice off; `'content' => false` leaves only your own groups. Option `groups` gathers any entries into groups: `'Administration' => ['users.php', 'plugins.php', 'options-general.php']`. Option `labels` gives a label its text in each locale, the one of the user is shown: `'labels' => ['Administration' => ['fr_FR' => 'Administration', 'en' => 'Administration']]`; a key is a locale or only a language, and a label with no text for the locale is shown as written. A group is one entry, placed where its first entry was, with that entry's icon. Its submenu lists each gathered entry with its icon, then the screens under it, none dropped (so the taxonomies of a post type follow it), and the group of the current screen opens in place with nothing to hover. The colours come from the admin colour scheme. A group needs two entries that exist; the other entries stay where they are. | the menu has more entries than the team uses |

What gives the WordPress version away (the generator tag, `X-Pingback`, RSD, `?ver=`), XML-RPC and the security headers belong to [Hornet](security.md); the login, account enumeration and application passwords to [Portcullis](login-security.md). Comb does not touch them.

## Configuration

Each module takes `true`, `false` or an array of its options. An unknown key or a value of the wrong type is an error: Comb then turns **nothing** off, and Site Health, `wp comb status` and `pollora:doctor` say why.

**Pollora**: publish the file, then edit `config/pollora/comb.php`.

```bash
php artisan vendor:publish --tag=comb-config
```

**Classic WordPress or Bedrock**: define the same array in `wp-config.php` (or `config/application.php`).

```php
define('COMB_CONFIG', [
    'feeds' => true,
    'comments' => ['close' => true, 'hide_ui' => true, 'keep' => ['product']],
    'admin' => ['footer' => false, 'wp_logo' => true, 'available_tools' => false, 'admin_bar' => true],
]);
```

`COMB_CONFIG` wins over the Pollora file when both exist. On a multisite network, `'sites' => [2 => ['comments' => true]]` overrides the entries for one site.

### Switches

A constant or an environment variable switches one module over the configuration: `COMB_<MODULE>`, such as `COMB_FEEDS=true` or `COMB_RANDOM_CONTENT=false`. `true`, `1`, `on`, `yes` and `false`, `0`, `off`, `no` are understood; an empty value counts as unset.

`COMB_DISABLED=true` switches the whole package off, whatever the configuration says. The modules then register nothing, and the rewrite rules are flushed once more on the next request, so that `/random/` comes back.

## Checking

```bash
wp comb status
```

lists every module, its default and its state: `active`, `off`, `package off`, or `not applicable` when this WordPress does not have the feature. It also warns when the stored rewrite rules still serve random content.

Tools › Site Health has a Comb test (critical when the configuration cannot be read) and a Comb section in the Info tab. On Pollora, `php artisan pollora:doctor` has a Comb line.

Other code can ask whether a module runs, without reading the configuration:

```php
if (class_exists(\Pollora\Comb\Comb::class) && \Pollora\Comb\Comb::isActive('random_content')) {
    // …
}
```

## How it works

Composer loads the package before WordPress; it boots on `muplugins_loaded`, before any plugin, which is early enough for the REST API that Pollora answers before its service providers boot. Every module only adds and removes hooks: no output buffer, no regular expression on the HTML, no database query per request. The only stored value is a short digest of the modules that change the rewrite rules, in the autoloaded `comb_rewrite_fingerprint` option, so that the rules are flushed once when it changes and never otherwise.

On Pollora, hooks go through the framework's `Action` and `Filter` layer; elsewhere through the WordPress plugin API.

