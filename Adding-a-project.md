A new project takes one content file, its images and a few lines elsewhere. The tests catch most mistakes.

## Steps

```mermaid
flowchart LR
    A["1 · Images<br/>public/img/projects/"] --> B["2 · Content<br/>src/content/projects/&lt;name&gt;.ts"]
    B --> C["3 · Register it<br/>index.ts · ProjectHue · globals.css"]
    C --> D["4 · Tests and copy<br/>that name the projects"]
    D --> E["npm run check<br/>build · test:e2e"]
```

1. **Images** in `public/img/projects/`: a **1200×750 WebP cover** and any figures (WebP, any size; the content
   declares their real width and height).
2. **Content**: `src/content/projects/<name>.ts` exporting a `Project` ([Content model](Content-model)). Set
   `deployment` to `{ kind: "live", url }` or `{ kind: "local", note }`, write three `highlights`, the `stack` and at
   least four `sections` of blocks. Base every fact on the project's README, report or results.
3. **Register it**: add it to `projects` in `src/content/projects/index.ts` (deployed projects first), its hue to
   `ProjectHue` in `types.ts` and `--color-hue-<name>` to `src/app/globals.css` twice, light (`@theme static`) and
   dark (`@layer theme`); `tests/content/project-hues.test.ts` checks both. See [Theming](Theming) for the contrast
   check.
4. **Tests and copy that name the projects**:
   - `tests/content/projects.test.ts` (the list and the live links),
   - `tests/components/ProjectCard.test.tsx` (the "N live" count),
   - `e2e/home.spec.ts` and `e2e/projects.spec.ts`,
   - the introduction in `src/components/home/Projects.tsx` and the README.

## Checklist

- [ ] The cover is 1200×750 and every image declares its real size and has alt text
- [ ] Three highlights, a stack and at least four sections
- [ ] Links are `https:`, relative or anchors
- [ ] The repository link is the project's public GitHub repository
- [ ] The facts match the repository (README, report, results)
- [ ] `npm run check`, `npm run build` and `npm run test:e2e` pass
- [ ] [CHANGELOG.md](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/CHANGELOG.md) has the new project under *Unreleased*

> [!TIP]
> Take screenshots of a deployed project with Playwright at 1440×900 and a device scale of 2, then resize to 1200×750
> and convert to WebP; that's how the current covers were made.
