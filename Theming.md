## Colour tokens

Colours are Tailwind CSS v4 theme variables in [`globals.css`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/src/app/globals.css)
(`bg-bg`, `text-ink`, `text-muted`, `border-line`…), which holds only Tailwind's configuration: every style is a
utility class. There are two sets: light, the default, in `@theme`, and dark, which replaces them under
`<html data-theme="dark">` (`@layer theme` with `@variant dark`). The system's
preference doesn't matter (since 2.4.0): every visit starts light until the visitor picks dark with the toggle.

```mermaid
flowchart LR
    S{"Stored choice?<br/>localStorage pcm-theme"} -- "dark" --> D["&lt;html data-theme=dark&gt;<br/>dark tokens"]
    S -- "light / none" --> L["light tokens"]
```

## No flash

An inline script in `<head>` ([`theme.ts`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/src/lib/theme.ts)) reads the stored choice and sets
`<html data-theme>` **before the first paint**. It's a plain `<script>`, not `next/script`, whose
`beforeInteractive` would queue inline code for Next's runtime. The sun and moon icons of the toggle swap with the `dark:` variant,
so the server-rendered HTML is right for both themes; the browser's theme colour (`<meta name="theme-color">`, the
address bar on phones) follows the choice. The storage key, `pcm-theme`, is the one the original static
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

Each is a `--color-hue-<name>` token of both themes (`@theme static`, so it is emitted although no class names it).
`projectHueStyle()` sets the hue as `--project` on a card or page, and the `text-project`, `bg-project` and
`border-project` utilities read it. A new hue should keep a contrast ratio of at least 4.5:1 against `bg`,
`surface` and `raised` in both themes (the current ones are between 4.6 and 10).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Pablo-Caballero-Maria/pablo-portfolio/main/docs/img/home-dark.webp">
  <img src="https://raw.githubusercontent.com/Pablo-Caballero-Maria/pablo-portfolio/main/docs/img/home-light.webp" alt="The home page in the theme that matches yours">
</picture>
