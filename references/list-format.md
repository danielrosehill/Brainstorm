# The brainstorm list: how to generate and present it

## Generating

1. **Count.** Use the N the user gave. If none, use the skill's default (or `config.json`). Hit N
   exactly; if the space genuinely can't hold N good items, stop short and say so rather than pad.
2. **Diverge on purpose.** Before writing items, pick 4–8 *lenses* (angles) that cut the space
   differently: by audience, by effort/cost, by time horizon, by mechanism, adjacent domains,
   inversions ("the opposite of the obvious"), constraints turned into features, combinations of
   two of the user's strengths. Spread items across lenses. These lenses usually become the groups.
3. **Kill the obvious.** List (to yourself) the 5–10 answers anyone would give first. Keep at most
   a couple, and only if they fit this user unusually well; mark them `(obvious, kept because ...)`.
4. **Concrete, not categories.** Every item names a specific thing: a company, a title, a tool,
   an action, a product, with enough detail to act on. "Look into fintech" is not an item;
   "Pitch <named company>'s docs team on X" is.
5. **Distinct.** No two items that would lead to the same next step. Merge near-duplicates.
6. **Real.** Named entities (companies, tools, plugins, titles, events) must exist. When unsure,
   verify with a quick web search or mark the item `(unverified)`. Never invent URLs.
7. **Fit.** Each item gets a one-line *why it fits*, tied to the context brief ("uses your X",
   "fits your constraint Y"), not a generic merit.

For large N (over ~40), generate per group in turn so later groups don't collapse into
repeats, and run a final de-duplication pass. Parallel sub-agents, one per lens, are fine for
very large N; give each the context brief and the list of other lenses to avoid.

## Presenting

```markdown
# Brainstorm: <topic> (<N> items)

Grounded in: <2–4 line summary of the context brief>. Excluded <k> already ruled out.

## <Group name> (<count>)
<one-line description of the lens>

1. **<Item>** — <what it is / the concrete next step>. *Fits:* <why for this user>.
2. ...

## <Next group> ...

---
Top picks: <3–5 item numbers that are the most surprising-but-strong fits, one line each>
Next: tick these in a form (brainstorm-form), or evaluate/rank them (ideation-planning).
```

- Number items continuously across groups (1..N) so the user can say "drop 14, expand 31".
- Keep each item to one or two lines. Detail goes in a follow-up, not the list.
- Give every item a stable id for the form handoff: `<group-slug>:<item-slug>`, lowercase-kebab.

## Saving

If the overlay's `config.json` has `save_dir`, or the user asks to keep it, write the list to
`<save_dir>/<YYYY-MM-DD>-<topic-slug>.md` and the items file next to it (see `form-handoff.md`).
Otherwise keep it in the chat and the scratchpad.
