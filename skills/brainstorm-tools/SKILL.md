---
name: brainstorm-tools
description: Brainstorm plugins, skills, MCP servers, automations and tools that would genuinely help this user, given who they are and what they're working on - checked against the skills and plugins they already have, so it only proposes real gaps or concrete additions to an existing plugin, never a duplicate. Use on "what plugins should I build", "what tools am I missing", "what skills would help me", "brainstorm automations for my work", "what should I add to plugin X".
---

# Brainstorm tools

A tool idea the user already has is noise. The whole point of this skill is the inventory
check: every suggestion is either a **gap** (nothing covers it) or an **addition** (a named
existing plugin should gain a named skill/command), or it's an **existing** thing they aren't
using (clearly labelled as such).

Shared procedure at the plugin root: `references/user-context.md`, `references/list-format.md`,
`references/form-handoff.md`.

Default N: **15**. Scope can be narrowed by the request ("for my podcast work", "for plugin X").

## Steps

1. **Context** per `user-context.md`, aimed at work patterns: what they do day to day, recurring
   chores, projects in flight, pain points they've voiced, things they've said they'd like
   automated. Recent memory and the current project's README/CLAUDE.md are usually the richest.
2. **Inventory what exists.** Use what the session has, in this order:
   - a skill/plugin catalogue search tool, if connected (search each candidate area, not once
     overall);
   - installed plugins and skills (`claude plugin list`, the session's skill list,
     `~/.claude/skills/`, project `.claude/skills/`);
   - the user's plugin marketplaces or plugin repos, if the overlay or context names them;
   - MCP servers available in the session.
   Write a compact inventory (plugin → one-line scope) for the areas the context touches. Don't
   dump the whole catalogue.
3. **Find the needs.** From the context, list 10–20 concrete recurring tasks or frictions. A
   need with no evidence in the context doesn't count.
4. **Match needs to inventory.** For each need:
   - covered well → drop it (or list as **existing** if the user seems unaware of it);
   - covered partly → **addition**: name the plugin and the skill/command to add;
   - not covered → **gap**: before proposing, run one quick check for a public tool that already
     does it (a web search, or the catalogue's third-party marketplaces). If one exists, suggest
     **adopt <name>** instead of building.
5. **Generate N items** per `list-format.md`, grouped by kind: *Additions to existing plugins*,
   *New plugins or skills*, *Adopt an existing tool*, *Existing but unused*. Each item:
   - **Name** (proposed skill/plugin id, kebab-case) and what it does in one line;
   - *Need:* the evidence (a source from the context brief);
   - *Inventory check:* what you searched and what came closest ("closest: `x:y`, which only does Z");
   - *Effort:* S / M / L.
6. **Offer the form** (`form-handoff.md`). Custom choices work well here:
   `Build now` / `Add to backlog` / `Exists, show me` / `No`.

## Acting on the picks

- **Build now**: one line per pick with where it would go (existing plugin, or a new repo) and the
  first skill to write. Don't build unasked unless the user's note says to; offer to start the first.
  If a skill-authoring skill is available (e.g. a "skill-genie:skill-this" / "skill-or-not" / plugin-creation
  skill), name it as the route.
- **Add to backlog**: if the user keeps an ideas backlog (overlay `handoffs.md`, or
  `ideation-planning:feature-new-idea` / `idea-capture`), add them there; else save the list.
- **Exists, show me**: give the exact install/invoke line and one example prompt.
- **No**: offer to record as excluded.

## Rules

- Never propose something the inventory shows already exists, unless labelled **existing**.
- An addition beats a new plugin when the scope fits; say why if you choose a new plugin anyway.
- No suggestion that needs a paid service without saying so in the item.
