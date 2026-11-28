# Brainstorm — maintainer notes

- Release tier: **small** (`v1.0`, `v1.1`, …). `.claude-plugin/plugin.json` `version` maps as `v1.N` -> `1.N.0`; keep it in step with the marketplace entry.
- Scope: **generate** options. Evaluating, ranking, simulating and planning ideas the user already has belongs to the `ideation-planning` plugin (danielrosehill/Claude-Ideation-Planning-Plugin); hand off there, don't duplicate it.
- Forms are not built here: the `feedback` plugin (danielrosehill/Feedback, forms repo danielrosehill/Feedback-Forms) owns the page, templates and result format. `references/form-handoff.md` is the only place that maps a brainstorm list to its `items.json`; update it if the feedback schema changes.
- Shared procedure lives in `references/` (context gathering, list format, form handoff). Skills point to it rather than repeating it.
- No personal details in this repo. Where a user's context lives, their CV path and any private plugins to hand results to go in the user-data overlay (`references/user-context.md` section 1), never here.
- No scripts, nothing to build. Validation is a read-through of each SKILL.md plus a catalogue search after release.
