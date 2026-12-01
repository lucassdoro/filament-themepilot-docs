# ThemePilot

Ten customizable themes for Filament 4 and 5.

ThemePilot changes how a Filament panel looks without a custom Vite theme. Pick one of ten themes, adjust colors, surfaces, fonts, radius, density and layout, and save the result per panel or per tenant. You can also skip the database and fix one theme for the whole app in code.

**[Live preview](https://lucassdoro.github.io/filament-themepilot-docs/)** · **[Buy from €29](https://checkout.anystack.sh/themepilot)**

## Features

- Ten themes that look different from each other, each with light and dark styles.
- A settings page with live preview: colors, surfaces, fonts, radius, density, layout, color mode and custom CSS.
- Settings saved per panel or per tenant, or no database at all with one theme set in code.
- Four layouts: sidebar, floating sidebar, icon rail and top navigation.
- Your own themes, built from a PHP class and an optional stylesheet.
- Every label, navigation item and notification can be changed with methods or the translation files.
- Translations for English and Brazilian Portuguese.

## Themes

| Theme | Style | Font | Layout | Default mode |
|---|---|---|---|---|
| `midnight` | Dark, dense and calm, with an inset content panel | Inter | Sidebar | Dark |
| `ledger` | Finance dashboard with a colored sidebar and flat cards | DM Sans | Sidebar | Light |
| `mono` | Black and white, square corners, monospace labels | Geist | Top | Light |
| `canvas` | Document workspace with a cover band and quiet tables | Source Sans 3 | Sidebar | System |
| `glass` | Frosted panels on a soft gradient | Manrope | Floating | Light |
| `brutal` | Thick borders, hard shadows and bright colors | Space Grotesk | Sidebar | Light |
| `tonal` | Tonal surfaces, pill navigation and a filled first stat | Roboto | Sidebar | System |
| `terminal` | Amber on black, uppercase, bracketed badges | JetBrains Mono | Top | Dark |
| `gazette` | Newspaper rules, serif headings and paper tones | Libre Franklin and Fraunces | Top | Light |
| `aurora` | Icon rail, gradient highlights and rounded shapes | Sora | Rail | Dark |

The default theme is `ledger`.

Try every theme in light and dark mode on the [live preview](https://lucassdoro.github.io/filament-themepilot-docs/). Each screenshot below shows the light style on the left and the dark style on the right.

**Midnight**

![Midnight theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/midnight.jpg)

**Ledger**

![Ledger theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/ledger.jpg)

**Mono**

![Mono theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/mono.jpg)

**Canvas**

![Canvas theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/canvas.jpg)

**Glass**

![Glass theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/glass.jpg)

**Brutal**

![Brutal theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/brutal.jpg)

**Tonal**

![Tonal theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/tonal.jpg)

**Terminal**

![Terminal theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/terminal.jpg)

**Gazette**

![Gazette theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/gazette.jpg)

**Aurora**

![Aurora theme in light and dark mode](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/aurora.jpg)

## Requirements

- PHP 8.2 or higher (8.3 for Laravel 13)
- Laravel 11, 12 or 13
- Filament 4.13 or higher, or Filament 5

## Installation

ThemePilot is a paid plugin. After buying a license, add the private Composer repository:

```bash
composer config repositories.themepilot composer https://themepilot.composer.sh
```

Then require the package. Composer asks for credentials: use the email of your purchase as the username and your license key as the password. Single project licenses also need a fingerprint for the project, such as its domain, appended to the key: `your-license-key:example.com`.

```bash
composer require lucassdoro/filament-themepilot
```

Publish and run the migration, then publish the stylesheets:

```bash
php artisan vendor:publish --tag=themepilot-migrations
php artisan migrate
php artisan filament:assets
```

Run `php artisan filament:assets` again after every update. Most apps already do this through the `post-autoload-dump` script that Filament adds to `composer.json`.

The migration is not needed when you use ThemePilot [without a database](#without-a-database).

## Quick start

Register the plugin in your panel provider:

```php
use LucasDoro\ThemePilot\ThemePilotPlugin;

public function panel(Panel $panel): Panel
{
    return $panel
        // ...
        ->plugin(ThemePilotPlugin::make());
}
```

The panel now uses the `ledger` theme, and an **Appearance** page shows up in the navigation. Changes on that page are previewed before you save them for the panel.

ThemePilot sets the panel colors, fonts and dark mode on every request, so remove `->colors()`, `->font()` and `->darkMode()` from the panel provider to avoid confusion. Their values are replaced anyway.

## Usage

### Choosing a theme in code

Pass the theme name to `theme()`. It is the default until someone saves a different one on the settings page:

```php
ThemePilotPlugin::make()
    ->theme('gazette')
```

The second argument overrides any [token](#tokens) of that theme:

```php
ThemePilotPlugin::make()
    ->theme('midnight', [
        'primary' => '#e11d48',
        'radius' => 10,
        'mode' => 'dark-only',
    ])
```

Overrides become the new base: the settings page resets to them, and only changes on top of them are saved.

### Without a database

Use `withoutDatabase()` to fix the look of the panel in code. Nothing is read from or written to the database, and the settings page is not registered:

```php
ThemePilotPlugin::make()
    ->withoutDatabase()
    ->theme('canvas', ['primary' => '#0f766e'])
```

### Per tenant

On panels with [tenancy](https://filamentphp.com/docs/users/tenancy), call `scopedToTenant()`. Each tenant gets its own settings, and tenants without settings use the settings of the panel:

```php
ThemePilotPlugin::make()
    ->scopedToTenant()
```

Without `scopedToTenant()`, every tenant shares the settings of the panel. Settings are always stored per panel, so two panels can look different.

### Settings page

![Appearance settings page](https://raw.githubusercontent.com/lucassdoro/filament-themepilot-docs/main/art/appearance.jpg)

Use `authorize()` to choose who can open the page. The closure is resolved from the container:

```php
ThemePilotPlugin::make()
    ->authorize(fn () => auth()->user()->is_admin)
```

Change its place in the navigation:

```php
ThemePilotPlugin::make()
    ->navigationLabel('Branding')
    ->navigationGroup('Settings')
    ->navigationIcon('heroicon-o-paint-brush')
    ->navigationSort(10)
```

The label, group and icon also accept a closure. Call `settingsPage(false)` to keep the database settings but hide the page, for example when you save settings from your own screen with `ThemeSetting::store()`.

Fonts, layout and color mode apply after saving, because they need new files or a different page structure. Everything else is previewed live.

### Fonts

Fonts are loaded from [Bunny Fonts](https://fonts.bunny.net) by default, like in Filament. Pass any Filament font provider to change it:

```php
use Filament\FontProviders\GoogleFontProvider;

ThemePilotPlugin::make()
    ->fontProvider(GoogleFontProvider::class)
```

Use `LocalFontProvider::class` when you serve the fonts yourself.

### Choosing which themes are offered

Limit the themes listed on the settings page with `themes()`:

```php
use LucasDoro\ThemePilot\Themes;

ThemePilotPlugin::make()
    ->themes([Themes\Midnight::class, Themes\Ledger::class, Themes\Canvas::class])
    ->theme('canvas')
```

## Tokens

Every theme is a set of tokens. A theme defines some of them, overrides and saved settings change them, and the rest use these defaults:

| Token | Default | Description |
|---|---|---|
| `primary` | `#4f46e5` | Primary color, as a hex value or a Tailwind color name such as `rose` |
| `primary_dark` | `null` | Primary color in dark mode, when it should differ |
| `gray` | `zinc` | Gray palette: `slate`, `gray`, `zinc`, `neutral` or `stone` |
| `success`, `warning`, `danger`, `info` | `null` | Status colors. `null` keeps Filament's colors |
| `font` | `Inter` | Body font |
| `heading_font` | `null` | Font for page, section and modal headings. `null` uses the body font |
| `mono_font` | `JetBrains Mono` | Monospace font |
| `radius` | `8` | Base corner radius in pixels, from 0 to 32 |
| `density` | `default` | Spacing: `compact`, `default` or `comfortable` |
| `layout` | `sidebar` | `sidebar`, `floating`, `rail` or `top` |
| `mode` | `system` | `system`, `light`, `dark`, `light-only` or `dark-only` |
| `background`, `surface`, `sidebar`, `border` | `null` | Page background, cards and modals, sidebar and top bar, and borders in light mode |
| `background_dark`, `surface_dark`, `sidebar_dark`, `border_dark` | `null` | The same surfaces in dark mode |
| `css` | `null` | Extra CSS added after the theme |

`light` and `dark` set the starting mode and keep Filament's switcher. `light-only` and `dark-only` remove it.

## Customizing

### CSS variables

Each token is available as a CSS variable, so custom CSS can follow the current theme:

```css
.my-widget {
    background: var(--tp-surface);
    border: 1px solid var(--tp-border);
    border-radius: var(--tp-radius);
    color: var(--tp-primary);
}
```

The variables are `--tp-primary`, `--tp-on-primary` (black or white, whichever reads better on the primary color), `--tp-background`, `--tp-surface`, `--tp-sidebar`, `--tp-border`, `--tp-radius` and `--tp-heading-font`. Filament's own `--primary-50` to `--primary-950`, `--radius-*` and `--spacing` are set too.

Some themes have extra variables:

```css
:root {
    --brutal-highlight: #a3e635;
    --canvas-cover: linear-gradient(90deg, #fde68a, #fca5a5);
}
```

Put CSS like this in the `css` token, on the settings page or in code.

### Your own theme

Create a class that extends `Theme` and return the tokens it changes:

```php
namespace App\Themes;

use LucasDoro\ThemePilot\Theme;

class Harbor extends Theme
{
    public function defaults(): array
    {
        return [
            'primary' => '#0e7490',
            'gray' => 'slate',
            'font' => 'Figtree',
            'radius' => 12,
            'background' => '#f1f5f9',
            'background_dark' => '#0b1220',
        ];
    }

    public function stylesheet(): ?string
    {
        return asset('css/harbor.css');
    }
}
```

Register it next to the bundled themes:

```php
ThemePilotPlugin::make()
    ->registerTheme(Harbor::class)
    ->theme('harbor')
```

The name is the class name in kebab case and the label is the class name as a headline. Override `name()` and `label()` to change them. Return `null` from `stylesheet()` for a theme made only of tokens.

To change a bundled theme, extend it and register your class in its place with `themes()`.

### Texts

Publish the translations to change any text:

```bash
php artisan vendor:publish --tag=themepilot-translations
```

### Views

ThemePilot outputs its styles through one view. Publish it if you need to change how the stylesheets are loaded:

```bash
php artisan vendor:publish --tag=themepilot-views
```

### Reading settings in your code

```php
use LucasDoro\ThemePilot\ThemePilotPlugin;

$appearance = ThemePilotPlugin::get()->getAppearance();

$appearance->theme->name(); // "ledger"
$appearance->tokens['primary']; // "#4338ca"
```

Settings are stored in the `themepilot_settings` table, one row per panel and tenant, with only the tokens that differ from the theme.

## API reference

| Method | Description |
|---|---|
| `theme(string $name, array $overrides = [])` | Default theme and token overrides |
| `themes(array $themes)` | Replace the list of themes |
| `registerTheme(string ...$themes)` | Add themes to the list |
| `withoutDatabase()` | Use only the theme set in code |
| `scopedToTenant(bool $condition = true)` | Save settings per tenant |
| `settingsPage(bool $condition = true)` | Register the settings page |
| `authorize(?Closure $callback)` | Who can open the settings page |
| `fontProvider(?string $provider)` | Filament font provider class |
| `navigationLabel()`, `navigationGroup()`, `navigationIcon()`, `navigationSort()` | Navigation of the settings page |

## Testing

```bash
composer test
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Support

Open an issue on the repository you got access to with your license, or reply to your purchase email.

## License

ThemePilot is commercial software. See [LICENSE.md](LICENSE.md).
