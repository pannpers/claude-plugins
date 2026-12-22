---
name: go-doc-comments
description: >-
  Go doc comments that render correctly on pkg.go.dev: lists, headings, code blocks, doc links, Deprecated notes. Use it when you write or fix doc comments in a .go file.
---

# Go doc comments

The repository's own rules (`AGENTS.md`, `CLAUDE.md`, the linter configuration) and the code next to yours win over this skill. The syntax is at `https://raw.githubusercontent.com/golang/website/master/_content/doc/comment.md`.

Say what a caller must handle: what it returns on failure, whether it is safe for concurrent use, what it blocks on. Leave out how it works.

These look fine in the source and break when rendered. gofmt does not fix them:

| You want | Write | Not |
|---|---|---|
| A list | Indent the item lines: `//   - item` | `// - item` at the left margin, which renders as an ordinary paragraph |
| A heading | `// # Heading`, unindented, with a blank comment line before and after | `// #Heading`, an indented `# Heading`, or a heading with no following text |
| A code block | Indent every line of the block | Unindented lines, which become paragraphs |

Check with `go doc <pkg>.<Name>` inside the module: a list or heading that did not render shows up as run-together text.
