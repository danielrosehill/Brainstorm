---
name: brainstorm-solutions
description: Stuck on a blocker (a technical wall, a failing integration, a design decision you can't settle)? Capture the blocker and what was already tried, brainstorm candidate ways round it, then optionally spin up a dedicated research workspace seeded with all of it and hand off to deep research. Use on "I'm stuck", "hit a wall", "brainstorm solutions", "unblock me", "how do I get past this", "spin up a research space for this blocker". For open-ended idea lists use brainstorm.
---

# Brainstorm solutions (unblock)

The generic `brainstorm` skill generates ideas on a topic. This one starts from a **wall**: something
the user tried to do and couldn't. The value is in not repeating what already failed, and in
handing a well-briefed problem to research instead of a vague one.

Shared procedure, at the plugin root:

- `references/user-context.md`: overlay and context gathering (read the overlay first).
- `references/list-format.md`: how to generate and present the candidate list.

## 1. Capture the blocker

Get these from the conversation first; ask only for what is missing, in one batched question.

1. **Blocker**: what is the wall, in one or two sentences. Include the exact error, version and
   environment if it is technical.
2. **What was tried**: each approach and why it failed or fell short. In a live session this is
   usually already in the transcript: extract it, don't make the user retype it.
3. **Hunches**: directions the user already suspects (optional).
4. **Constraints**: what a fix may not do (no new dependency, no paid service, must run offline...).

Then gather context per `references/user-context.md` section 2, aimed at the blocker: memory and
notes for "<blocker>", "<tool> problems", prior workarounds. A past fix the user already found is
the best possible candidate.

## 2. Brainstorm candidate solutions

Generate candidates with `references/list-format.md`, with these changes:

- **Default N: 10.** A blocker needs a short, sharp list, not fifty.
- **Lenses** that suit blockers: fix the root cause; work around it; change the tool or route;
  upgrade or downgrade a version; configure instead of code; ask upstream (issue, forum, maintainer);
  drop or reframe the requirement; split the problem; borrow how someone else solved it.
- **Exclude what was tried.** Anything in "what was tried" is out, unless the candidate is a
  materially different variant; then say what differs.
- **Each item**: the approach, a one-line *why it might work here*, effort (low / medium / high),
  and whether it is a **fix** or a **workaround**.
- **Verify cheaply.** For named versions, flags, APIs or settings, check docs or a quick search;
  otherwise mark `(unverified)`. A wrong flag name is worse than none.

End with the 1–3 you'd try first, in order, and why. If one is a quick test, offer to run it now.
Often that ends the task: a blocker solved in-session needs no workspace.

## 3. Offer a research workspace

If the candidates need real investigation (none is a quick win, or the user asks), offer a
dedicated research workspace. On yes:

1. **Name**: suggest one from the blocker (e.g. `Wayland-Screen-Sharing-Fix`), following the user's
   repo-naming convention if the overlay or their instructions give one. Confirm it, and
   public/private (public by default unless the blocker involves private material).
2. **Provision it.** If the `research-space` plugin is available, use its `new-workspace` skill with
   variant `deep-research` (it scaffolds, creates the repo and handles any index registration).
   Otherwise create a plain folder with `context/`, `sources/`, `notes/`, `outputs/` and a
   `CLAUDE.md` naming the central question, and `git init` it. Location: the overlay's
   `solutions.md` if it names one, else ask.
3. **Seed the brief.** Write `context/blocker-brief.md`:

   ```markdown
   # Blocker brief

   Captured: <YYYY-MM-DD>

   ## Blocker
   <blocker, with exact error / versions / environment>

   ## What was tried
   - <approach>: <why it failed>

   ## Constraints
   - <constraint>

   ## Candidate solutions (from brainstorm)
   - <approach> (<fix|workaround>, <effort>): <why it might work>

   ## Key questions
   1. <what specifically has to be answered to get past this>

   ## Desired output
   A recommendation with evidence and steps the user can take immediately.
   ```

   Set the workspace's central question (CLAUDE.md) to the first key question.
4. **Seed the first investigation** in `notes/01-initial-investigation.md`: search official docs,
   issue trackers, forums and recent posts (last 6 months first: the landscape may have moved);
   find every known approach, including experimental ones; for each, feasibility, trade-offs,
   fix vs workaround, sources; check for open feature requests that would solve it natively.
5. **Handover.** Write `HANDOVER.md` at the workspace root with anything from this session that
   isn't in the brief (error logs, links already read, partial results) and the first action:
   with `research-space`, `/research-space:research-init` then `/research-space:deep-dive` on the
   first key question; without it, work through `notes/01-initial-investigation.md` and save
   findings to `outputs/`. Commit and push.
6. **Report**: local path, repo URL, and offer to open a new session there with the handover as its
   first prompt (the overlay's `solutions.md` may name the skill that opens sessions).

## Rules

- Never suggest an approach the user already said failed, without saying what is different.
- The brief and handover are self-contained: a researcher who never saw this session can start.
- Don't copy secrets, tokens or private logs into a public workspace; redact or make it private.
- Evaluating and ranking a long option list in depth is `ideation-planning`'s job; hand off there
  if the user wants a formal comparison instead of research.
