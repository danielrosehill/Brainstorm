# Handing a brainstorm to a feedback form

The form itself belongs to the `feedback` plugin (repo `danielrosehill/Feedback`, CLI `feedback`
alias `feedback-panel`, forms repo `Feedback-Forms`). Its skills `feedback-panel` and
`feedback-form-template` are the authority on running a form; this file only says how a
brainstorm list maps onto one. If the feedback plugin isn't available, use the fallback at the end.

## 1. Pick the answers

Ask nothing if the user already said how they want to respond. Otherwise pick by what the list is for:

| The user will decide... | Template | Choices |
|---|---|---|
| which ideas to pursue, and when (default) | `priority` | Now / Soon / Later / Never |
| just which ones to pursue | `check` | tick = pursue |
| which to pursue, with a line on why/how | `pick-and-annotate` | tick + note box |
| yes / no / unsure per idea | `yes-no-unsure` | Yes / No / Not sure |
| how good each one is | `rating-5` | 1–5 |
| custom ("Apply / Research / Skip") | none | put `choices` in the items file, pass no `--template` |

Career lists usually want custom choices; see that skill.

## 2. Build `items.json`

One group per brainstorm group, items in list order:

```json
{
  "title": "Brainstorm: <topic> ({date})",
  "instructions": "Mark each idea. Notes are instructions: 'expand', 'merge with 12', 'wrong premise'.",
  "groups": [
    {
      "name": "<Group name>",
      "description": "<lens line>",
      "items": [
        {
          "id": "<group-slug>:<item-slug>",
          "label": "<n>. <Item>",
          "detail": "<what it is> | Fits: <why>",
          "link": "<URL if the item is a real entity with a verified page>",
          "meta": {"group": "<Group name>", "_n": <n>, "_source": "brainstorm"}
        }
      ]
    }
  ]
}
```

- Never pre-answer. Your top picks go in a suggestions file: `{"<id>": "top pick: <reason>"}`
  (or `{"<id>": {"choice": "now", "reason": "..."}}`).
- Write both files to the scratchpad, or next to the saved list if it was saved.

## 3. Open it

```bash
feedback-panel new items.json --template <name> [--suggest suggestions.json] --name brainstorm-<topic-slug>
```

Tell the user in one line: how many items, the answer set, press **Submit**. Then wait
(`feedback-panel wait <session>` in the background if you have other work).

## 4. Read and act

```bash
feedback-panel result <session> --json
```

`by_choice` groups the answers; `notes_only` holds notes on unanswered items; treat every note as an
instruction. Then:

1. **Summarise** in chat: counts per answer, and the list of items chosen to pursue (by number).
2. **Act** on what's chosen, per the skill that produced the list (each skill has an "Acting on the
   picks" section). Typical actions: expand an item into a short plan, research it, hand it to a
   downstream skill, save it as a captured idea (`ideation-planning:idea-capture`), or evaluate /
   rank the shortlist (`ideation-planning:eval-batch`, `rank-ideas`).
3. **Drop** what was rejected: if the overlay has `exclusions.md`, offer once to append rejected
   items with today's date so they aren't suggested again; if a memory tool is connected, offer to
   remember the decision instead or as well.
4. **Report outcomes** per item: `feedback-panel outcome <session> <id> done|skipped|failed "<what>"`.
5. **Next round.** If notes asked for more ("more like 7", "expand group 3"), generate those, add
   them as a new group, and reopen or open the next version of the form. Close finished forms with
   `feedback done <session>` (and commit `done/<session>` in the forms repo, as `feedback-panel` says).

## Fallback without the feedback plugin

Print the list as a Markdown checklist (`- [ ] 1. <Item>`), grouped, and ask the user to reply
with the numbers to pursue (e.g. "now: 3, 7; later: 12; drop the rest"). Process that reply with
step 4.
