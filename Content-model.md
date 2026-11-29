All the copy lives in [`src/content`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/tree/main/src/content)
as **typed objects**; components only render them. Changing the site's text never means touching a component.

| File | What it holds |
| --- | --- |
| `profile.ts` | name, headline, contact details, headline figures, navigation |
| `experience.ts` | the timeline (research, study, volunteering) and the publication |
| `education.ts` | degrees, scholarships and awards |
| `world.ts` | the countries of the globe and what I did in each |
| `references.ts` | academic and volunteering references |
| `projects/*.ts` | one file per project, plus `types.ts` and the lookups in `index.ts` |

## Inline markup

Text fields accept a tiny markup parsed by [`rich-text.ts`](https://github.com/Pablo-Caballero-Maria/pablo-portfolio/blob/main/src/lib/rich-text.ts):

| Markup | Renders as |
| --- | --- |
| `**bold**` | **bold** |
| `*emphasis*` | *emphasis* |
| `` `code` `` | `code` |
| `[label](https://example.com)` | a link (external ones open in a new tab) |

Markers don't nest, and anything that isn't a complete marker stays as text. Only `https:`, relative (`/…`) and
anchor (`#…`) links are allowed — a test enforces it.

## A project

```typescript
interface Project {
  slug: string;              // the page is /projects/<slug>
  name: string;
  kind: string;              // "Web app · personal project"
  year: string;
  tagline: string;           // one line under the name
  summary: string;           // two or three sentences: the card and the meta description
  hue: ProjectHue;           // its colour (see Theming)
  deployment: { kind: "live"; url: string } | { kind: "local"; note: string };
  repository: string;        // a public GitHub repository
  cover: ImageAsset;         // 1200×750 WebP
  highlights: Highlight[];   // exactly three figures
  stack: string[];
  sections: DocSection[];    // at least four, each with blocks
}
```

The documentation is a list of **sections** made of **blocks**:

| Block | Fields |
| --- | --- |
| `paragraph` | `text` |
| `list` · `steps` | `items` (bulleted or numbered) |
| `figure` | `figure`: `src`, `alt`, `width`, `height`, `caption` |
| `code` | `language`, `code`, optional `caption` |
| `table` | optional `caption`, `head`, `rows` (a cell per column) |
| `callout` | `title`, `text` |

## What the tests check

`tests/content` checks the data itself: every image exists with exactly the size it declares and has alt text, every
country is on the world map, tables have a cell per column, section anchors are unique, links are secure, projects
link to their public repository, only deployed projects link to a live site, and every project's hue is a colour of
both themes in `globals.css`.

> [!TIP]
> Project facts come from each project's README, report and results, and must stay in step with the repository: if a
> repository changes (test counts, results, features), update its page.
