# Comb: Cleanup and Admin Experience

[`pollora/comb`](https://github.com/Pollora/comb) tidies WordPress up and makes its administration easier to use: it turns off the features a site does not use, trims what every page prints, and gives the administration a lighter menu, calmer screens and the Pollora look. It runs on Pollora, on a classic WordPress and on Bedrock, with nothing to activate: requiring the package is enough.

Comb is about two things only: what WordPress does or prints without being asked (the cleanup), and how its administration looks and works (the experience). What gives the WordPress version away, the security headers and the login belong to [Hornet](security.md) and [Portcullis](login-security.md).

## Install

```bash
composer require pollora/comb
```

Requires PHP 8.3 and WordPress 6.9 or later.

## What it turns off

Six modules are **on by default**: four because nothing known breaks without what they remove, the dashboard widgets, and the colour scheme, because the point is that the administration looks like Pollora:

| Module | What goes |
|---|---|
| `random_content` | The `/random/` redirect of WordPress 7.2 (`/random/`, `/random/category/x/`, `/?random=1`): a public URL whose every visit reaches PHP and queries the database, on a response no cache keeps. Its rewrite rules are flushed once, when the module is turned on or off. Not applicable before 7.2. |
| `head_links` | The shortlink (`<link>` and `Link` header), the REST API discovery (`<link>` and `Link` header; the API stays open), the comments and extra feed links (the main feed link stays), and `X-Redirect-By`. |
| `emoji` | The emoji detection script and styles, on the site and in embeds. Option `admin` (off) does the same in the administration and the classic editor. Emojis in feeds and e-mails keep their images. |
| `self_pings` | Pingbacks a post sends to another post of the same site, which WordPress 7.1 and later approve on their own. |
| `dashboard` | Four widgets for the dashboard, in the look of the cards, that move and hide from Screen Options like the others. `quick_actions`: a grid of shortcuts (new post, new page, upload media, moderate comments, view site, settings), each shown to the users who may do it. `updates`: what waits for an update (WordPress, plugins, themes), with the version it goes from and to and the number in the title, `updates_shown` (5) listed; for the users who may update. `server_health`: the versions of WordPress and PHP, the memory in use against its limit and the disk space, for administrators only (the memory gauge is left out when PHP sets no limit). `content`: the content types the user can edit, with their published, draft and scheduled entries. `style` sets the titles of the boxes of the dashboard to one size. The texts come in English, French, Spanish, German, Italian, Portuguese and Dutch; option `labels` gives a text in a locale, as for the menu. Nothing is printed outside the dashboard. | the dashboard says little, and the numbers a team looks at first are one click away |
| `scheme` | The Pollora colour scheme of the administration: the dark violet of the logo for the admin bar and the side menu, the pink-to-orange gradient for buttons, focus rings and the current entry, the coral of the brand for links, a warm grey page under the dark text of core, amber for the update bubbles. Every pair of colours that carries text keeps a ratio of 4.5:1 or more (3:1 for a focus ring), as the scheme of core does. It is registered like a core scheme: it shows in the picker of the profile screen with its swatches, previews live, and drives the editor and the buttons through `--wp-admin-theme-color`. Option `default` (on): it is the scheme of every user who never picked another; a user who picks "Default" in the picker after the module is on keeps it, and the other schemes stay as they are. Off, the scheme is only one more choice in the picker. |


Eleven are **off by default**, because something may rely on them:

| Module | What goes | Turn it on when |
|---|---|---|
| `feeds` | RSS, RDF and Atom feeds answer a 404 (WordPress's own), and their links go. | no aggregator or podcast app reads the site |
| `embeds` | The site can no longer be embedded elsewhere: `/embed/` pages answer a 404, no oEmbed discovery link, no host script. The site still embeds others (YouTube, another WordPress), and the editor's oEmbed proxy stays. | nobody embeds the site's posts |
| `pings` | Pingbacks and trackbacks sent (`outgoing`) and received (`incoming`, with the `/trackback/` rules), and the HEAD requests sent to every media link on publication (`enclosures`). XML-RPC methods are left alone. | the site uses no ping service |
| `comments` | Comments and pings closed (`close`), and the Comments menu, admin bar entry, dashboard widget and Recent Comments widget gone (`hide_ui`), on every content type except those of `keep` (`['product']`: WooCommerce reviews). The `/wp/v2/comments` route stays: the editor's notes use it. | the site takes no comments |
| `nice_search` | `/?s=terms` moves to `/search/terms/` (301), and Yoast SEO advertises that URL. A search with other parameters keeps its URL. Needs pretty permalinks. | caches and analytics can follow the new URL |
| `admin` | The administration, lighter: the Events and News widget (a request to wordpress.org each time it loads) and the welcome panel (`dashboard`), the footer text and the version and update notice (`footer`), the assets WordPress 7.2 prefetches from the login screen and the dashboard (`prefetch`), the Post via email settings (`post_by_email`), the WordPress menu of the admin bar (`wp_logo`), the first entry of the Tools menu, Available Tools (`available_tools`; Import, Export and Site Health stay). Option `admin_bar` (off) also hides the admin bar on the site, never in the administration. The Heartbeat is left alone: it keeps the editing locks and the autosave. | nobody needs these screens; updates stay on the Updates screen |
| `menu` | The side menu with fewer entries. On by default once the module is on, option `content` gathers the post types that have an entry of their own into one (pages first), named by `content_label` (`'Content'`, shown as `Contenus` in French, `Inhalte` in German, and so on). Media stay apart. `content_exclude` keeps post types out (`['product']`); `content_only` names the ones to gather (`['post', 'page', 'attachment']`) and turns the automatic choice off; `'content' => false` leaves only your own groups. Option `groups` gathers any entries into groups: `'Administration' => ['users.php', 'plugins.php', 'options-general.php']`. Option `labels` gives a label its text in each locale, the one of the user is shown: `'labels' => ['Administration' => ['fr_FR' => 'Administration', 'en' => 'Administration']]`; a key is a locale or only a language, and a label with no text for the locale is shown as written. A group is one entry, placed where its first entry was, with that entry's icon. Its submenu lists each gathered entry with its icon, then the screens under it, none dropped (so the taxonomies of a post type follow it), and the group of the current screen opens in place with nothing to hover. The colours come from the admin colour scheme. A group needs two entries that exist; the other entries stay where they are. Option `shop` gathers the entries WooCommerce and its extensions add (WooCommerce, Products, Payments, Analytics, Marketing...) into one entry named by `shop_label` (`'Shop'`, shown as `Boutique` in French, translated like `content_label`): `'group'` makes it a group like the others, with every other entry staying in the menu; `'immersive'` makes it a section, where a screen of the shop shows only the shop in the side menu, each entry with its own submenu, under a `Dashboard` link back to the rest of the administration, while every other screen shows the one entry. The shop is recognised by the names WooCommerce gives its entries, so a changed slug does not matter; `shop_include` adds slugs it does not know and `shop_exclude` keeps slugs out (`['woocommerce-marketing']`). The shop claims its entries before `content` does. On the React screens of WooCommerce (Analytics, Customers), which mark their own row as current once loaded, a small script printed in the footer keeps the group open. Three more options work on their own, with `content` and `groups` on or off. `hide` takes entries off the menu (`['tools.php', 'edit-comments.php', 'edit.php?post_type=page']`, or a screen under an entry written `'parent>child'`: `'options-general.php>options-discussion.php'`); it is a comfort, not an access control: the screens stay reachable by their address, so keep using capabilities to forbid. `order` lists the top-level entries to show first, in order (`['edit.php?post_type=page', 'edit.php', 'upload.php']`); the others follow in their own order, and the separators stay in place, never doubled or at an end. `rename` gives an entry or a screen a new text (`['edit-comments.php' => 'Feedback']`), translated through `labels` (`'labels' => ['Feedback' => ['fr' => 'Retours']]`); a counter next to the title is kept. Two options (on) change the frame of the menu on screens 961 pixels wide and more: `site_header` puts the name of the site (with its icon, or its first letter) in the admin bar above the menu, with the button that folds the menu right after it, so the bar and the menu share one width, and `user_card` pins a card at the bottom of the menu with the avatar, name and role of the user, and a box that opens on hover (profile, log out) in place of the account entry of the admin bar. The folded menu keeps both: the avatar alone, the box opening beside it. The filter `comb_account_actions` adds entries to the box: `add_filter('comb_account_actions', fn (array $actions): array => [...$actions, ['label' => 'Billing', 'url' => '/billing', 'icon' => 'profile']])` (`icon` is `profile`, `logout`, `chevron` or empty). Below 961 pixels WordPress keeps its own bar and menu. | the menu has more entries than the team uses, or in a poor order |
| `notices` | The notices plugins print above every screen of the administration (`.notice`, `.updated`, `.error`, `.update-nag`) gathered into a notification hub, so the screen starts with its own content: a bell in the admin bar, printed by WordPress so that it does not pop in, opens a drawer on the right of the screen. A small script, printed in the footer of the administration, does it, now and for notices a script adds later: without JavaScript the notices stay as WordPress prints them. Each notice gets an icon for its severity (error, warning, success, information), in the colour of its own border, which the drawer then drops. The bell counts the notices you have not seen yet, and the drawer marks them; the browser remembers which it showed you (`localStorage`, so it is per browser, not per user). An empty drawer says `empty` (`'No notifications'`, translated). Stay in place: errors, the notices of the settings API, and, on a screen you land on after an action (saved, deleted, activated), the success notices. The notices are gathered from `threshold` of them (`1`, so all of them). The drawer closes with Escape, a click outside it or the bell, the focus moves into it and goes back to the bell, the bell is a real button (`aria-expanded`, `aria-controls`) with a status for screen readers. Options `title` (`'Notifications'`) and `empty` name the hub and its empty drawer; option `labels` gives their text in each locale: `'labels' => ['Notifications' => ['fr_FR' => 'Alertes']]`. Nothing is printed on the site. | plugins stack notices above the content |
| `lists` | The list tables and long settings screens, easier to use, in pure CSS that takes its colours from the admin colour scheme. Options (on once the module is, except `row_actions`): `row_ids` puts the ID of the post first among the row actions (`ID: 42`) in every list of posts, pages, custom post types and media, as WooCommerce does for its products, which keep their own; `row_actions` (off, it makes a long list heavier) keeps Edit, Trash and View always visible instead of on hover, with larger touch targets under 782px; `sticky_save` sticks the Save bar of the classic settings screens to the bottom of the window; `sticky_header` keeps the header row of the list tables below the admin bar while scrolling. Option `density` is `'comfortable'` (the default, nothing changes) or `'compact'`, tighter rows. | long lists, editors who work on a phone or a small laptop |
| `polish` | A lighter, more even look for the administration, in CSS that takes its colours from the admin colour scheme. Options (all on once the module is): `cards` gives the meta boxes, dashboard widgets, cards, plugin cards and tables one thin border, one corner radius and no shadow (the radius is the custom property `--comb-radius`, 6px); `primary_actions` fills the Add button next to a screen title (Add Page, Add Post...) with the accent of the colour scheme, like a primary button; `screen_links` turns the Screen Options and Help tabs under the admin bar into two small icons (a gear and a question mark, their text kept as a tooltip and for screen readers); `status_pills` turns the states after a title in the lists (Draft, Pending, Scheduled, Private, Sticky...) into small pills, without the dash and the commas. `table_rows` draws the rows of the lists at one height, with a thin line, no zebra stripes and a faint accent under the pointer; `content_panel` puts the content on a white panel with a rounded corner against the bar and the menu (a small corner of the menu colour, 12 pixels, ties them), and the Site Editor takes the same colour behind its content; `filter_tabs` turns the filters above a list (All, Published, Drafts...) into tabs. `menu_width` widens the side menu, in pixels (`240`, as in the Site Editor; `160` is the width of WordPress and changes nothing) and `folded_width` the folded menu (`64`; `36` or less is WordPress's own rail), the menu keeping WordPress's width on small screens. The sub-menus of the side menu and of the admin bar share one look: rounded, with a soft shadow and a plain hover, the bar's sub-menu flat against its parent and the side one flat against the menu. | an administration that looks heavy or uneven |
| `screen` | Default Screen Options for the administration, so a new account starts with a useful setup. Option `per_page` (`50`, `0` leaves WordPress alone): items per page of the list tables of the content types, taxonomies, users and media. Option `hidden_columns` (`[]`): column ids hidden by default in the list tables, `['author', 'tags', 'comments']`. Option `hidden_meta_boxes` (`[]`): meta box ids hidden by default on the edit screens, `['postcustom', 'slugdiv']`. A value the user saved from Screen Options always wins. | you want the same comfortable setup for every new account |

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

### The administration

The modules `menu`, `notices`, `lists`, `screen`, `polish`, `dashboard` and `scheme` work on the look and the use of the administration, not on what WordPress prints. They take their colours from the admin colour scheme, so they follow the one each user picked. A typical setup:

```php
return [
    'menu' => ['shop' => 'group', 'groups' => ['Administration' => ['users.php', 'plugins.php']]],
    'notices' => true,
    'lists' => ['density' => 'compact'],
    'screen' => ['per_page' => 50, 'hidden_columns' => ['author', 'tags', 'comments']],
    'polish' => ['menu_width' => 240, 'folded_width' => 64],
];
```

On screens 961 pixels wide and more, the `menu` module (options `site_header` and `user_card`, on) puts the name of the site and the fold button in the admin bar and a card with the user at the bottom of the menu. The filter `comb_account_actions` adds entries to the box of that card:

```php
add_filter('comb_account_actions', fn (array $actions): array => [
    ...$actions,
    ['label' => 'Billing', 'url' => '/billing', 'icon' => 'profile'],
]);
```

`icon` is `profile`, `logout`, `chevron`, or empty for none. Below 961 pixels WordPress keeps its own bar and menu.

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

