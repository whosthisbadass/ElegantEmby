# ElegantEmby

A modular CSS theme for Emby Web, inspired by the visual language of [ElegantFin](https://github.com/lscambo13/ElegantFin) and informed by the Emby-specific styling of [Embymalism](https://github.com/v1rusnl/Embymalism).

ElegantEmby brings an OLED grayscale palette with green accents, rounded components, cinematic media pages and consistent typography to Emby without replacing its native interface.

> [!NOTE]
> **v0.1.15 — Experimental.** Designed for self-hosted Emby Web 4.10.x. Live browser compatibility and visual parity are still being validated.

## Features

- True black backgrounds, grayscale surfaces, green accents and four-corner grayscale homepage gradients.
- Inter typography, rounded navigation and translucent surfaces.
- Corner-attached card indicators, subtle accent hover glow, floating progress bars, centered playback controls, artwork-first movie and series detail pages, and optional cast portraits.
- Consistent styling for libraries, search, dialogs, forms, playback and administration.
- Centralized CSS variables and independent component stylesheets.
- No JavaScript, server plugin, build step or runtime dependency on another theme.

## Installation

1. Open your self-hosted Emby Web client as an administrator.
2. Navigate to **Dashboard → General → Custom CSS**.
3. Back up your existing custom CSS and remove conflicting theme imports.
4. Paste the following CSS, save, and refresh the client.

```css
@import url("https://cdn.jsdelivr.net/gh/whosthisbadass/ElegantEmby@main/theme.css");
```

The entry point automatically imports the default palette and all component stylesheets. No additional installation is required.

The `main` branch tracks development and may change. For reproducible installations, replace `main` with a specific commit SHA or published release tag when available.

### Self-hosting

Host the repository on a static HTTPS server, preserving its directory structure, and import its `theme.css` using your own URL. Inter is loaded from Google Fonts by default; you can remove the font import or host the font locally for offline use.

## Customization

ElegantEmby is designed to be customized through CSS variables. Add overrides **after all imports** in Emby's Custom CSS field.

```css
@import url("https://cdn.jsdelivr.net/gh/whosthisbadass/ElegantEmby@main/theme.css");

:root {
    --ee-accent: #52b54b;
    --ee-card-scale: 1.02;
    --ee-card-radius: 0.75em;
    --ee-card-favorite-display: block;
    --ee-card-watched-display: block;
}
```

### Design tokens

| Variable | Default | Purpose |
| --- | --- | --- |
| `--ee-bg` | `#000000` | Base background |
| `--ee-bg-raised` | `#151515` | Raised background |
| `--ee-surface` | `#292929` | Component surface |
| `--ee-accent` | `#52b54b` | Primary accent |
| `--ee-text` | `#dedede` | Primary text |
| `--ee-font` | Inter | Font family |
| `--ee-card-radius` | `0.5em` | Card corner radius |
| `--ee-card-scale` | `1.02` | Card hover scale |
| `--ee-card-hover-outline` | `var(--ee-accent)` | Card hover outline |
| `--ee-card-glow-strength` | `35%` | Hover glow intensity |
| `--ee-card-glow-radius` | `12px` | Hover glow radius |
| `--ee-card-play-size` | `4rem` | Centered playback control size |
| `--ee-card-play-icon-size` | `1.8rem` | Playback icon size |
| `--ee-card-secondary-icon-size` | `1.4rem` | Secondary overlay icon size |
| `--ee-card-secondary-size` | `2rem` | Secondary overlay control size |
| `--ee-card-select-bg` | `rgba(0,0,0,.55)` | Unchecked card selection background |
| `--ee-card-select-border` | `rgba(255,255,255,.85)` | Unchecked card selection border |
| `--ee-card-count-padding` | `.35em` | Episode count horizontal padding |
| `--ee-card-progress-height` | `5px` | Artwork progress height |
| `--ee-detail-gap` | `1.5rem` | Detail section spacing |
| `--ee-person-radius` | `50%` | Cast portrait radius |
| `--ee-progress-height` | `0.35em` | Progress indicator height |

Cast & Crew and standalone director metadata are hidden by default on media details. Restore the director field with `--ee-detail-director-display: block;`. Hide the tagline with `--ee-detail-tagline-display: none;`. Restore it with `--ee-detail-cast-display: block;` in your overrides. To restore portrait artwork, set `--ee-detail-poster-display: flex;`.

Episode pages experimentally promote landscape detail artwork into a cinematic hero. Square-artwork pages retain left-aligned controls. Inline detail editing shortcuts can be restored with `--ee-detail-inline-edit-display: inline-flex;` (native More-menu availability varies).

Video details now use full-height cinematic artwork and a simplified primary layout. Restore pre-playback track selectors with `--ee-detail-track-display: flex;`, chapters with `--ee-detail-chapters-display: block;`, and technical information with `--ee-detail-technical-display: block;`. About sections containing links remain visible to preserve navigation. Metadata selectors and episode artwork fallback are experimental.

Episode artwork scrolls with the page; native series art is disabled on landscape detail pages, with black as the missing-image fallback. Movie and series artwork uses CSS scroll-driven animation where supported, and solid secondary sections otherwise. The non-detail shell uses an Embymalism-inspired four-corner grayscale root gradient, a separate translucent black overlay and masked top-right native artwork. The zoom animation respects reduced-motion settings; artwork retains a configurable blur (`--ee-home-art-blur`, default 8px) even with reduced motion. Adjust `--ee-home-shade-top` and `--ee-home-shade-bottom` (defaults .45 and .50), `--ee-home-art-width` (50%), `--ee-home-art-height` (68%), and `--ee-home-art-duration` (8s).

To use the optional legacy bottom-edge progress style instead of the default floating style, import `variants/cards/progress-bottom.css` after `theme.css` (use the same commit or tag for both imports).

See [core/tokens.css](core/tokens.css) and [palettes/oled.css](palettes/oled.css) for the complete definitions.

## Project structure

```text
ElegantEmby/
├── theme.css
├── core/
│   ├── tokens.css
│   ├── base.css
│   ├── typography.css
│   └── icons.css
├── palettes/
│   ├── elegant.css
│   └── oled.css             # Default
└── components/
    ├── header.css
    ├── navigation.css
    ├── sidebar.css
    ├── homepage.css
    ├── library.css
    ├── cards.css
    ├── cards/                # Card modules
    ├── details.css
    ├── details/              # Detail-page modules
    ├── episodes.css
    ├── people.css
    ├── dialogs.css
    ├── forms.css
    ├── search.css
    ├── player.css
    ├── music.css
    ├── dashboard.css
    ├── login.css
    └── responsive.css
```

The entry point is an import manifest, not a compiled bundle. Each component owns its styling and consumes shared design tokens. Future palettes and component variants will be distributed as optional imports loaded after the default theme, allowing users to mix and match without maintaining separate full themes.

## Compatibility

| Client | Status |
| --- | --- |
| Self-hosted Emby Web 4.10.x | Target platform; experimental |
| Mobile browser / PWA | Responsive styling included; testing pending |
| Native mobile and desktop apps | Not supported or verified |
| Native TV clients | Not supported |
| Light mode | Not supported in this version |

The theme preserves Emby's native navigation and avoids replacing virtual scrolling or application logic. CSS syntax and relative imports were checked during initial development; live rendering, keyboard and touch interaction, card controls, and media detail layouts still require testing.

If you encounter a problem, remove the theme import and restore your previous Custom CSS. When [reporting an issue](https://github.com/whosthisbadass/ElegantEmby/issues), include your Emby version, browser, viewport size, affected page and a screenshot if possible.

## Roadmap

- [ ] Validate and refine the default theme on desktop and mobile.
- [ ] Improve visual parity with ElegantFin.
- [ ] Add alternative color palettes.
- [ ] Add optional card, detail-page and navigation variants.
- [ ] Add independent styling for compatible Emby plugins.
- [ ] Explore a static CSS configuration generator.

## Credits

- [ElegantFin](https://github.com/lscambo13/ElegantFin) — visual design reference.
- [ElegantFin JF12](https://github.com/mihaif7/elegantfin-jf12) — Modern layout and component design reference.
- [Ultrachromic](https://github.com/CTalvio/Ultrachromic) — corner indicators and card styling inspiration (MIT; [notice](licenses/Ultrachromic.txt)).
- [Embymalism](https://github.com/v1rusnl/Embymalism) — Emby selector and compatibility reference.

ElegantEmby is an independent theme and is not affiliated with Emby or Jellyfin. No reference theme is imported at runtime.

## License

A distribution license has not yet been selected. Review upstream licensing and attribution requirements before redistributing derivative work.
