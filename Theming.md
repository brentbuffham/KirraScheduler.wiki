# Theming

Kirra Scheduler supports three visual modes, all toggled from the header and persisted in `localStorage`.

## Dark Mode (Default)

Dark backgrounds with light text. Designed for extended use in mine site offices and control rooms where reduced screen glare is preferred.

- Background: dark greys (`#1a1a2e`, `#16213e`)
- Text: light grey/white
- Accent colours: teal (prep), blue (drill), amber (load), red (blast)

## Light Mode

Toggled via the sun/moon icon in the header. Uses softened whites (10% darker than pure white) to reduce glare.

- Background: soft greys (`#c4c4c4`, `#cccccc`, `#e8e8e8`)
- Text: dark grey/black
- Same accent colour palette

The preference is stored in `localStorage` under `kirra-scheduler-theme`.

## Colorblind Mode

Toggled via the **CB** button (eye icon) in the header. Applies a deuteranopia-safe palette that replaces red/green distinctions:

| Normal | Colorblind | Usage |
|---|---|---|
| Red (`#ef4444`) | Magenta/pink (`#cc3377`) | Blast accent, breach warnings |
| Green (`#10b981`) | Blue (`#2196f3`) | OK status, connectors |

The colorblind palette is applied via the `data-cb="true"` attribute on `<html>` and uses CSS custom property overrides. The preference is stored in `localStorage` under `kirra-scheduler-cb`.

## Implementation

All theming is driven by CSS custom properties defined in `src/styles/main.css`:

```css
:root {
  --bg-primary: #1a1a2e;
  --accent-brand: #e53935;
  --accent-prep: #14b8a6;
  --accent-drill: #3b82f6;
  --accent-load: #f59e0b;
  --accent-blast: #ef4444;
  --accent-green: #10b981;
  /* ... */
}

:root[data-theme="light"] {
  --bg-primary: #c4c4c4;
  /* ... */
}

:root[data-cb="true"] {
  --accent-blast: #cc3377;
  --accent-green: #2196f3;
}
```

Dependency connectors read their colours dynamically from `getComputedStyle()` so they automatically adapt to theme and colorblind changes.

## Brand Colours

The application title gradient and active tab highlight use `--accent-brand` (`#e53935`), derived from the Kirra application's red wolf icon. The global border radius is set to `4px` for a clean, professional appearance.
