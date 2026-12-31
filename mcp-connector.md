# MCP Connector

Let an AI assistant such as Claude manage a site's content, with the permissions of the WordPress user who approved it and no more.

The feature is split in three packages, so that you can take only what you need. All three run on a **classic WordPress, on Bedrock and on Pollora**: nothing in them assumes where WordPress or its content directory lives, and every URL comes from `home_url()` and `rest_url()`.

| Package | What it is | Take it when |
|---|---|---|
| [`pollora/mcp-connector`](https://github.com/Pollora/McpConnector) | The plugin: content tools, the OAuth screen, a settings page | You want Claude to connect to a site by URL, with nothing to code |
| [`pollora/content-abilities`](https://github.com/Pollora/content-abilities) | The content abilities alone: posts, taxonomies, media, menus, users, options | You build your own connection or your own plugin and only need the abilities |
| [`pollora/oauth-server`](https://github.com/Pollora/oauth-server) | An OAuth 2.1 authorization server, as a library | Your plugin needs remote clients to authenticate with their own tokens |

The abilities are declared for the WordPress [Abilities API](abilities.md) (WordPress 6.9 or later) and published over MCP by the [MCP Adapter](https://github.com/WordPress/mcp-adapter).

## Install the plugin

```bash
composer require pollora/mcp-connector
composer require wordpress/mcp-adapter
```

On a project that installs plugins with Composer (Bedrock, or a Pollora project), `composer/installers` places both under the plugins directory. On a classic site, download the zip of the [latest release](https://github.com/Pollora/McpConnector/releases/latest) and upload it from **Plugins → Add New**.

It needs PHP 8.3, WordPress 6.9, pretty permalinks and HTTPS (plain HTTP works locally only). The MCP Adapter is not on wordpress.org, hence the separate install: take it from Composer or from its GitHub release. The plugin's settings page states what is missing and prints the command that fixes it.

On Pollora, activate the plugin with its file name: `php artisan pollora:plugin:activate mcp-connector/mcp-connector.php`.

### The web server must serve `/.well-known/`

This is the most common reason a connection fails, and it fails silently: the request never reaches PHP, so no WordPress log shows it. Discovery documents live at the site root (RFC 8414 and RFC 9728), and the usual rule that denies hidden files blocks them.

```nginx
# Wrong: also blocks /.well-known/
location ~ /\. { deny all; }

# Right: keep the RFC 8615 carve-out
location ~* /\.(?!well-known\/) { deny all; }
```

Check both documents answer with JSON:

```bash
curl -s https://example.com/.well-known/oauth-protected-resource
curl -s https://example.com/.well-known/oauth-authorization-server
```

DDEV's default nginx configuration blocks them too, so a local site can answer 403 there while a server with the carve-out works. Behind a CDN, exclude `/oauth/authorize` from any rule that caches pages with an explicit lifetime: a cached authorization redirect carries somebody else's one-time code.

## Connect Claude

Activate the plugin and open **Settings → MCP Connector**. Until a client holds a live access token, that address opens a setup assistant that checks the environment (and states the exact change for any failure), lets you choose read-only mode and whether clients may register themselves, then hands you the server URL, of the form `https://example.com/wp-json/mcp/connector`, with a walkthrough per client. A last step runs a real connection end to end and reports which stage stopped.

In Claude, add a custom connector with that URL, sign in to WordPress when Claude sends you to the site, read what it asks for, and approve. Claude either registers itself as a client or identifies itself with the address of its metadata document, so there is nothing to create beforehand.

Once a client is connected, the settings page opens on its panels: Dashboard, Connect, Tools, Security, Applications and Advanced. **Applications** lists the clients and the tokens they hold, and revokes them. A token carries the scope you approved (`read`, or `read` and `write`) and reaches only the MCP routes: it does not open the rest of the REST API. The tools are grouped (posts and pages, taxonomies, media, menus, users, site information) and each group can be switched off; users are off by default.

## Use the abilities in your own plugin

Nothing is published until you ask. From a mu-plugin:

```php
use Pollora\Abilities\Domain\Model\NamespacedExposure;
use Pollora\ContentAbilities\ContentAbilities;

(new ContentAbilities(new NamespacedExposure('acme', readOnly: true)))->register();
```

This publishes `acme/get-posts`, `acme/get-terms` and the other reading abilities. Drop `readOnly` to publish the writing ones as well. Every ability checks the capabilities of the current user.

The second argument picks the groups: `content`, `taxonomy`, `media`, `navigation`, `site` and `users`. Users are left out by default, since listing them exposes login names and roles.

| Filter | Decides |
|---|---|
| `pollora/content_abilities/groups` | The groups that exist; add your own there |
| `pollora/content_abilities/addressable_post_types` | The post types an agent may address (public and REST-visible by default) |
| `pollora/content_abilities/writable_options` | The site options an agent may write (title and tagline by default) |
| `pollora/content_abilities/field_sources` | The custom field sources described to the agent |

### Preview, undo and content written by others

Since content-abilities 0.2, which MCP Connector 3.3 ships:

- Every writing ability can say what a call would change, without writing, and put it back. This is a PHP interface (`preview()` and `restore()` on the registered ability) used by [pollora/adi](https://github.com/Pollora/adi). It adds no MCP tool and no REST route, and it checks no right: the caller checks the permission of the ability first. Removing for good cannot be undone (a term, a media file, a menu item, a post deleted with `force`).
- The abilities that can return text written by others than the site's trusted editors declare `meta.untrusted`, so that a caller can ask a person before the writes that follow.

A plugin that bundles the package requires its bootstrap files itself, so that the newest copy on the site serves every plugin whatever the loading order:

```php
require_once __DIR__ . '/vendor/pollora/abilities/bootstrap.php';
require_once __DIR__ . '/vendor/pollora/content-abilities/bootstrap.php';
```

## Add OAuth to your own plugin

`pollora/oauth-server` gives a plugin the server MCP Connector uses: authorization code flow with mandatory PKCE (S256), refresh token rotation with replay detection, token revocation, clients identified by their metadata document, dynamic client registration with a rate limit and a cap, and bearer authentication. Client secrets are stored as password hashes, tokens and codes as SHA-256 digests.

```php
use Pollora\OAuthServer\Configuration;
use Pollora\OAuthServer\OAuthServer;

$server = new OAuthServer(new Configuration(
    restNamespace: 'my-plugin/v1',
    resourceUrl: fn () => rest_url('my-plugin/v1/mcp'),
    resourceRoute: 'my-plugin',
    tokenRoutes: ['my-plugin'],
    capability: fn () => 'edit_posts',
    registrationOpen: fn () => true,
));

$server->register();
```

`tokenRoutes` lists the only REST routes a token alone may reach. `capability` and `registrationOpen` are closures because they follow settings an administrator can change: they are asked at each request.

To read what the current request was granted, use `Scope::currentAllowsWrite()`.

## How a client identifies itself

The MCP specification of 2026-07-28 recommends OAuth Client ID Metadata Documents: the `client_id` is an HTTPS URL, and the server reads there the client's name and redirect addresses. Nothing is stored in the list of clients. Dynamic registration, which the specification deprecates, still works.

Since oauth-server 0.2 and the MCP Connector release that ships it, both are accepted while registration is open. A library user can set them apart with `clientDocumentsOpen`, and decide on hosts with the filter named by `Names::$clientHostFilter` (`mcp_connector_oauth_client_host_allowed` with the plugin).

Fetching a document is the one request the server sends to an address a stranger chose. It goes only to a public address, without following redirects, pinned to the address that was checked. It needs the PHP cURL extension, and nothing is fetched through a WordPress HTTP proxy.

A plugin that already ran its own server passes the option, cron and filter names it has always used, through `Names`, so that the clients, tokens and schedule of an existing site carry over. The filters are `maxClientsFilter` (the cap on self-registered clients, 100 by default) and `rateLimitFilter` (`['limit' => 20, 'window' => 3600]`).

## Security model

- A token acts as the user who approved it, never beyond their capabilities.
- `plain` PKCE is neither advertised nor accepted.
- Spending a refresh token twice revokes the whole family.
- Deleting a user revokes their tokens.
- Registration is rate limited per address and capped; an administrator can close it.
- From `pollora/oauth-server` 0.3.1 (MCP Connector 3.3): a redirect URI with a space, a control character, a backslash, a direction mark or user information is refused; the consent screen says that a self-registered client is unverified and where access goes; an authorization code presented twice revokes what it granted; 30 wrong client secrets from one address for one client are answered 429 for ten minutes; one address keeps at most ten registrations that never connected, the next one replacing its oldest. Behind a reverse proxy, every visitor may share that address.
- A client running on your computer cannot prove its identity, and the consent screen says so.
- An access token is honoured by REST requests only, so it opens neither `admin-ajax.php` nor the consent screen. This needs `pollora/oauth-server` 0.2.1 or MCP Connector 3.1.1: update from any earlier version, then revoke under **Applications** any write access you do not recognise.

## Upgrading to MCP Connector 3.0

The OAuth server moved into `pollora/oauth-server`, so the PHP classes that were under `Pollora\McpConnector\OAuth` are gone: this is the reason for a new major version. Options, scheduled events and filters keep their names, so connected clients and issued tokens keep working through the upgrade. Code that called those classes directly should use `pollora/oauth-server` instead.
