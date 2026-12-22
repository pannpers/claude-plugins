---
name: web-css
description: >-
  Modern CSS checked against Baseline browser support. Use it when you write or edit CSS that uses newer features (container queries, @scope, :has(), popover, anchor positioning, view transitions, scroll-driven animations, ...) or replaces JavaScript with CSS.
---

# Modern CSS

The repository's own rules (`AGENTS.md`, `CLAUDE.md`, the linter configuration) and the code next to yours win over this skill. The browser targets are in `browserslist` or the build tool's `target`.

## Check Baseline before you use a feature

Do not rely on memory for browser support; it changes every month.

```bash
# Feature status: limited, newly (all core browsers, < 30 months) or widely
curl -s "https://api.webstatus.dev/v1/features?q=id:anchor-positioning" | python3 -c "import json,sys;[print(f['feature_id'],f['baseline']) for f in json.load(sys.stdin)['data']]"
# Search by name when you do not know the id
curl -s "https://api.webstatus.dev/v1/features?q=name:popover"
```

A feature can be `limited` as a whole while the parts you use are Baseline. Check the specific properties and values in web-features:

```bash
curl -s https://cdn.jsdelivr.net/npm/web-features/data.json | python3 -c "
import json,sys;f=json.load(sys.stdin)['features']['anchor-positioning']['status']['by_compat_key']
[print(k,v.get('baseline'),v.get('baseline_low_date')) for k,v in f.items()]"
```

Then decide: Baseline for the project's targets, use it; not Baseline, use it only as an enhancement that fails safely (`@supports`, or a layout that is acceptable without it), or use the older technique. Say which you chose.

## Read the reference page

```bash
# MDN: the page's JSON names its source file and its compat keys
curl -sL https://developer.mozilla.org/en-US/docs/Web/CSS/<name>/index.json | python3 -c "import json,sys;d=json.load(sys.stdin)['doc'];print(d['source']['folder'],d.get('browserCompat'))"
curl -sL https://raw.githubusercontent.com/mdn/content/main/files/<folder>/index.md
```

## Decisions

- A component that appears in containers of different widths responds to its container (`@container`); page-level changes and user preferences use `@media`.
- Prefer intrinsic sizing (`min()`, `clamp()`, `auto-fit` with `minmax()`) to breakpoints.
- Popups, state-dependent styling, scroll-linked effects and page transitions often no longer need script. Check Baseline first, and keep keyboard and screen-reader behaviour (`web-html-a11y` skill) when you replace a scripted widget.
- Motion respects `prefers-reduced-motion`.

Check the result in a browser at a narrow and a wide viewport, and in each engine the project supports when the feature is newly Baseline or an enhancement. Report the Baseline status you found; if no browser was available, say so.
