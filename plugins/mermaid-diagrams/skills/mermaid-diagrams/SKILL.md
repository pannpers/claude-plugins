---
name: mermaid-diagrams
description: >-
  Choose the Mermaid diagram type that fits the information (30+ types, not only flowchart and sequence), write it from the current official syntax page, and check that it renders. Use it every time you write a ```mermaid block or a "mermaid" pre element, and when the user asks for a diagram, chart, 図, 図解, フロー図 or 可視化.
---

# mermaid-diagrams

This skill holds only what the official documentation does not tell you: which type fits which information, which renderer runs which version, and how to check a diagram. Read the syntax from the official page each time (step 3): Mermaid releases often, and remembered syntax is out of date.

## Step 1: Name the question the diagram answers

Write down, in one line, what the reader should be able to answer after a glance. The type follows from that question, not from the subject. "How does the payment flow work?" can be a sequence (who calls whom, in order), a state machine (what states a payment passes through) or a sankey (where the money goes) — each answers a different question.

If a table or two sentences answer the question as well, use them.

## Step 2: Pick the type

Look the question up in this table. The left column is the shape of the information; the keyword is what the diagram starts with; the slug names the official page (step 3). "Since" is the first Mermaid version with the type, taken from the official page heading or the changelog; blank means older than v10.3 and safe everywhere.

### Flow, order and behaviour

| Shape of the information | Type (keyword) | Slug | Since |
|---|---|---|---|
| Steps with decisions and loops | `flowchart` | flowchart | |
| Steps split by who does them (team, system per lane) | `swimlane-beta` | swimlanes | 11.16.0 |
| Messages between participants over time | `sequenceDiagram` | sequenceDiagram | |
| Same, written as code-like nested calls | `zenuml` | zenuml | |
| States of one thing and the events that move it | `stateDiagram-v2` | stateDiagram | |
| Commands, events and read models of an event-sourced system | `eventmodeling` | eventmodeling | 11.15.0 |
| Agents, the tasks and tools they run, control and data between them | `agentflow-beta` | agentflow | 12.0.0 |
| A user's steps with how they feel at each | `journey` | userJourney | |
| Grammar of a language, CLI or format (syntax diagram) | `railroad-ebnf-beta` (also `-abnf-`, `-peg-`, plain IR) | railroad | 11.16.0 |

### Structure and relationships

| Shape of the information | Type (keyword) | Slug | Since |
|---|---|---|---|
| Tables, columns and their cardinalities | `erDiagram` | entityRelationshipDiagram | |
| Types, fields, methods, inheritance | `classDiagram` | classDiagram | |
| Services, databases and queues inside cloud or network groups, with icons | `architecture-beta` | architecture | 11.1.0 |
| Boxes you place yourself in rows and columns (layered stack, memory layout) | `block` (`block-beta` on older renderers) | block | |
| System context, containers, components (C4 model) | `C4Context` and siblings | c4 | |
| Actors and what they can do with the system | `usecase-beta` | usecase | 12.0.0 |
| Requirements, their risk and what satisfies or verifies them | `requirementDiagram` | requirementDiagram | |
| Bit or byte layout of a header or wire format | `packet` | packet | 11.0.0 |
| Directory or file tree | `treeView-beta` | treeView | 11.14.0 |
| Ideas branching from one centre | `mindmap` | mindmap | |
| Branches, commits, merges, cherry-picks | `gitGraph` | gitgraph | |

### Quantities and comparison

| Shape of the information | Type (keyword) | Slug | Since |
|---|---|---|---|
| Flow of a quantity from sources to sinks (cost, traffic, users) | `sankey` (`sankey-beta` on older renderers) | sankey | 10.3.0 |
| Values over an ordered axis, as bars and/or lines | `xychart` (`xychart-beta` on older renderers) | xyChart | |
| Shares of one whole, few slices | `pie` | pie | |
| Shares of a whole that nest (cost by service by SKU) | `treemap-beta` | treemap | 11.8.0 |
| Several items scored on the same 3+ axes | `radar-beta` | radar | 11.6.0 |
| Items placed on two axes (effort vs impact) | `quadrantChart` | quadrantChart | |
| Overlap between sets | `venn-beta` | venn | 11.12.3 |

### Time and planning

| Shape of the information | Type (keyword) | Slug | Since |
|---|---|---|---|
| Tasks with dates, durations and dependencies | `gantt` | gantt | |
| Events or periods in order, no exact durations | `timeline` | timeline | |
| Work items by status column | `kanban` | kanban | 11.4.0 |

### Analysis and strategy

| Shape of the information | Type (keyword) | Slug | Since |
|---|---|---|---|
| Causes of one problem, grouped by category (root cause, incident review) | `ishikawa-beta` | ishikawa | 11.12.3 |
| Value chain against evolution (genesis to commodity) | `wardley-beta` | wardley | 11.14.0 |
| Problems sorted into clear / complicated / complex / chaotic | `cynefin-beta` | cynefin | 11.16.0 |

Tie-breakers:

- Proportions → never a flowchart with numbers on the edges; use sankey, pie, treemap or xychart, which draw the size.
- Architecture → `architecture-beta` when the point is what runs where (groups, icons); `flowchart` with subgraphs when the point is the path a request takes; `C4Context` when the reader knows C4.
- Rules of one thing → text, not `requirementDiagram`. A requirement diagram earns its place only when it shows links between requirements and other things (what satisfies, verifies, derives from or refines what), for example one rule traced across specs, code and tests. Boxes that repeat a list of rule titles add nothing, and their copy of the text drifts from the source. An ER diagram answers a different question (which entities relate, with what cardinality), so one does not replace the other.
- A user's goal and the operations it is made of → `usecase-beta`: the actor, the goal inside a `systemBoundary`, and an `include` edge to each operation. Draw it where the goal is written (a story or user-facing spec), not on each operation, which has no actor of its own. It shows who and what, not order; keep the order in a sequence diagram or the text.
- States of one thing → `stateDiagram-v2` with the event and the condition written on each arrow (`<br/>` for line breaks, a `note` for a condition shared by several arrows). Do not number the arrows and explain them in a table beside the diagram: the reader has to hop between the two, and bare short labels are what leave conditions ambiguous. If `direction LR` shrinks the labels until they are hard to read, use `direction TB`.
- A procedure or a decision (what to download, when to accept or retry, how to compare) → `flowchart`, with each condition written as a concrete check ("HTTP 200 and the whole body received", not "content is fine"). Do not explain business logic as a table; a table is for data such as a mapping or examples.
- Over about 15 nodes or 30 edges, split the diagram or move the detail into a table. A picture the reader cannot take in at once has stopped helping.

## Step 3: Read the official page for the syntax

Fetch the page's Markdown source from the release tag of the version that will draw the diagram (step 4; 12.3.0 covers GitHub and the pages you write). It is the exact text (WebFetch would summarize it), and every feature heading carries the version it needs, such as "(v11.16.0+)":

```bash
curl -sfL https://raw.githubusercontent.com/mermaid-js/mermaid/mermaid@12.3.0/packages/mermaid/src/docs/syntax/<slug>.md -o <slug>.md
```

Some pages run past 1,000 lines (flowchart, sequenceDiagram); read the first example and the list of headings rather than loading the whole page:

```bash
grep -n '^#' <slug>.md      # the page's feature list; a heading such as "(v11.3.0+)" names the version it needs
```

Use a feature (node shapes, participant types, icons, subgraphs) when it tells the reader something, not to decorate. Do not read the `develop` branch: since 2026-12-16 it documents v13, which these renderers do not run. From tag `mermaid@13.0.0` on, the pages are under `packages/docs/`. To give the user a link, use `https://mermaid.ai/open-source/syntax/<slug>.html`.

