# Mermaid in a page you write

Read this when you call `mermaid.initialize()` yourself: an HTML report or an Artifact page.

## Defaults in v12

This page describes v12. v13 (2026-12-16) uses the `default` theme for every type and calls v12's `default` and `dark` `classic` and `classic-dark`, so pin a 12.x version.

In v12 the theme, the look and the layout have per-type defaults (`theming.md`, "Per-diagram defaults", and `layouts.md`, both under `https://raw.githubusercontent.com/mermaid-js/mermaid/mermaid@12.3.0/packages/mermaid/src/docs/config/`):

- `flowchart`, `sequenceDiagram`, `classDiagram`, `stateDiagram`, `erDiagram`, `requirementDiagram`, `usecase-beta`, `venn-beta`, `swimlane-beta` and `agentflow-beta` default to the `redux-color` theme and the `neo` look. Every other type keeps `default` and `classic`.
- The `layout` option applies only to flowchart, state, class, ER, requirement, use case and agentflow diagrams, and those are laid out with ELK by default. `look` changes those and `sequenceDiagram`; it did not change `venn-beta` or `pie`, so do not count on it for other types (checked by rendering on 12.2.0). The ELK default was checked (rendered on 12.2.0 with and without `layout: elk`: identical output; `theming.md` still says `dagre`, which is out of date).
- A theme passed to `mermaid.initialize()` beats the per-type default, and a diagram's front matter beats both.

## What to do

- **A page you write (HTML report, Artifact)**: call `mermaid.initialize()` yourself with a pinned Mermaid 12.x, with `redux-color` for light and `redux-dark-color` for dark. Setting it there also gives the types outside the list above the same palette, so one page does not mix two styles. Leave `look` and `layout` at their defaults unless the user asks. A theme name Mermaid does not know falls back to `default` without an error, so check the rendered colours, not only that it parsed.
- **Draw each diagram once per theme and let CSS pick one.** Render every diagram with `redux-color` into one container and with `redux-dark-color` into a second, then show the container that matches the page, under the same CSS conditions that pick the page's own colours (`@media (prefers-color-scheme: dark)` and the page's `data-theme` attribute, if it has one). Do not redraw on a theme change instead: a host such as the Artifact viewer can set the theme just after load, a redraw started then overlaps the first one (`mermaid.render` runs one diagram at a time and `initialize` is global), and the page ends up with light-theme diagrams, dark text on light boxes, on a dark background. Render with `mermaid.render(id, source)` one diagram at a time, with an id unique across both passes; call `mermaid.initialize` once before each pass. Wait for `document.fonts.ready` before the first render, because labels are measured in the web font.
- Write `theme: default` and `look: classic` only to match diagrams that already use the old appearance.

## Check the page

Take a screenshot of the page in a browser (Playwright: `page.screenshot`) and read it: one per theme (`colorScheme: 'dark'` and `'light'` in the browser context), and one more after switching the page's theme once it has loaded. In each, check that every label is legible against its background and that no text runs past its box.
