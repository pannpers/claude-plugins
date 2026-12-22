---
name: web-html-a11y
description: >-
  Accessible HTML and interactive widgets, with the APG and MDN sources. Use it when you write or review markup or a component template: dialogs, menus, tabs, comboboxes, forms, focus and keyboard handling, ARIA, images, contrast.
---

# Semantic HTML and accessibility

The repository's own rules (`AGENTS.md`, `CLAUDE.md`, the linter configuration) and the code next to yours win over this skill. Reuse the existing dialogs, forms and buttons instead of building a second version.

## Read the source

```bash
# APG pattern for a widget: roles, states and the expected keyboard behaviour
gh api repos/w3c/aria-practices/contents/content/patterns --jq '.[].name'        # list
curl -sL https://raw.githubusercontent.com/w3c/aria-practices/main/content/patterns/<name>/<name>-pattern.html | python3 -c "import sys,re,html;print(html.unescape(re.sub(r'\s+',' ',re.sub(r'<[^>]+>',' ',sys.stdin.read()))))"
# MDN for an element or attribute (the JSON names the source file)
curl -sL https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/<element>/index.json | python3 -c "import json,sys;print(json.load(sys.stdin)['doc']['source']['folder'])"
curl -sL https://raw.githubusercontent.com/mdn/content/main/files/<folder>/index.md
```

Check browser support for newer elements and attributes (`<dialog>` with `closedby`, `popover`, `<details name>`, customizable `<select>`) with the Baseline check in the `web-css` skill.

## Decisions

- **Native element first.** ARIA adds a role but none of the behaviour. When no element fits, implement every keyboard interaction the APG pattern lists.
- **Focus**: a dialog moves focus in when it opens and returns it to the opener when it closes; the modal `<dialog>` with `showModal()` does both.
- **Forms**: tie each error message to its field (`aria-describedby`, `aria-invalid`); a placeholder is not a label.
- **Images**: set `width` and `height` or `aspect-ratio`. `loading="lazy"` only below the fold; the largest image above it gets `fetchpriority="high"`.
- **Contrast**: WCAG 2.2 AA, including 3:1 for focus indicators and control boundaries.

## Verify before you hand over

1. Run the repository's accessibility checks (an axe integration in Storybook, Playwright or the unit tests). Without one, run axe against the page (`@axe-core/playwright`, or `npx @axe-core/cli <url>`). Automated checks find only part of the problems.
2. Use the keyboard only: Tab through the changed screen, operate each control with Enter, Space, the arrow keys and Escape as its APG pattern says, and check that focus is visible and never lost.
3. Check the accessible names and roles, for example with Playwright's `locator.ariaSnapshot()` or the browser's accessibility tree.

Report what ran and what you checked by hand; if no browser was available, say so.
