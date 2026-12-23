---
name: design-review
description: >-
  Review a design without patching it into special cases: verify its premises with real data and the current implementation, fix the premise behind several objections, and count rules and exceptions. Use it when you draft or revise a software design (domain model, spec, architecture) or answer objections to one ("レビューして", "devil's advocate", "指摘に対応して").
---

# Design review

A design answered objection by objection grows: each fix adds an attribute, a rule or an exception, and the next round finds problems in those. Measured on one domain-model redesign (2026-12): five review rounds, each adding machinery, until one measured fact about the source removed most of it. This skill stops that loop by checking premises first and by refusing fixes that only add.

## 1. Before designing: verify the premises

List every premise the design rests on: what each source returns (fields, history, size, timing), who reads each output and why, and which decisions were already made. For each one:

- **Read the current implementation** that produces the thing being replaced or migrated, not only its description. The code holds rules no document mentions.
- **Measure** what an external source actually returns (one request, a count, a date range). Write the date and the numbers next to the premise.
- **Ask why a decision was made** when a premise is a decision ("use provider X"). The reason (for example "the output must equal the current system's") is the real requirement; the decision may be one way to meet it.

Mark each premise verified, or unverified with what would verify it. Do not start the design on an unverified premise that the design depends on.

## 2. Simplicity is counted in rules and exceptions

- Count the rules and the exceptions (special cases, flags, per-instance overrides) the design needs. Fewer concepts is not the goal.
- Things with a different lifecycle, owner or reader are different concepts. Merging them to reduce the concept count moves the difference into exceptions, which is more complex, not less.
- A proposal that merges or splits concepts states two things, or it is not ready to show:
  - **The history.** When these concepts were last merged or split, and why (git log, the design document, the owner's comments). If the proposal undoes an earlier decision, name what changed since then. One domain model was merged, split three weeks later and then almost merged again, because the last proposal counted entities and did not read why they had been split.
  - **What depends on the kind, before and after.** List every attribute, input and enum value whose presence or meaning differs between the kinds ("unset for a snapshot", "here `error` also means not found"). A shorter list is the evidence for the change; a lower number of concepts is not.

## 3. Answering a review round

1. Before fixing anything, group the objections by cause. If two or more come from one premise or one structural choice, question that premise first (back to step 1). Fix the cause, not each instance.
2. For each proposed change, show the rule and exception count before and after. A change that only adds needs a stated requirement or measured scenario; otherwise reject it.
3. Sort the remaining objections into design choices, details that existing contracts already decide (write them when writing the spec), and decisions that belong to the owner. Only design choices change the design.
4. Stop the rounds when the objections no longer change the structure. More rounds then add patches, not quality. Say why you stopped.

## 4. Asking another model to review

Give the sources (requirements, decisions, the current implementation, measured samples) and the question, not your conclusion. Ask for objections only, each with severity, a concrete failing scenario and `path:line` evidence, and ask it to name any concept, attribute or rule that no requirement or measured scenario needs. Verify every objection against the sources before accepting it.
