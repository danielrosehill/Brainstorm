# Brainstorm

Claude Code plugin for context-aware brainstorming. Ask for N ideas; the agent first looks up what
it knows about you (memory, notes, the files you point it to, such as a CV), then generates N
distinct, non-obvious, concrete items, grouped by angle, each with a one-line reason it fits *you*.
Then it can put the list in a local tick-box form so you mark which ones to pursue, and acts on
what you ticked.

Part of the [danielrosehill Claude Code marketplace](https://github.com/danielrosehill/Claude-Code-Plugins).

```
/plugin marketplace add danielrosehill/Claude-Code-Plugins
/plugin install brainstorm@danielrosehill
```

## Skills

| Skill | What it does | Default N |
|---|---|---|
| `brainstorm` | Any topic: context first, then N grouped ideas with why-it-fits, top picks, form offer | 20 |
| `brainstorm-form` | Any idea list into a tick-box form (Now/Soon/Later/Never, tick, Yes/No, 1-5, custom), read the answers back, act, next round | - |
| `brainstorm-tools` | Plugins, skills, MCP servers and automations you'd use, checked against what you already have: only gaps, additions to existing plugins, or existing tools you aren't using | 15 |
| `brainstorm-career` | From a CV: companies to approach, career transitions, job titles/roles; picks hand off to job-search tooling | 100 / 20 / 10 |

## Example prompts

- "Brainstorm 30 side projects I could finish in a weekend."
- "Give me 15 ideas for making our small flat feel bigger, and let me tick them in a form."
- "Brainstorm tools: what plugins am I missing for my podcast workflow?"
- "What should I add to my ideation plugin?"
- "Here's my CV (~/Documents/cv.pdf). Brainstorm 50 companies to approach and 10 job titles that fit."
- "Brainstorm career transitions from technical writing, 20 of them."
- "I've ticked them." (reads the form back and acts)

## Works with

- **[feedback](https://github.com/danielrosehill/Feedback)**: the tick-box form (local page, autosave,
  notes, rounds). Without it, the list falls back to a Markdown checklist you answer in chat.
- **[ideation-planning](https://github.com/danielrosehill/Claude-Ideation-Planning-Plugin)**: the next
  step. Brainstorm *generates*; ideation-planning *captures, evaluates, ranks, simulates and plans*.
- **[career](https://github.com/danielrosehill/Claude-Career-Plugin)**: deeper company research,
  role suggestions and pipeline tracking for career picks.

## Your own context (overlay)

Nothing personal ships in this repo. Point the plugin at your context in a user-data folder,
`$BRAINSTORM_HOME`, else `$CLAUDE_USER_DATA/brainstorm/`, else `~/.claude-user-data/brainstorm/`:

```
sources.md      # where your context lives: memory tool/namespaces, notes store, CV path
handoffs.md     # where picks go: your own job-search or backlog plugins/skills
config.json     # {"default_count": 20, "form_template": "priority", "save_dir": "...",
                #  "brainstorm-career": {"companies": 100, "transitions": 20, "roles": 10}}
exclusions.md   # ideas, companies, roles never to suggest again (with reason and date)
```

All optional. Without them the skills use whatever memory, notes and files the session has.
Details: [`references/user-context.md`](references/user-context.md).

## License

MIT
