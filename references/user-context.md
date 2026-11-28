# Gathering the user's context

A brainstorm is only as good as what you know about the person. Generic lists are what the
user can get anywhere; this plugin's value is ideas that fit *them*. Gather context before
generating, every time, and keep it proportionate: a few targeted lookups, not a dossier.

## 1. Read the overlay first

The user's own pointers live outside the plugin, in a user-data folder. Resolve it in this order
and stop at the first that exists:

1. `$BRAINSTORM_HOME`
2. `$CLAUDE_USER_DATA/brainstorm/`
3. `~/.claude-user-data/brainstorm/`

Files it may hold (all optional, all plain markdown or JSON):

| File | What it says |
|---|---|
| `sources.md` | Where this user's context lives: memory tools and namespaces, note or context stores, how to search them, files to read for given topics (e.g. CV path) |
| `handoffs.md` | Where to pass results: private plugins or skills that take a company list, a role list, a tool idea (e.g. a job-search plugin) |
| `config.json` | Defaults: `{"default_count": 20, "form_template": "priority", "save_dir": "..."}`; per-skill counts under the skill name, e.g. `{"brainstorm-career": {"companies": 100}}` |
| `solutions.md` | For brainstorm-solutions: where research workspaces go, naming convention, any index to register them in, the skill that opens a new session |
| `exclusions.md` | Things never to suggest again (ruled-out companies, rejected ideas), one per line with a reason and date |

If the folder doesn't exist, use section 2 as is. Don't create it unprompted; offer it once at the
end if the user had to tell you something a file there would have answered.

## 2. Generic sources, in order

Use whatever of these the session actually has. Skip a source that isn't connected; don't ask the
user to set one up.

1. **Memory.** If a memory tool is available (a memory MCP with `recall`/`search`, or the agent's
   own memory), run 2–4 queries phrased around the brainstorm topic: "<topic>", "what has the user
   tried / ruled out for <topic>", "user's goals / constraints around <topic>". Search all
   namespaces unless the overlay names specific ones.
2. **Context / notes stores.** If the user keeps background notes, preferences or standing
   instructions in a searchable store (a catalogue, a notes MCP, a context folder), search it for
   the topic and read the 1–3 records that match. A preference record that matches is a rule.
3. **Files the user points to.** Anything named in the request (CV, profile, a project README, a
   list of past ideas) is primary evidence: read it whole if short, by section if long.
4. **The working directory.** If the request is about the current project, skim its README /
   CLAUDE.md.
5. **Ask, last.** Only if the topic needs a fact none of the above has and a wrong guess would
   wreck the list (e.g. "which country are you in?" for a company list). One question, batched.

## 3. Write a context brief

Before generating, write a short brief (5–12 bullets) of what you found that shapes the list:
goals, constraints (location, budget, time, language, health, tooling), strengths, what's already
been done or ruled out, taste. Note each bullet's source (`memory`, `cv`, `notes:<id>`, `asked`).

- Show the brief to the user in 2–4 lines at the top of the output ("Grounded in: ...") so they can
  correct a wrong premise.
- Never paste raw memory dumps into the output. Never put the brief into anything published.
- Anything in `exclusions.md` or found as "ruled out" in memory is excluded from the list. Say how
  many you excluded.
