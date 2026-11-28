---
name: brainstorm-form
description: Turn any brainstorm or idea list (from this plugin, from chat, or a file) into a local tick-box feedback form via the feedback plugin (Now/Soon/Later/Never, tick to pursue, Yes/No/Not sure, 1-5, or custom answers), then read the responses back and act on them - which to pursue, which to drop, follow-up actions, another round. Use on "put these in a form", "let me tick which ones", "make a checklist of these ideas", "I've ticked them", "done with the brainstorm form".
---

# Brainstorm form

The procedure is `references/form-handoff.md` at the plugin root. This skill is the entry point
when the list already exists. The `feedback` plugin's `feedback-panel` skill is the authority on
the CLI; read it if a command below fails.

## 1. Get the list

- From this session: the last brainstorm output.
- From a file the user names: parse groups (headings) and items (numbered or bulleted lines).
- From pasted text: same.

Give every item a stable id `<group-slug>:<item-slug>` and keep its list number. If the list has
no groups, use one group named after the topic. If items lack a *why* line, leave `detail` as the
item text; don't invent rationale.

## 2. Choose the answers

Use what the user asked for. If they didn't say, default to `priority` (Now / Soon / Later /
Never) for ideas to pursue, `check` for "which ones", `pick-and-annotate` when each pick needs a
reason. Overlay `config.json` `form_template` overrides the default. The table is in
`form-handoff.md` step 1.

## 3. Build, open, wait

`form-handoff.md` steps 2–3: write `items.json` (+ `suggestions.json` for top picks), then
`feedback-panel new ... --name brainstorm-<topic-slug>`. Tell the user the item count and to
press Submit. Don't continue until they've submitted or said they're done.

## 4. Process the responses

`feedback-panel result <session> --json`, then `form-handoff.md` step 4:

- Summary first: "Now: 4 (3, 7, 12, 19). Soon: 6. Later: 3. Never: 7. 2 notes."
- **Pursue** (Now / Yes / ticked / rating 4–5): if the list came from a brainstorm skill, follow
  that skill's "Acting on the picks". Otherwise give a short next-step plan per item.
- **Defer** (Soon / Later / Not sure): save them (overlay save dir, or offer to capture with
  `ideation-planning:idea-capture`).
- **Drop** (Never / No / unticked when ticks were the answer): offer once to record them as
  excluded (overlay `exclusions.md` or memory).
- **Notes**: instructions. "more like this" → generate more in that vein as a new group;
  "merge with N" → merge; "wrong" → fix the premise in the context brief and say so.
- Write an outcome for every answered item (`feedback-panel outcome ...`).

## 5. Next round or close

If notes asked for more items, add them and run the next round on the same session
(`feedback-panel wait <session> --next`, `result --new`). When everything answered has an outcome,
close it: `feedback done <session>`, commit `done/<session>` in the forms repo and push.

## No feedback plugin

Use the Markdown checklist fallback at the end of `form-handoff.md`.