## Step 4: Check the renderer's version

A diagram that the renderer cannot parse shows as an error box, so the type has to exist in the Mermaid version where it will be read.

| Where it renders | Mermaid version | What to do |
|---|---|---|
| HTML page or report you write | You choose: import a pinned version from cdn.jsdelivr.net (or read the `mermaid@` import of the template you use) | Use any type up to that version. |
| Artifact page | You choose: import a pinned version from cdn.jsdelivr.net, at least two weeks old per the artifact rules (`npm view mermaid time` lists release dates) | Pin 12.3.0. Before you move to v13, read `packages/docs/config/migration.md` at its tag: it renames the default themes and changes how labels are drawn. |
| GitHub (PR, issue, README, wiki) | Not published, but readable from GitHub's viewer bundle: 12.3.0 on 2026-12-22 | Check it when you need a type newer than v11.0: `curl -sL https://viewscreen.githubusercontent.com/markdown/mermaid \| grep -o 'mermaidMarkdown-[^"]*\.js'`, fetch that file from `https://viewscreen.githubusercontent.com/static/assets/`, and `grep -o 'renderer.draw([^)]*)'` prints the version. |
| Claude Docs | Follow the docs `topic.diagram` guide: it draws new pictures as SVG widgets and edits an existing ```mermaid block in place | Use this skill's step 1 and step 2 to choose the picture, and the docs guide to draw it. |
| Anywhere else (VS Code preview, Notion, a static site) | Unknown | Treat it like GitHub. |

If the best type is too new for the renderer, take the next best type from step 2 and say in one line why (for example, "a pie instead of a treemap because GitHub cannot render treemap-beta yet").

## Step 5: Leave the appearance to the renderer, or set it where you own the page

- **GitHub and other hosts you do not control**: write no `theme` in the diagram. GitHub passes `theme: "dark"` or `"default"` from the viewer's colour mode, so its diagrams get that theme with the `neo` look and ELK. A `theme` in front matter overrides that switch: `redux-color` on a dark GitHub page draws black arrows on the dark background. `look` and `layout` in front matter are safe there, but the defaults are usually what you want.
- **A page you write (HTML report, Artifact)**: read [references/html-pages.md](references/html-pages.md) before you write the script. It says how to set the theme, why each diagram is drawn once per theme, and how to check the page.

## Step 6: Check that it renders

Write each diagram to a `.mmd` file in your scratchpad and render it before you hand it over:

```bash
mmdc -i diagram.mmd -o diagram.svg --quiet && echo OK
```

`mmdc` is `@mermaid-js/mermaid-cli`; if it reports `Could not find chrome-headless-shell`, run `npx puppeteer browsers install chrome-headless-shell` once. It runs the newest Mermaid its version range allows, not the renderer's. To check against the renderer's version, install that one next to the CLI in a temporary directory:

```bash
npm install --prefix <tmp-dir> @mermaid-js/mermaid-cli mermaid@<renderer version>
<tmp-dir>/node_modules/.bin/mmdc -i diagram.mmd -o diagram.svg --quiet && echo OK
```

Then look at the rendered image: every label is legible against its background, and no text runs past its box or under a lifeline. Fix an overflow with a line break (`<br/>`) or shorter words, not a smaller font. Write a word instead of an emoji, which may draw as an empty box.

For a GitHub diagram, also render it as GitHub does, with `-c` pointing at a config file holding `{"theme":"dark"}`, and look at the result on a dark background (`-b '#0d1117'`, PNG output); the light case is `{"theme":"default"}`. On a parse error, fix the line it names from the official page and render again. If `mmdc` is not installed, or you did not look at the rendered image, say that the diagram was not checked, and do not report it as checked.
