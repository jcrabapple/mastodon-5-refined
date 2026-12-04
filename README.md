# Mastodon 5 Refined

A clean, drop-in CSS theme for **Mastodon 5.0+** that addresses common UI/UX complaints from the 5.0 web redesign while adding quality-of-life improvements. Supports Light, Dark, Auto, High Contrast, and Mastodon 5's color tokens.

## Screenshot

![Dark mode](screenshots/screenshot.png)

## Complaints Addressed

1. **Cramped 600px main column and wasted desktop whitespace**
   Widens `--main-column-max-width` to `760px` for a comfortable ~75-85 character reading measure on laptops and desktops while remaining responsive on mobile. Frames the single-column feed cleanly with `border-inline` so it doesn't float with clipped edges.

2. **Harsh dark mode / low-contrast light mode**
   Replaces Mastodon 5's near-black dark mode background with a warm, readable slate (`#13161d` desktop / `#1a1e28` main column) and sharpens secondary/tertiary text (`#b4bdd0` / `#8d97ad`). Tunes light mode (`#eef1f6` desktop / `#ffffff` cards) for crisp contrast, while preserving `[data-contrast="high"]` and `prefers-contrast: more`.

3. **Overly rounded corners everywhere**
   Scales `--radius-3` through `--radius-6`, media attachments, link cards, and quote posts down to `8px-14px`, removes the heavy pill radius on column headers, and cleans up the stray divider line under sticky column headers.

4. **Buried Notifications and Messages in the 5-icon strip**
   Pulls **Notifications** and **Messages** out of the compact top icon strip into full labelled sidebar rows, while framing **Home**, **Search**, and **Account** in an even, 3-column pill bar at the top of the navigation rail. Also adds breathing room to sidebar footer links.

5. **Floating composer separation and fixed-height textarea**
   Adds a crisp border, frosted backdrop, and drop shadow so the floating composer detaches clearly from the timeline behind it, and enables `resize: vertical` on the composer textarea with tabular numerals on the character counter.

6. **Squished columns in Advanced (Multi-Column) view**
   Tightens the multi-column navigation rail (`250px`) and gives columns a `380px` minimum / `440px` width so they scroll horizontally instead of squishing on zoom.

7. **Loud `ALT` / `GIFV` media overlays**
   Dims media overlay pills to `0.65` opacity at rest and reveals them at full opacity on hover or focus.

## Quality-of-Life Improvements

- **Distinct DM / Private Mention styling**: Soft brand-tinted background with a left accent bar so private mentions stand out immediately from public posts.
- **Custom emoji hover zoom**: Enlarges custom emojis (`1.65x`) on hover for readability (disabled when reduced motion is enabled).
- **Quote & link card hover polish**: Subtle brand-tinted border highlight on hover.
- **Reading rhythm & scrollbars**: Comfortable `1.5` line-height on post bodies and clean thin scrollbars.
- **Reduced motion support**: Respects both `prefers-reduced-motion: reduce` and Mastodon's `.reduce-motion` setting.

## Variants

- **`mastodon-5-refined.css`** (default): `760px` single-column feed with centered floating composer.
- **`mastodon-5-refined-wide.css`** (**Mastodon 5 Refined (Wide)**): Single-column-only wide variant that expands the main feed to `1120px` and docks the open composer to the top-right (`>= 1024px`) with a lighter backdrop so the feed stays readable behind it. Advanced (multi-column) layout is untouched. *(Pure CSS limit: Mastodon 5's React composer still applies `inert` and body scroll-lock while open until minimized or closed.)*

## Installation

### Option 1: Personal Browser Extension (Stylus / UserCSS)
1. Install [Stylus](https://add0n.com/stylus.html) in Firefox or Chromium.
2. Create a new style targeting your Mastodon instance domain.
3. Paste the contents of [`mastodon-5-refined.css`](mastodon-5-refined.css) and save.

### Option 2: Instance-Wide Custom CSS (Admins)
1. Go to **Administration -> Server Settings -> Appearance -> Custom CSS**.
2. Paste the contents of [`mastodon-5-refined.css`](mastodon-5-refined.css) and save.

*(Note: Using the Custom CSS field applies the styles on top of all themes on your instance.)*

### Option 3: Optional Selectable Theme (Source Builds / Admins)
If you are building Mastodon 5.0+ from source with `assets:precompile`:

1. Copy [`mastodon-5-refined.css`](mastodon-5-refined.css) to `app/javascript/styles/mastodon-5-refined.css`.
2. Create `app/javascript/styles/mastodon-refined.scss` so Sass layers the overrides onto Mastodon's default theme:

```scss
@use 'application';
@use 'mastodon-5-refined';
```

3. Register the theme in `config/themes.yml` (including `colors` preserves Mastodon 5's built-in accent picker):

```yaml
mastodon-refined:
  path: styles/mastodon-refined.scss
  colors:
    - indigo
    - lime
    - pink
    - orange
    - cyan
```

4. Add the display name to `config/locales/en.yml` (or a custom locale file):

```yaml
en:
  themes:
    mastodon-refined: Mastodon 5 Refined
```

5. Precompile assets (`RAILS_ENV=production bundle exec rails assets:precompile`) and restart Mastodon.

*(Note: Prebuilt Mastodon Docker images strip Node/Vite build dependencies, so `assets:precompile` is not available inside the runtime container. On Docker installs, use Option 2 or append `mastodon-5-refined.css` to the compiled default stylesheet and update `public/packs/.vite/manifest.json` SRI hashes.)*

## License

[MIT](LICENSE)
