## Rendering

Everything is prerendered at build time with the **App Router**: the home page, one page per project
(`generateStaticParams`), the 404, `sitemap.xml` and `robots.txt`. No server code runs per request.

```mermaid
flowchart TB
    subgraph Server["Server components (build time)"]
        L["layout.tsx<br/>fonts · metadata · theme script<br/>header · footer · telemetry"]
        H["page.tsx<br/>home sections in order"]
        PP["projects/[slug]/page.tsx<br/>documentation blocks · table of contents · pager"]
    end
    subgraph Client["Client components (in the browser)"]
        T["theme toggle"]
        M["menus · scroll-spy nav"]
        F["experience filter · tabs"]
        G["globe (d3-geo, lazy)"]
        R["photo viewer · copy button"]
    end
    L --> H
    L --> PP
    H -. "only what reacts to the visitor" .-> Client
```

| Decision | Why |
| --- | --- |
| **Server components by default** | the HTML arrives complete; only the parts that react to the visitor ship JavaScript |
| Filters set a `data-*` attribute | the experience filter only sets `data-filter` on a server-rendered list, and CSS dims the rest |
| **Content is data** | no copy lives in components: see [Content model](Content-model) |
| `next/image` with explicit sizes | AVIF/WebP at the right width, no layout shift |
| `next/font` | fonts self-hosted at build time: the visitor's browser never calls Google |

## The globe

The globe in the *World* section uses **d3-geo** (orthographic projection) and **topojson** with the world-atlas
`countries-110m.json`, loaded only when the section mounts.

- It draws outside React ([`globe-renderer.ts`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/src/lib/globe/globe-renderer.ts)) because it repaints about
  180 country paths every frame.
- Its rotation maths is pure and unit-tested ([`math.ts`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/src/lib/globe/math.ts)): dragging, the tilt limit
  (±70°) and the turn that brings a chosen country to the front.
- It pauses when off-screen and respects `prefers-reduced-motion`.

![The globe](https://raw.githubusercontent.com/Pablo-Caballero-Maria/pablo-portfolio/main/docs/img/world.webp)

## Folders

| Folder | Contents |
| --- | --- |
| `src/app` | routes, the root layout, `globals.css`, sitemap, robots, 404 and icon |
| `src/content` | all the copy, as typed data |
| `src/components/layout` | header (scroll-spy nav, mobile menu, theme toggle), footer, Vercel telemetry |
| `src/components/home` | one component per home section, plus its interactive parts |
| `src/components/projects` | project card, cover visual, documentation blocks, table of contents, pager |
| `src/components/ui` | rich text, headings, tags, accessible tabs, the GitHub mark (the other icons are lucide-react) |
| `src/lib` | pure logic: rich-text parser, theme, globe maths and renderer, helpers |

## Offline and loading

A service worker built with [Serwist](https://serwist.pages.dev) (`src/sw/worker.ts`, bundled at build time by the
route `src/app/serwist/[path]/route.ts` into `/serwist/sw.js`) precaches the build's scripts, styles and fonts, the
world map and the icons, and downloads the home page and every project page when it installs, so the whole site opens
without a connection after the first visit. Pages are network first (a deploy shows up at once); the photos and
screenshots reach pages resized by `next/image` and are kept as they are seen (precaching the originals in `public/`
would only cost bandwidth). A page that isn't saved shows `/~offline`.

While a navigation loads a project page its skeleton shows at once (`src/app/projects/[slug]/loading.tsx`), and the
globe shows a pulsing disc while d3 and the world map download.
