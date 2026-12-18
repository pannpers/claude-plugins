---
name: clear-prose
description: Write and revise prose that a person will read, in any language, by first explaining the point concretely and only then tightening it without losing meaning or key conditions. Apply it by default, without being asked, to every human-facing text - replies and explanations to the user in chat, design docs, architecture pages and other HTML or Markdown documents, READMEs, runbooks, specs, issues, pull request descriptions and comments, review replies, commit messages, release notes, Slack messages and code comments - including when another skill drives the task and this one shapes only its prose. Use it as well whenever an existing document changes, even by one section, because a change inserted where it happens to fit leaves terms used before they are defined and figures that no longer match. Also use it when the user asks to make text clearer, more natural or better structured, or complains that text is vague, terse, jargon-heavy, patched together or reads like a translation (わかりやすく, 自然な日本語で, 直訳っぽい, 何を言いたいのかわからない, 構成を見直して, ツギハギ). Skip it for typo-only fixes, code itself, literal translation and verbatim copying.
---

# Clear Prose

Text written short from a vague idea tends to drop causes, conditions and subjects, and the reader cannot tell what it means. This happens in any language: in Japanese as missing subjects and translated-sounding phrasing, in English as vague passives, bare noun stacks and unqualified claims. So build the meaning first, the way you would explain it aloud to the reader, and shorten only what is already clear, keeping the information the reader needs.

Scale the effort to the text. For a two-line commit message or chat reply, run the steps in your head; for a design doc or a pull request description, work through them deliberately.

**For a document with sections** (a design doc, an architecture page, a README, a runbook, a spec, a long pull request description), and for any change to an existing one, also read [references/documents.md](references/documents.md) before you write. It covers the reading order, where each term is defined, how to change a document without patching it, and the checklist the finished document must pass before anyone else reads it. Also use that checklist when you review a document someone else wrote.

## Steps

1. **Decide what to say.** Read the target text together with the text around it, and the figures and tables when they carry part of the explanation. Check the reader, the purpose, the register and the scope of the request, and use what the conversation has already established. State the central point in one sentence. If you cannot decide what the text should mean, ask instead of filling the gap with a guess.
2. **Explain it once in full.** Make concrete, as far as needed, what happens to what, why, and under which conditions or exceptions. Abstract words such as separate, manage, handle, support or guarantee (分離, 管理, 対応, 保証) hide the action: say what actually happens and when. Keep facts, recommendations and possibilities apart, and add nothing you have no basis for. Explaining aloud is a way to find the meaning; the finished text still takes the register the reader and purpose call for.
3. **Sort topics and conditions.** Separate mechanism, conditions, exceptions and cautions, and put different topics in different sentences. Place each condition next to the statement it applies to (the same sentence, the same table cell). Keep important terms and constraints, explained where they appear. Move or drop repetition and side topics only when the request covers it; a large deletion, a move or a new section order needs the user's agreement when they asked for less.
4. **Shorten without changing the meaning.** Cut repetition, preambles and roundabout wording. Do not change the claim, its subject, cause and effect, comparisons, how strongly something is asserted, or important conditions. Prefer plain wording that carries the meaning over a coined phrase. If the text is still hard to read, narrow the topics or restructure rather than deleting more words.
5. **Check the finished text.** Read only the final text and confirm the point and its conditions come across. Check that adjacent sentences do not jump between topics and that no term shifts meaning. If something still reads oddly, go back to the structure (step 3) instead of swapping one word for another. If shortening lost meaning, put the needed explanation back.

## Names and sentences

- **Use the names the source defines.** When the text describes a system, a spec or a codebase, call each thing by the name that source gives it (an entity, an attribute, a state, a screen), and define a name once, where the reader first meets it or in a short glossary. Do not swap in a plain word that sounds close: in Japanese, 状況 for a `status`, 登録 for a sign-up. The reader cannot tell whether it is the same thing or a new one, and the word means nothing to anyone who opens the source.
- **Give every sentence a subject and a verb.** Say who acts and what they do: "the app saves Tracking", not "saved as Tracking" or a bare noun phrase. This holds for labels inside diagrams, table cells and bullet points too, where subjects go missing most often.
- **Say what to do, and keep the negatives that carry meaning.** Write what the reader should do in the positive ("check the setting", not "don't forget the setting"), and do not open an explanation with what something is not ("X is not just one feature"); say what it is. Keep the negative form for prohibitions, exceptions, conditions, things that cannot be done and contrasts, where turning it positive would change the scope.

## Rewriting examples

| Vague | Concrete |
| --- | --- |
| 受付と完了確認を分離する | 処理の終了を待たずに受付済みと返し、結果は後から問い合わせてもらう |
| The cache is managed per tenant. | Each tenant gets its own cache; clearing one tenant's cache leaves the others untouched. |

The examples show how to turn an abstract word into the action behind it. Take the actual content from the source, not from the example.

## When information is missing

| Situation | What to do |
| --- | --- |
| The source can be read in more than one way | Read the surrounding text; if it stays ambiguous, ask. |
| A technical condition cannot be confirmed | Say which point is unconfirmed and explain only what you could confirm. |
| The requested length cannot hold the important conditions | Propose the length or structure that keeps them. |
| A save or the rendered result cannot be checked | Report the text change and the unchecked save or display separately. |

## Output

Show the finished text first. Share drafts or the reasoning behind them only when asked. When editing, change only the source and the range the user named, keep any changes the user already made, and make the text, tables, figures and notes agree with each other. If you could not confirm that a save or display succeeded, say so separately. For a review or a consultation, stop at a proposal and say that nothing was applied.

A pull request description, a summary comment or a report in chat states the current result and what the reader has to do. Leave out the history of how it got there and lists of changed files; the commits hold those.

When another skill or a project rule sets the format of the text (a pull request template, a commit message convention, a required language), follow that format and apply these steps to the prose inside it.

Use the user's corrections for the rest of the conversation. Write them back into this skill or a setting only when the user asks.

## Source

The method (explain first, then shorten) is adapted from the `explain-before-shorten` skill in [nyatinte/dotfiles](https://github.com/nyatinte/dotfiles) (MIT, commit 5cd28ef), which was inspired by [AI の謎な説明文を直すスキル (Zenn)](https://zenn.dev/microsoft/articles/explain-before-shorten). The rules on context, abstract words, positive and negative forms, adjacent sentences, keeping text and figures in agreement, and missing information were added on 2026-12-10 from the article's own version of the skill (updated 2026-10-29 and 2026-11-02).
