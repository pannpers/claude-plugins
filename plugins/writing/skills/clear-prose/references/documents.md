# Documents with sections

A document is read by someone who has seen neither the code nor the discussion that produced it, often starting in the middle. Its order is part of its meaning: a term used before it is explained, or a figure that disagrees with the text, stops that reader even when every sentence is clear. This file covers what the steps in SKILL.md do not: the reading order, where terms are defined, how to change an existing document, and the checklist a finished document must pass.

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
6. **Fix the class, not the instance.** When a reviewer flags one sentence, search the whole document set for the same word or the same pattern, and fix every hit.

## Check before handing it over

Answer every question of the checklist below with yes or no for the finished document. Each comes from review comments that stopped documents more than once; a question answered no is a fault to fix before anyone else reads the document.

1. **Read the finished document from top to bottom as a first-time reader** and answer the checklist.
2. **Ask a reader who did not write it.** When another model or a colleague is available, give it the finished document, the sources it links to and this checklist (not your intent or the diff). Ask it to answer each question and to quote the line for each no. Check each objection against the document before acting on it.
3. **Check every copy.** A document that is also published elsewhere (a hosted page, a wiki, a shared artifact, a pull request description) is not updated until that copy is.

### Checklist

Terms

1. Is every term, abbreviation, code and label (in the text, a heading, a table cell, a figure, a reference such as "D3") defined before its first use, in this document or in a source it links to?
2. Is every noun that carries logic a defined name? An everyday word used as a concept (the answer, the target, the work list, the mark) is an undefined term.
3. Does every mention of a defined thing use its defined name exactly, figure labels included, with no synonym, translation or retired name?
4. Where a sentence states an outcome, does it name the resulting state rather than a vague verb (accept, handle, skip the comparison)?

Order and length

5. Does each section open with what it is about and why the reader needs it at this point?
6. Does a sentence before each figure or table say what the figure is meant to show?
7. Does every sentence rely only on premises introduced above it? If a later section introduces one, move that section up.
8. Would the reader miss each sentence if it were deleted? A sentence that restates the figure beside it, states the obvious or says what the section is not about is deleted.
9. Is each flow, rule and reason in one place only (one figure, or one section)?
10. Does every sentence match this document's level of detail? Detail that only a reader of one part needs goes to the document about that part.
11. Is each bullet one short item, never a paragraph?

Figures

12. Is every procedure, set of conditions and state change drawn as a flowchart or a state diagram, never written as a paragraph or a table? A table holds data, not branching.
13. Was each figure chosen because its content is order, branching, time or structure, and does it have one purpose that no other figure partly repeats?
14. Does each decision in a flowchart test one condition, stated positively, that the reader can check on a named thing?
15. Does each state diagram arrow carry its event and its condition, and, in the rendered figure, does no edge cross another edge or a label?
16. Does each arrow point the way the action or the data flows, and does each stop, retry or timeout name who does it?
17. Is decoration (strikethrough, markers, colour) used only where it helps the reader?

Evidence and examples

18. Do the statements, figures and examples agree with each other and with the sources, checked by searching rather than from memory?
19. Does every number and threshold state its basis (measured, with the date; derived from another value; or inherited from an earlier system)?
20. Does each rule that is not obvious from its name have a concrete example (a date, a value, a record)?
21. In a request for a decision, does each item say what is decided, the gain and the loss of each option, and the recommendation with its reason and risks, naming things instead of numbering them?
