<p align="center">
  <a href="https://pablo-caballero.vercel.app"><img src="https://img.shields.io/badge/visit-the_site-0e7490?logo=vercel" alt="Visit the site"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/pablo-portfolio/actions/workflows/ci.yml"><img src="https://github.com/Pablo-Caballero-Maria/pablo-portfolio/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/pablo-portfolio/releases"><img src="https://img.shields.io/github/v/release/Pablo-Caballero-Maria/pablo-portfolio" alt="Release"></a>
</p>

Welcome to the wiki of my **portfolio**: a statically generated Next.js site on Vercel with my experience, five
documented projects, an interactive globe, references and my CV. The
[README](https://github.com/Pablo-Caballero-Maria/pablo-portfolio#readme) covers running it; these pages explain how
it's built and how to keep it up to date.

![The home page](https://raw.githubusercontent.com/Pablo-Caballero-Maria/pablo-portfolio/main/docs/img/home-light.webp)

## Pages

| | Page | What's there |
| :---: | --- | --- |
| 🏗️ | [Architecture](Architecture) | rendering, client components, the globe, images and fonts |
| 🗂️ | [Content model](Content-model) | the typed content, the rich-text markup and the project blocks |
| ➕ | [Adding a project](Adding-a-project) | step by step, with the checklist |
| 🎨 | [Theming](Theming) | colour tokens, project hues, light and dark without a flash |
| 🧪 | [Testing and CI](Testing-and-CI) | the suites, coverage, CI and releases |
| 🚀 | [Deployment and telemetry](Deployment-and-telemetry) | Vercel, previews, Web Analytics and Speed Insights |

## At a glance

| | |
| --- | --- |
| Pages | the home page, five project pages, a 404, the sitemap and robots.txt, all prerendered |
| Projects | 3 live web apps, 2 data studies |
| Tests | **166** Vitest (lib, stores, content, components, service worker) and **25** Playwright end-to-end |
| Theme | light and dark, following the system or the visitor's choice |
| Telemetry | Vercel Web Analytics and Speed Insights, cookieless, only in production |

```mermaid
pie showData
    title Vitest tests by folder
    "content (data integrity)" : 66
    "lib (pure logic)" : 60
    "components" : 34
    "stores and service worker" : 6
```
