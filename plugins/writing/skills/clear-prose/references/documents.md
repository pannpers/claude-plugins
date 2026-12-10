# Documents with sections

A document is read by someone who has seen neither the code nor the discussion that produced it, often starting in the middle. Its order is part of its meaning: a term used before it is explained, or a figure that disagrees with the text, stops that reader even when every sentence is clear. This file covers what the steps in SKILL.md do not: the reading order, where terms are defined, and how to change an existing document.

## Plan the reading order before writing

Write two short lists in your notes before you touch the text.

1. **The reader's questions, in order.** What a first-time reader asks first, next and last (what is this, who takes part, what does it handle, how does it run, what can go wrong). Each section answers one question, in that order. The section heading states its answer, not only its topic.
2. **The terms.** For every term the document relies on: where it is first used and where it is defined. A label in a figure, a table cell or a heading is a use too, and readers look at a figure before the paragraph under it. The definition comes before the first use, or in the same sentence. A term with no definition yet is a gap: define it, or do not use it.

Open the document with its purpose (what the reader can do with it), what the thing it describes is, the order of its sections and why that order, and how to read any notation it uses. A section that lists what the document leaves out says why (another document covers it, it is out of scope).

## Write each section so it can be read alone

1. **Open with the context.** One or two sentences on the situation the section is about (who is doing what, and why it matters), and on what the section or its figure shows.
2. **Then the point.** What the reader should take away or check, as a short list of claims with their conditions.
3. **Then the detail.** The figure, the table, the long explanation.

Prefer a figure where the content is order, branching, time or structure, and keep the prose around it to what the figure cannot show.

## Change a document by re-planning it, not by inserting into it

A change made where it happens to fit (a new row at the end of a table, a paragraph appended to the nearest section, a "(X too)" added to a label) leaves the document correct line by line and wrong as a whole: new terms are used before they are defined, a section starts to answer two questions, and older figures still show the previous design. So, for every change, including one that looks like a single section:

1. **Read the whole current document first**, and redo the two lists above with the change in it. Decide where each new concept is introduced and which question it answers.
2. **Move content to the section whose question it answers.** If no section asks that question, add a section in the right place in the order, not at the end of the nearest one.
3. **Rewrite every affected section as a whole**: its heading, its opening context, its figures and its tables. Search the document for every figure, label, table and example that shows the changed part (overview maps and timelines too) and update each one.
4. **Remove what the change made obsolete**: old terms, old figures, sentences that explained the previous design.
5. **Keep change notes out of the body.** A first-time reader does not need the history. Put "what changed since the last version" in the pull request, the commit message, or a collapsed note at the end of the page.

## Check before handing it over

1. **Read the finished document from top to bottom as a first-time reader.** At each term, in the text or in a figure, ask whether it was defined above. At each section, ask whether its first sentences tell you why you are reading it now.
2. **Ask a reader who did not write it.** When another model or a colleague is available, give it the finished document only (not your intent or the diff) and ask for objections: terms used before their definition, breaks in the flow, figures that disagree with the text, sections that answer two questions. Check each objection against the document before acting on it.
3. **Check every copy.** A document that is also published elsewhere (a hosted page, a wiki, a shared artifact) is not updated until that copy is.
