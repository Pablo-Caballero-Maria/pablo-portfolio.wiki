## Vercel

| Branch | Result |
| --- | --- |
| `main` | production at [pablo-portfolio-woad.vercel.app](https://pablo-portfolio-woad.vercel.app) |
| any other branch | a preview deployment |
| `badges` | not deployed (it only holds the coverage badge) |

`vercel.json` pins the Next.js framework. Absolute URLs in the metadata and the sitemap use `SITE_URL` when it's
set (a custom domain, for example) and otherwise the production domain Vercel gives every build
(`VERCEL_PROJECT_PRODUCTION_URL`); locally, `http://localhost:3000`.

## Telemetry

The production build includes two Vercel products, both **without cookies**:

| Product | What it measures | Dashboard |
| --- | --- | --- |
| **Web Analytics** | page views, referrers, countries and devices | the project's *Analytics* tab |
| **Speed Insights** | Core Web Vitals (LCP, INP, CLS, FCP, TTFB) of real visits, per route | the project's *Speed Insights* tab |

[`vercel-telemetry.tsx`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/src/components/layout/vercel-telemetry.tsx) renders `<Analytics />` and
`<SpeedInsights />` only when Vercel makes the build (`VERCEL=1`). Vercel serves their scripts itself, under `/_vercel/…`
or under a first-party path of the project (`NEXT_PUBLIC_VERCEL_OBSERVABILITY_BASEPATH`, which keeps ad blockers from
breaking them). Outside Vercel those scripts don't exist, so local runs and CI, which build without `VERCEL`, render
neither component — and the end-to-end tests, which fail on any console error, stay clean.

In production you can check them in the browser console: `window.va` (Web Analytics) and `window.si` (Speed
Insights) are functions.

> [!NOTE]
> The same pattern is used in the deployed projects (sinophile, ESP32 Piano and the heart-failure simulator). In ESP32
> Piano it matters more: the teacher's PC builds the classroom's copy of the site without telemetry, so a lesson in the
> classroom sends nothing anywhere.
