# Discovery System

The Pollora Discovery system provides automatic component discovery in your application, WordPress themes, and Laravel modules. It uses a modern architecture inspired by Tempest Framework while leveraging Spatie's structure discovery capabilities to identify and process different types of components according to your needs.

The engine lives in its own package, [`pollora/discovery`](https://github.com/Pollora/discovery), which the framework installs and wires: in a Pollora project there is nothing to install. The package also runs without Laravel, in a WordPress plugin or any PHP project; see [Outside Laravel](#outside-laravel).

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Where to Put Your Classes](#where-to-put-your-classes)
- [Built-in Discovery Classes](#built-in-discovery-classes)
- [Skipping Discovery](#skipping-discovery)
- [API Usage](#api-usage)
- [Creating Custom Discovery Classes](#creating-custom-discovery-classes)
- [Discovery Engine](#discovery-engine)
- [Caching System](#caching-system)
- [Outside Laravel](#outside-laravel)
- [Console Commands](#console-commands)
- [Configuration](#configuration)
- [Usage Examples](#usage-examples)
- [Migration from Old Discoverer](#migration-from-old-discoverer)
- [Troubleshooting](#troubleshooting)

## Overview

The Discovery system automatically scans your codebase to find and register components like:

- **Custom Post Types** with `#[PostType]` attributes
- **Custom Taxonomies** with `#[Taxonomy]` attributes
- **Scheduled Tasks** with `#[Schedule]` attributes (with `pollora/schedule`)
- **WordPress Hooks** with `#[Action]` and `#[Filter]` attributes
- **REST API Routes** with `#[WpRestRoute]` attributes
- **Custom Components** through extensible discovery classes

### Key Features

- **Modern API**: Inspired by Tempest Framework's discovery system
- **Performance Optimized**: Built on Spatie's structure discoverer with caching
- **Domain-Driven Design**: Clean architecture with proper separation of concerns
- **Extensible**: Easy to create custom discovery classes for any component type
- **Type Safe**: Full PHPDoc coverage and strict type declarations
- **Laravel Integration**: Seamless integration with Laravel's service container
- **Standalone**: the engine (`pollora/discovery`) runs without Laravel's application

## Architecture

### Core Components

```
┌─────────────────────────────────────────────────────────────┐
│                    DiscoveryManager                         │
│                   (High-level API)                         │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    DiscoveryEngine                          │
│                 (Orchestration Layer)                      │
└──────────────────────────┬──────────────────────────────────┘
                           │
    ┌──────────────────────┼──────────────────────┐
    │                      │                      │
┌───▼─────────┐  ┌─────────▼──────┐  ┌───────────▼──────────┐
│ Discovery   │  │   Discovery    │  │   Discovery Cache    │
│ Locations   │  │   Classes      │  │   (Spatie driver)    │
└─────────────┘  └────────────────┘  └──────────────────────┘
```

### Discovery Flow

1. **Registration**: Discovery classes are registered with unique identifiers
2. **Location Setup**: Discovery locations (namespaces + paths) are configured
3. **Discovery Phase**: Engine scans all locations using registered discoveries
4. **Application Phase**: Discovered items are applied/registered with the framework
5. **Caching**: Results are cached for performance in production

## Where to Put Your Classes

Discovery scans these folders by default. A class placed in one of them is found with no registration:

| Context | Scanned folder |
|---|---|
| Project | `app_path()` |
| Theme | `<theme>/app`, otherwise `<theme>/src`, otherwise nothing (never both) |
| Laravel module | `<module>/app`, enabled modules only |
| Plugin | `<plugin>/app`, otherwise `<plugin>/src`; a plugin with neither is scanned in its other top-level folders, except `node_modules`, `vendor`, `bower_components`, `build`, `dist`, `public` and similar build or dependency folders |

`vendor/` is not scanned. The default theme (`pollora/theme-default`) is a working example: `app/Cms/StyleLayers.php` (two `#[Action]`) and `app/Providers/AssetServiceProvider.php` and `MenuServiceProvider.php` are all found without any registration.

`addLocation()` (see [API Usage](#api-usage)) is only for extra folders outside these defaults.

## Built-in Discovery Classes

The framework registers the discoveries below. The identifier is what `php artisan discovery:run --discovery=<id>` and `DiscoveryManager::getDiscoveredItems('<id>')` expect.

| Identifier | Trigger | Package |
|---|---|---|
| `hooks` | `#[Action]`, `#[Filter]`, `#[Async]` | framework |
| `post_types` | `#[PostType]` | framework |
| `taxonomies` | `#[Taxonomy]` | framework |
| `ajax` | `#[Ajax]` | framework |
| `ability` | `#[Ability]` | framework |
| `service_providers` | any concrete `ServiceProvider` (no attribute) | framework |
| `schedules` | `#[Schedule]` | `pollora/schedule` |
| `wp_rest_routes` | `#[WpRestRoute]` | `pollora/wp-rest` |
| `meta` | `#[PostMeta]`, `#[TermMeta]`, `#[UserMeta]`, `#[CommentMeta]` | `pollora/meta` |
| `roles` | `#[Role]`, `#[ModifyRole]` | `pollora/roles` |
| `block_bindings` | `#[BlockBinding]` | `pollora/block-bindings` |
| `wp_cli_commands` | `#[WpCli]`, `#[Command]` | `pollora/wp-cli` |

Only the first six live in the framework; the others are active when their package is installed. `service_providers` is why a service provider placed in a discovered folder is registered with no extra step.

The sections below detail the most common ones.

### PostType Discovery
**Location**: `Pollora\PostType\Infrastructure\Services\PostTypeDiscovery`
**Discovers**: Classes with `#[PostType]` attributes

```php
#[PostType('product')]
#[PublicPostType]
class Product
{
    // Post type implementation
}
```

### Taxonomy Discovery
**Location**: `Pollora\Taxonomy\Infrastructure\Services\TaxonomyDiscovery`
**Discovers**: Classes with `#[Taxonomy]` attributes

```php
#[Taxonomy('product-category')]
#[Hierarchical]
class ProductCategory
{
    // Taxonomy implementation
}
```

### Schedule Discovery
**Location**: `Pollora\Schedule\Infrastructure\Services\ScheduleDiscovery`
**Discovers**: Methods with `#[Schedule]` attributes

```php
class TaskManager
{
    #[Schedule('daily')]
    public function cleanupTempFiles(): void
    {
        // Scheduled task implementation
    }
}
```

### Hook Discovery
**Location**: `Pollora\Hook\Infrastructure\Services\HookDiscovery`
**Discovers**: Methods with `#[Action]` or `#[Filter]` attributes

```php
class UserHooks
{
    #[Action('user_register')]
    public function onUserRegister(int $userId): void
    {
        // Action handler
    }

    #[Filter('the_content')]
    public function filterContent(string $content): string
    {
        // Filter handler
        return $content;
    }
}
```

### WP REST Discovery
**Location**: `Pollora\WpRest\Infrastructure\Services\WpRestDiscovery`
**Discovers**: Classes with `#[WpRestRoute]` attributes, and their `#[Method]` methods

```php
use Pollora\Attributes\WpRestRoute;
use Pollora\Attributes\WpRestRoute\Method;
use Pollora\WpRest\Permissions\Everyone;

#[WpRestRoute('app/v1', '/products', permissionCallback: Everyone::class)]
class ProductsApi
{
    #[Method('GET')]
    public function getProducts(): array
    {
        // REST endpoint implementation
        return [];
    }
}
```

A route that declares no `permissionCallback` is refused since `pollora/wp-rest` 2.0: see [WP REST API](wp-rest-api.md#routes-without-a-permission).

## Skipping Discovery

### Excluding a Class Entirely

Use the `#[SkipDiscovery]` attribute to prevent a class from being processed by the discovery engine. The class is completely invisible to all discoveries.

```php
use Pollora\Attributes\SkipDiscovery;

#[SkipDiscovery]
class InternalHelper
{
    // This class will never be discovered, regardless of its attributes
}
```

This is useful for:
- Base classes or abstract helpers that should not be auto-registered
- Test fixtures or development-only classes
- Classes with attributes that are processed by external systems

### Selective Exclusion with `except`

Sometimes you want a class to be ignored by most discoveries but still processed by specific ones. Use the `except` parameter to list the discovery classes that should still see the class:

```php
use Pollora\Attributes\SkipDiscovery;
use Pollora\Hook\Infrastructure\Services\HookDiscovery;

#[SkipDiscovery(except: [HookDiscovery::class])]
class SpecializedHookHandler
{
    #[Action('init')]
    public function onInit(): void
    {
        // This hook WILL be discovered (HookDiscovery is in the except list)
    }
}
```

In this example, the class is skipped by `PostTypeDiscovery`, `ServiceProviderDiscovery`, `ScheduleDiscovery`, etc. — but `HookDiscovery` will still process it and register the `#[Action]` attribute.

You can list multiple discovery classes:

```php
#[SkipDiscovery(except: [HookDiscovery::class, ScheduleDiscovery::class])]
class MyClass
{
    // Only hooks and schedules will be discovered
}
```

### Config-Level Exclusions

For cases where you cannot modify the source code (third-party packages, vendor classes), use the `config/discovery.php` configuration file to exclude classes or paths globally.

Publish the config file:

```bash
php artisan vendor:publish --tag=pollora-config
```

Then configure the exclusions:

```php
// config/discovery.php
return [
    /*
     * Fully qualified class names to exclude from discovery.
     */
    'skip_classes' => [
        App\Legacy\OldController::class,
        SomeVendor\Package\InternalHelper::class,
    ],

    /*
     * Path patterns to exclude from discovery scanning.
     * Matched with str_contains() — use directory names or partial paths.
     */
    'skip_paths' => [
        '/Fixtures/',
        '/Tests/',
        '/stubs/',
    ],
];
```

Config-level exclusions are checked without reflection: `skip_classes` against the exact class name, `skip_paths` with `str_contains()` on the file path.

### How It Works

The scan only *lists* the class: it still appears in the scan result and in the cache. To decide what to do with it, the engine reads the `#[SkipDiscovery]` attribute through reflection (`new ReflectionClass(...)`), for every class that carries it, with or without `except`. A fully skipped class is therefore still autoloaded; it is just never handed to any discovery.

- Classes **without** the attribute cost nothing extra.
- `skip_classes` and `skip_paths` are checked without reflection, so they are the cheaper way to exclude a class you cannot edit.

## API Usage

### Using the Discovery Manager

```php
use Pollora\Discovery\Application\Services\DiscoveryManager;

// Get the discovery manager from container
$discoveryManager = app(DiscoveryManager::class);

// Add discovery locations
$discoveryManager->addLocation('MyTheme\\', get_stylesheet_directory() . '/app');

// Run discovery and apply all results
$discoveryManager->run();

// Or run discovery phases separately
$discoveryManager->discover();  // Discovery phase only
$discoveryManager->apply();     // Application phase only
```

### Getting Discovery Information

```php
// Check if a discovery is registered
if ($discoveryManager->hasDiscovery('post_types')) {
    $items = $discoveryManager->getDiscoveredItems('post_types');
    echo "Found " . count($items) . " post types\n";
}

// Get all registered discoveries
$discoveries = $discoveryManager->getDiscoveries();

// Get all discovery locations
$locations = $discoveryManager->getLocations();
```

### Cache Management

```php
// Clear discovery caches
$discoveryManager->clearCache();
```

### The cache manager contract

Between the engine and the disk sits a cache manager. Since `pollora/discovery` 0.4.0 its contract is `Pollora\Discovery\Domain\Contracts\DiscoveryCacheManagerInterface` (`getStructuresForLocation()`, `scans()`, `clearCache()`, `classesMissingFromCache()`, `isCacheEnabled()`, `getCacheDriver()` and `getStaticCacheSize()`), and `DiscoveryEngine` takes and returns that interface. `DiscoveryCacheManager` is the implementation and is `final`.

This is a breaking change for code that relied on the class itself:

- A class that extends `DiscoveryCacheManager` no longer loads. Implement `DiscoveryCacheManagerInterface` instead, or wrap the manager and delegate to it.
- A test that mocks `DiscoveryCacheManager` fails, because Mockery cannot double a `final` class. Double `DiscoveryCacheManagerInterface`.
- Code that type-hints the concrete class for what `DiscoveryEngine::getCacheManager()` returns must type-hint the interface.

An application that only calls `clearCache()` on the discovery manager, or builds the engine as shown in [Outside Laravel](#outside-laravel), is not affected.

## Creating Custom Discovery Classes

> **Extension author API:** The `Pollora\Discovery\Domain\Contracts\*` and `Pollora\Discovery\Domain\Services\*` namespaces are the **stable public contracts** for building custom discoveries. These types are intentionally exposed to extension authors and will follow semantic versioning guarantees.

### 1. Basic Discovery Class

```php
<?php

declare(strict_types=1);

namespace MyTheme\Discovery;

use MyTheme\Attributes\CustomComponent;
use Pollora\Discovery\Domain\Contracts\DiscoveryInterface;
use Pollora\Discovery\Domain\Contracts\DiscoveryLocationInterface;
use Pollora\Discovery\Domain\Contracts\ReflectionCacheInterface;
use Pollora\Discovery\Domain\Services\IsDiscovery;
use Spatie\StructureDiscoverer\Data\DiscoveredStructure;

/**
 * Custom Component Discovery
 *
 * Discovers classes with the CustomComponent attribute
 */
final class CustomComponentDiscovery implements DiscoveryInterface
{
    use IsDiscovery;

    public function __construct(
        private readonly MyComponentService $componentService
    ) {}

    public function discover(DiscoveryLocationInterface $location, DiscoveredStructure $structure, ?ReflectionCacheInterface $reflectionCache = null): void
    {
        // Only process classes
        if (!$structure instanceof \Spatie\StructureDiscoverer\Data\DiscoveredClass) {
            return;
        }

        // Check for our custom attribute
        $customAttribute = null;
        foreach ($structure->attributes as $attribute) {
            if ($attribute->class === CustomComponent::class) {
                $customAttribute = $attribute;
                break;
            }
        }

        if ($customAttribute === null || $structure->isAbstract) {
            return;
        }

        // Collect the discovered class
        $this->getItems()->add($location, [
            'class' => $structure->getFcqn(),
            'attribute' => $customAttribute,
            'structure' => $structure,
        ]);
    }

    public function apply(): void
    {
        foreach ($this->getItems() as $discoveredItem) {
            [
                'class' => $className,
                'attribute' => $attribute,
                'structure' => $structure
            ] = $discoveredItem;

            try {
                // Register the component through your service
                $this->componentService->registerComponent($className);
            } catch (\Throwable $e) {
                error_log("Failed to register component {$className}: " . $e->getMessage());
            }
        }
    }

    public function getIdentifier(): string
    {
        return 'custom_components';
    }
}
```

`discover()` takes three parameters, as `DiscoveryInterface` declares them: a class that leaves out the third one fails to load with a fatal error ("must be compatible with `DiscoveryInterface::discover()`"). `$reflectionCache` is an optional `ReflectionCacheInterface` that the engine passes to every discovery: ask it for the reflection of a class, its attributes or its methods instead of reflecting again, so that all the discoveries share the work. Ignore it if your discovery needs no reflection.

Two properties of what Spatie hands to `discover()` are easy to get wrong: `$structure->name` is the short class name (use `$structure->getFcqn()` for the fully qualified one), and the entries of `$structure->attributes` carry the attribute's class name in `->class`.

### 2. Path-Aware Discovery Class

`DiscoversPathInterface` declares a `discoverPath()` method for discoveries that read files rather than classes. The engine does not call it yet: a discovery that needs files reads them from its location in `discover()` or `apply()`.

### 3. Registering Custom Discovery

Discovery classes are **automatically registered** by the framework. You only need to bind your discovery in a service provider, under a name ending with `Discovery` — the `DiscoveryRegistrar` will detect it and add it to the engine.

```php
<?php

namespace MyTheme\Providers;

use Illuminate\Support\ServiceProvider;
use MyTheme\Discovery\CustomComponentDiscovery;

class ThemeServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        // Just register as a singleton — auto-registration handles the rest
        $this->app->singleton(CustomComponentDiscovery::class);
    }
}
```

That's it. The `DiscoveryRegistrar` loops over the container bindings and keeps every one whose **key** ends with `Discovery`, then resolves it and checks that it implements `DiscoveryInterface`. It registers it with the engine using the identifier returned by `getIdentifier()`. The rules:

- The test is on the binding key, not on the class: `$this->app->singleton(Foo::class, fn () => new ComponentScanner)` is ignored, and so is a class named `ComponentScanner` bound under its own name.
- A singleton is not required: `bind()` works too (the binding is resolved once per run, then the engine keeps the instance).
- `$this->app->instance(...)` is not supported: such a binding is not listed, so it is never found.
- If two discoveries return the same `getIdentifier()`, the second one is skipped silently. A resolution error is only logged at debug level.

> **How it works:** During the engine's `discover()` phase, the registrar iterates over container bindings, resolves any that look like discovery classes, and calls `addDiscovery()` automatically. No manual wiring needed.

## Discovery Engine

### Engine Configuration

```php
use Pollora\Discovery\Domain\Contracts\DiscoveryEngineInterface;
use Pollora\Discovery\Domain\Models\DiscoveryLocation;

/** @var DiscoveryEngineInterface $engine */
$engine = app(DiscoveryEngineInterface::class);

// Add discovery locations
$engine->addLocation(new DiscoveryLocation('App\\', app_path()));
$engine->addLocation(new DiscoveryLocation('MyTheme\\', get_stylesheet_directory() . '/app'));

// Discoveries are auto-registered from container bindings named *Discovery.
// Manual registration is no longer needed.

// Run discovery
$engine->run(); // Discovery + Apply
// or
$engine->discover(); // Discovery only
$engine->apply();    // Apply only
```

### Retrieving Discoveries

```php
// Get specific discovery
$postTypeDiscovery = $engine->getDiscovery('post_types');
$discoveredItems = $postTypeDiscovery->getItems()->all();

// Get all discoveries
$allDiscoveries = $engine->getDiscoveries();

// Get all locations
$locations = $engine->getLocations();
```

## Caching System

### What is cached

A scan lists the classes of a location sorted by name, not in the order the file system returns them (`pollora/discovery` 0.3.2). The order in which providers, hooks or post types are registered, and the order `pollora status` prints them, is therefore the same on every machine and after every cache clear. Code must not depend on that order; it just stays stable.

Discovery scans each location once per process and keeps the result in memory. Outside debug mode, scans are also stored in Laravel's cache, through Spatie's `LaravelDiscoverCacheDriver` under the `pollora` prefix, one entry per location. In debug mode (`APP_DEBUG=true`) the persistent cache is off and every request scans the disk; a location whose scan takes more than 250 ms is logged, as it usually holds `node_modules`, `vendor` or a build output.

To use another store, or another Spatie driver, set `structure-discoverer.cache` in `config/structure-discoverer.php`:

```php
return [
    'cache' => [
        'driver' => \Spatie\StructureDiscoverer\Cache\LaravelDiscoverCacheDriver::class,
        'store' => 'redis',
    ],
];
```

### The warm cache costs no file access

Once a location is cached, discovery does not read, list or stat any source file: it takes the entry from the cache and rebuilds the discoveries from it. The cache of a location is read once per request (the entry is fetched with a single `get()` after the `has()` check, not once more per call), and a cold scan, which still reads the files, writes it once. This is locked by tests that count file accesses, not by timings.

For orientation, `php tests/Benchmark/warm-cache.php` in `pollora/discovery` measures 200 classes at about 7.9 ms cold and 0.24 ms warm (a developer's machine, informative only: the guarantee is the counted accesses).

The other side of the coin: **nothing invalidates the cache by modification time**. A file edited, added or removed is not seen until the cache is cleared with `php artisan discovery:clear` (see below). Do it on each deployment.

### Clearing the cache

A class added after the cache was filled is not discovered until the cache is cleared:

```bash
php artisan discovery:clear
```

Nothing is logged or shown at runtime for such a class: it stays invisible to discovery (no hook, no post type, no route) until the cache is cleared. `php artisan pollora:doctor` is the only place it appears. The check:

- runs in the console only;
- reports OK without comparing anything in debug mode, since the cache is off;
- compares the class names found by a fresh scan with the names stored in the cache, so it reports classes that were *added*, not removed ones, nor cached ones that were edited;
- lists at most 20 classes (sorted), although the message gives the full count, and suggests `php artisan discovery:clear`;
- skips locations that have no cache entry.

> `DiscoveryCacheInterface` and `LaravelDiscoveryCache` are deprecated and removed in 15.0: nothing reads that cache.

## Outside Laravel

`pollora/discovery` runs without Laravel's application: in a WordPress plugin, a Bedrock site or any PHP project.

```bash
composer require pollora/discovery
```

Every dependency of the engine is optional. Without them, it builds classes by reflection, keeps no persistent cache and runs only the discoveries added to it:

```php
use Pollora\Discovery\Domain\Models\DiscoveryLocation;
use Pollora\Discovery\Infrastructure\Cache\Psr16DiscoverCacheDriver;
use Pollora\Discovery\Infrastructure\Services\DiscoveryCacheManager;
use Pollora\Discovery\Infrastructure\Services\DiscoveryEngine;

$engine = new DiscoveryEngine(
    // Optional: cache scans in any PSR-16 cache (transients, object cache)
    cacheManager: new DiscoveryCacheManager(new Psr16DiscoverCacheDriver($psr16Cache)),
);

$engine
    ->addLocation(new DiscoveryLocation('MyPlugin\\', __DIR__.'/src'))
    ->addDiscovery('shortcodes', new ShortcodeDiscovery)
    ->run();
```

Two contracts let an environment plug in: `InstanceResolverInterface` builds the classes discovery needs (`ContainerInstanceResolver` wraps any PSR-11 container), and `DiscoveryRegistrarInterface` adds the environment's discoveries before each run, as the framework's `DiscoveryRegistrar` does with the container. See the [package README](https://github.com/Pollora/discovery#readme).

## Console Commands

### Run Discovery

```bash
# Run all discoveries (plus the Laravel module and framework module passes)
php artisan discovery:run

# Inspect one discovery, by identifier (see Built-in Discovery Classes)
php artisan discovery:run --discovery=post_types

# Clear the cache before running
php artisan discovery:run --clear-cache

# Show the performance statistics block
php artisan discovery:run --stats

# With --stats: show the trace if the statistics cannot be read
php artisan discovery:run --verbose-errors
```

The options are `--clear-cache`, `--discovery=`, `--stats` and `--verbose-errors`; `-v` is Symfony Console's global flag and adds nothing on success.

- Without options, the command prints a "Discovery Summary" with one line per identifier. `--stats` adds the "Performance Statistics" block; `--verbose-errors` only prints the trace when that block cannot be built.
- `--discovery=<id>` prints the items found, then asks "Apply discovered items?" (default yes), so it blocks in a script. It does not run the module passes of a plain run. An unknown identifier fails; note that the scheduled-task identifier is `schedules`, not `schedule`.
- `--clear-cache` does nothing in debug mode: with `APP_DEBUG=true` the persistent cache is off and the command prints "Cache is disabled - skipping cache clear".

### Clear Discovery Cache

```bash
# Clear all discovery caches
php artisan discovery:clear
```

## Configuration

### Service Provider Configuration

```php
// In a service provider — just register discoveries as singletons
public function register(): void
{
    $this->app->singleton(MyComponentDiscovery::class);
    $this->app->singleton(MyServiceDiscovery::class);
}

// The DiscoveryRegistrar auto-detects them. No boot() wiring needed.
```

## Usage Examples

### Example 1: Theme Component Discovery

```php
<?php

namespace MyTheme\Discovery;

use MyTheme\Attributes\Component;
use Pollora\Discovery\Domain\Contracts\DiscoveryInterface;
use Pollora\Discovery\Domain\Contracts\DiscoveryLocationInterface;
use Pollora\Discovery\Domain\Contracts\ReflectionCacheInterface;
use Pollora\Discovery\Domain\Services\IsDiscovery;
use Spatie\StructureDiscoverer\Data\DiscoveredStructure;

final class ComponentDiscovery implements DiscoveryInterface
{
    use IsDiscovery;

    public function discover(DiscoveryLocationInterface $location, DiscoveredStructure $structure, ?ReflectionCacheInterface $reflectionCache = null): void
    {
        if (!$structure instanceof \Spatie\StructureDiscoverer\Data\DiscoveredClass) {
            return;
        }

        foreach ($structure->attributes as $attribute) {
            if ($attribute->class === Component::class) {
                $this->getItems()->add($location, [
                    'class' => $structure->getFcqn(),
                    'attribute' => $attribute,
                ]);
                break;
            }
        }
    }

    public function apply(): void
    {
        foreach ($this->getItems() as $item) {
            $this->registerComponent($item['class'], $item['attribute']);
        }
    }

    public function getIdentifier(): string
    {
        return 'theme_components';
    }

    private function registerComponent(string $className, $attribute): void
    {
        // Component registration logic
        add_action('wp_enqueue_scripts', function () use ($className) {
            $component = app($className);
            $component->register();
        });
    }
}
```

### Example 2: Plugin Service Discovery

```php
<?php

namespace MyPlugin\Discovery;

use MyPlugin\Contracts\PluginService;
use Pollora\Discovery\Domain\Contracts\DiscoveryInterface;
use Pollora\Discovery\Domain\Contracts\DiscoveryLocationInterface;
use Pollora\Discovery\Domain\Contracts\ReflectionCacheInterface;
use Pollora\Discovery\Domain\Services\IsDiscovery;
use Spatie\StructureDiscoverer\Data\DiscoveredStructure;

final class ServiceDiscovery implements DiscoveryInterface
{
    use IsDiscovery;

    public function discover(DiscoveryLocationInterface $location, DiscoveredStructure $structure, ?ReflectionCacheInterface $reflectionCache = null): void
    {
        if (!$structure instanceof \Spatie\StructureDiscoverer\Data\DiscoveredClass) {
            return;
        }

        // Check if class implements PluginService
        if (in_array(PluginService::class, $structure->implements)) {
            $this->getItems()->add($location, ['class' => $structure->getFcqn()]);
        }
    }

    public function apply(): void
    {
        foreach ($this->getItems() as $item) {
            $serviceClass = $item['class'];
            
            // Register as singleton in container
            app()->singleton($serviceClass);
            
            // Auto-bind to interface if it exists
            $interfaces = class_implements($serviceClass);
            foreach ($interfaces as $interface) {
                if ($interface !== PluginService::class) {
                    app()->bind($interface, $serviceClass);
                }
            }
        }
    }

    public function getIdentifier(): string
    {
        return 'plugin_services';
    }
}
```

## Migration from Old Discoverer

### Key Changes

1. **Namespace**: `Pollora\Discoverer` → `Pollora\Discovery`
2. **API**: `PolloraDiscover::scout()` → `DiscoveryManager::run()`
3. **Architecture**: Scout-based → Discovery-based
4. **Placement**: Central package → Module-specific discoveries

### Migration Steps

1. **Update Service Provider Registration**:
```php
// Old
$this->app->register(DiscovererServiceProvider::class);

// New
$this->app->register(DiscoveryServiceProvider::class);
```

2. **Convert Scout Classes to Discovery Classes**:
```php
use Pollora\Discovery\Domain\Contracts\DiscoveryInterface;
use Pollora\Discovery\Domain\Contracts\DiscoveryLocationInterface;
use Pollora\Discovery\Domain\Contracts\ReflectionCacheInterface;
use Pollora\Discovery\Domain\Services\IsDiscovery;
use Spatie\StructureDiscoverer\Data\DiscoveredClass;
use Spatie\StructureDiscoverer\Data\DiscoveredStructure;

// Old Scout
class MyScout extends AbstractPolloraScout
{
    protected function criteria(Discover $discover): Discover
    {
        return $discover->classes()->implementing(MyInterface::class);
    }
}

// New Discovery
class MyDiscovery implements DiscoveryInterface
{
    use IsDiscovery;

    public function discover(DiscoveryLocationInterface $location, DiscoveredStructure $structure, ?ReflectionCacheInterface $reflectionCache = null): void
    {
        if ($structure instanceof DiscoveredClass) {
            if (in_array(MyInterface::class, $structure->implements)) {
                $this->getItems()->add($location, ['class' => $structure->getFcqn()]);
            }
        }
    }

    public function apply(): void
    {
        foreach ($this->getItems() as $item) {
            // Register discovered class
        }
    }

    public function getIdentifier(): string
    {
        return 'my_discovery';
    }
}
```

3. **Update Usage**:
```php
// Old
PolloraDiscover::register('my_scout', MyScout::class);
$classes = PolloraDiscover::scout('my_scout');

// New — just register as singleton, auto-discovered
$this->app->singleton(MyDiscovery::class);
```

## Troubleshooting

### Common Issues

#### 1. Discovery Not Found

```
DiscoveryNotFoundException: Discovery not found with identifier: my_discovery
```

**Solution**: Ensure the discovery is registered before use:

```php
/** @var DiscoveryManager $manager */
$manager = app(DiscoveryManager::class);

if (!$manager->hasDiscovery('my_discovery')) {
    $manager->addDiscovery('my_discovery', MyDiscovery::class);
}
```

#### 2. Components Not Discovered

**Possible causes**:
- Discovery locations not configured
- Discovery class not properly implementing interface
- Attribute/interface not found

**Debug**:

```php
// Show the discovery counts and the statistics
php artisan discovery:run --stats

// Check discovery locations
$manager = app(DiscoveryManager::class);
$locations = $manager->getLocations();
dump($locations);

// Check discovered items
$items = $manager->getDiscoveredItems('my_discovery');
dump($items);
```

#### 3. Cache Issues

**Solution**: Clear discovery cache:

```bash
# Via console
php artisan discovery:clear

# Via code
app(DiscoveryManager::class)->clearCache();
```

#### 4. Performance Issues

**Solution**: Optimize discovery locations:

```php
// Be specific about discovery paths
$manager->addLocation('App\\Services\\', app_path('Services'));
$manager->addLocation('App\\Models\\', app_path('Models'));

// Instead of scanning entire app directory
// $manager->addLocation('App\\', app_path());
```

### Debug Mode

Enable debug logging during development:

```php
try {
    $manager = app(DiscoveryManager::class);
    $manager->run();
    
    $discoveries = $manager->getDiscoveries();
    foreach ($discoveries as $identifier => $discovery) {
        $count = count($manager->getDiscoveredItems($identifier));
        error_log("Discovery '{$identifier}' found {$count} items");
    }
} catch (\Throwable $e) {
    error_log('Discovery error: ' . $e->getMessage());
    error_log('Stack trace: ' . $e->getTraceAsString());
}
```

### Performance Monitoring

```php
$start = microtime(true);

$manager = app(DiscoveryManager::class);
$manager->run();

$duration = (microtime(true) - $start) * 1000;
error_log("Discovery completed in {$duration}ms");
```

## See also

- [WordPress hooks with PHP 8 attributes](https://pollora.dev/guides/wordpress-hooks-php-attributes/)
- [Custom post types and taxonomies with PHP attributes](https://pollora.dev/guides/custom-post-types-php-attributes/)
