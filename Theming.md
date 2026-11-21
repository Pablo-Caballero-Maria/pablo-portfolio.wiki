## Colour tokens

Colours are CSS variables defined in [`globals.css`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/src/app/globals.css) and exposed to Tailwind CSS v4
(`bg-bg`, `text-ink`, `text-muted`, `border-line`…). There are two sets: light, and dark.

```mermaid
flowchart LR
    S{"Stored choice?<br/>localStorage pcm-theme"} -- "light / dark" --> A["&lt;html data-theme&gt;"]
    S -- "none" --> P{"prefers-color-scheme"}
    P -- light --> L["light tokens"]
    P -- dark --> D["dark tokens"]
    A --> L
    A --> D
```

## No flash

An inline script in `<head>` ([`theme.ts`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/src/lib/theme.ts)) reads the stored choice and sets
`<html data-theme>` **before the first paint**. It's a plain `<script>`, not `next/script`, whose
`beforeInteractive` would queue inline code for Next's runtime. The sun and moon icons of the toggle swap with CSS,
so the server-rendered HTML is right for both themes. The storage key, `pcm-theme`, is the one the original static
site used, so a choice made there is kept.

## Project hues

Each project has its own hue, text-safe on the page background and on cards in both themes:

| Project | `ProjectHue` | Light | Dark |
| --- | --- | --- | --- |
| sinophile | `sinophile` | `#c32f37` | `#ff7f84` |
| ESP32 Piano | `piano` | `#17784e` | `#52d39c` |
| Edge AI for heart failure | `heart` | `#0e7490` | `#4cc9df` |
| Molecular activity prediction | `molecula` | `#5646d1` | `#a99eff` |
| Milan CDR analytics | `milan` | `#2160c4` | `#74abff` |

`projectHueStyle()` sets the hue as `--project` on a card or page, and the `text-project`, `bg-project` and
`border-project` utilities read it. A new hue should keep a contrast ratio of at least 4.5:1 against `--bg`,
`--surface` and `--raised` in both themes (the current ones are between 4.6 and 10).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Pablo-Caballero-Maria/pablo-portfolio/main/docs/img/home-dark.webp">
  <img src="https://raw.githubusercontent.com/Pablo-Caballero-Maria/pablo-portfolio/main/docs/img/home-light.webp" alt="The home page in the theme that matches yours">
</picture>
