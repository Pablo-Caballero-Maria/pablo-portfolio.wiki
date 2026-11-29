## The suites

| Suite | Tests | Where | What it covers |
| --- | ---: | --- | --- |
| Vitest · lib | 70 | `tests/lib` | the rich-text parser, the theme (light by default), the globe's rotation maths, world map (zod), projection, Web Worker (through Comlink over a `MessageChannel`) and renderer, the contact form's rules, the security headers, small helpers |
| Vitest · stores | 3 | `tests/stores` | the theme's zustand store |
| Vitest · content | 72 | `tests/content` | data integrity (see [Content model](Content-model#what-the-tests-check)), and every project's hue in both themes of `globals.css` |
| Vitest · components | 34 | `tests/components` | pages (the offline page and a project page's skeleton too), project cards, the contact form and interactive parts, with Testing Library in jsdom |
| Vitest · sw | 4 | `tests/sw` | the service worker: the pages it downloads, what it treats as a page, the offline page's revision, worker scripts served with their URL |
| Playwright | 25 | `e2e/` | the home page, the theme, the globe, the contact form, every project page, opening an unvisited page offline (and the globe, its worker from the cache) and the security headers (and that the CSP blocks a foreign script), against the production build |

The end-to-end tests use a `page` fixture that **fails the test on any console error, uncaught exception or Content
Security Policy violation**, so a
broken script or a hydration mismatch can't slip through.

```bash
npm run check          # types, lint, formatting and Vitest
npm run test:coverage  # Vitest with v8 coverage (coverage/)
npm run build
npm run test:e2e       # Playwright's Chromium, or PW_CHANNEL=chrome / PW_EXECUTABLE_PATH=…
```

## Continuous integration

```mermaid
flowchart LR
    P(["push / PR"]) --> Q["Types, lint, formatting"]
    P --> T["Vitest + coverage<br/>summary · artifact"]
    P --> E["Build + Playwright<br/>traces on failure"]
    P --> C["CodeQL"]
    Q & T & E --> B["Coverage badge<br/>badges branch"]
```

- [`ci.yml`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/.github/workflows/ci.yml) runs on every push (except to `badges`) and pull request. On `main` it
  publishes the README's coverage badge to the `badges` branch, which carries its own `vercel.json` so that Vercel
  doesn't deploy it.
- [`codeql.yml`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/.github/workflows/codeql.yml) analyses the TypeScript and the workflows every push, pull
  request and Monday.
- [Dependabot](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/.github/dependabot.yml) proposes npm and Actions updates every Monday; secret scanning blocks a
  push with a known token.

## Releases

[Semantic Versioning](https://semver.org/) and a [changelog](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/CHANGELOG.md): a new project or section is a minor
version, a fix a patch.

1. Move *Unreleased* into a new version section with its date and update the links at the bottom.
2. Bump the version in `package.json` (and `package-lock.json`) and `CITATION.cff`.
3. `git tag -a vX.Y.Z -m "X.Y.Z" && git push --tags`, then publish the GitHub release with the changelog notes.
