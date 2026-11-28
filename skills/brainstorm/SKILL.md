---
name: brainstorm
description: Brainstorm N distinct, non-obvious, concrete ideas on any topic, grounded in the user's own context (memory, notes, files they point to such as a CV), grouped by angle with a one-line why-it-fits each, then offer a tick-box form to choose which to pursue and act on the answers. Use on "brainstorm X", "give me 30 ideas for X", "what could I do about X", "list options for X", "ideas for X that suit me". For tools/plugins use brainstorm-tools; for companies, roles and career moves use brainstorm-career; for getting past a specific blocker use brainstorm-solutions.
---

# Brainstorm

Generate options. Evaluating, ranking or planning ideas the user already has is the
`ideation-planning` plugin's job; hand off there afterwards, don't do it here.

Shared procedure, at the plugin root:

- `references/user-context.md`: where to look for the user's context, the overlay folder, the context brief.
- `references/list-format.md`: how to generate (lenses, kill the obvious, concrete, real) and the output layout.
- `references/form-handoff.md`: turning the list into a feedback form and processing the answers.

## Inputs

- **Prompt**: the topic and any constraints ("weekend projects for a small flat, under $50").
- **Count N**: from the request; else `config.json` `default_count`; else **20**.
- **Files**: anything the user names. Read them in step 1.

If the topic is too vague to brainstorm usefully ("ideas"), ask one clarifying question. Otherwise
don't ask; make assumptions and state them in the "Grounded in" line.

## Steps

1. **Gather context** per `references/user-context.md`: overlay, memory recall, notes/context
   search, the named files. Write the context brief. Keep it to a few lookups.
2. **Choose lenses.** 4–8 angles that split the topic differently (see `list-format.md` step 2).
   Pick ones the context makes relevant: if the user is time-poor, a "under an hour" lens; if they
   have an unusual skill pair, a "combine X and Y" lens.
3. **Generate N items** following `list-format.md`: concrete, distinct, real, each with *Fits:*.
   Exclude what the context says is done or ruled out.
4. **Present** in the layout from `list-format.md`, with 3–5 top picks at the end.
5. **Offer the form** in one line: "Want these in a form to mark Now / Soon / Later / Never?"
   Skip the offer for N under ~8 (the user can just answer in chat) unless they asked for a form.
   On yes, or if the request asked for one ("...and let me tick them"), follow
   `references/form-handoff.md` (or skill `brainstorm-form`).

## Acting on the picks

For each item the user chose to pursue (Now/Yes/ticked), in that order of priority:

- If a note says what to do, do that.
- Otherwise give a 3–5 line next-step plan for each **Now** item: first action, what it needs,
  how they'll know it worked. **Soon/Later** items get one line each and are saved if a save dir
  is configured.
- Offer, in one line, the right downstream step instead of doing it unasked:
  capture as ideas (`ideation-planning:idea-capture`), evaluate or rank the shortlist
  (`ideation-planning:eval-batch`, `ideation-planning:rank-ideas`), or a specialist skill that fits
  the topic (search the skill catalogue if one is available).
- Rejected items: offer to add them to `exclusions.md` / memory so they don't come back.

## Done when

The list is N items (or fewer with a stated reason), every item concrete and with a fit line,
named entities verified or marked, and, if a form was used, every answered item has an outcome.
