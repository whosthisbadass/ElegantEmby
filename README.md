# ElegantEmby 0.1.0 (experimental)

Original, modular CSS implementation inspired by ElegantFin's visual language; Emby selectors informed by Embymalism 4.10.3.0. No runtime import of either project. No JavaScript. Targets self-hosted Emby Web 4.10.x, not native clients. Dark mode only; TV layout excluded where the root class is present.

## Install
Host this entire directory on a static HTTPS server accessible to your browser (or push it to your own public GitHub repository and use jsDelivr). Preserve paths. In Emby Dashboard > General > Custom CSS, back up existing CSS and temporarily remove other themes. Paste `@import url("https://YOUR-HOST/ElegantEmby/theme.css");` as the first line, save and hard refresh. Replace the example hostname with your own. For GitHub, use `https://cdn.jsdelivr.net/gh/OWNER/REPO@TAG/theme.css`. No build step. Inter is loaded from Google Fonts; system font fallback is provided. For offline use remove the font import or host Inter yourself.

## Customize
Add CSS after all imports, e.g. `:root { --ee-card-scale: 1; --ee-accent: #52b54b; }`. Palette files should only define semantic colors. Future variants can be imported after theme.css. Keep native control geometry unless verified against the actual DOM.

## Validation status
CSS syntax and relative import checks only; no live Emby instance was available. Header, card hover placement, portrait crop and detail backdrop are provisional. Test desktop and mobile, keyboard navigation, virtualized scrolling, dialogs, login, movie/series/episode details and player. In particular, check that moving the card play control does not overlap menus and that artwork masks do not affect unrelated pages. Native navigation hierarchy is preserved. No plugin-specific changes in this version. Rollback: restore your previous Custom CSS.

## References
- https://github.com/v1rusnl/Embymalism/blob/main/Embymalism.css
- https://github.com/lscambo13/ElegantFin/blob/main/Theme/ElegantFin-theme-v26.09.05.css
- https://github.com/mihaif7/elegantfin-jf12/blob/main/Theme/ElegantFin-jf12-modern-latest.css

No upstream stylesheet was copied wholesale. Review upstream licensing and attribution before public distribution; no license selection has been made for this prototype.
