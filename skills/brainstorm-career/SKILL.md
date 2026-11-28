---
name: brainstorm-career
description: Brainstorm career options from a CV or profile - companies to approach (default 100), career transitions (default 20) and job titles or roles that suit the person (default 10), each concrete, verified and with a why-it-fits line, counts adjustable, then a tick-box form to choose which to pursue and a handoff of the picks to the user's job-search tooling. Use on "brainstorm companies I could work for", "100 companies to approach", "what career changes could I make", "what job titles fit me", "brainstorm roles from my CV".
---

# Brainstorm career

Shared procedure at the plugin root: `references/user-context.md`, `references/list-format.md`,
`references/form-handoff.md`. This skill generates; deep research, outreach and tracking belong to
job-search tooling (see "Acting on the picks").

## Inputs

- **Profile**: a CV/resume/LinkedIn export the user names, else the path in the overlay
  `sources.md`, else ask for it once. Without a profile, only proceed if memory/context gives a
  clear picture, and say so.
- **Sections and counts** (defaults; override from the request or overlay `config.json`
  `brainstorm-career`):

  | Section | Default | Id prefix |
  |---|---|---|
  | Companies to approach | 100 | `company:` |
  | Career transitions | 20 | `transition:` |
  | Job titles / roles | 10 | `role:` |

  "Just companies" or "50 companies" runs only that section at that count.

## 1. Profile brief

Per `user-context.md`, plus from the CV: core skills, standout combinations, seniority, sectors
worked in, languages, location and time zone, work-mode constraints (remote, part-time,
relocation), what they say they want or don't want. Pull ruled-in/ruled-out companies and roles
from memory and `exclusions.md`. State the constraints that filter the lists (e.g. "remote, hires
abroad, UTC±3 overlap").

## 2. Roles first, then transitions, then companies

Roles and transitions shape which companies make sense, so generate in that order even though the
output lists companies first if the user asked mostly for companies.

**Job titles / roles.** Real titles on the market that fit the skill mix, weighted toward ones the
user isn't already targeting. Each: title, what the job is in one line, typical employer type,
which strengths it uses, the main gap, and **exists** (live postings seen) or **pitch** (a role
shape they'd propose, citing a real need). Check at least the top half against live postings with
a web search.

**Career transitions.** Moves from where they are now: adjacent (same skills, new sector),
step-up, sideways into a new function, hybrid (two strengths combined), independent (consulting,
product, teaching). Each: the move, the bridge (what carries over), the gap and the cheapest way to
test it in a month.

**Companies to approach.** Specific, real organisations. Use lenses (`list-format.md` step 2),
for example: direct fit for the top roles, companies whose product the user already uses or knows
deeply, companies with a visible problem their skills solve, smaller companies that hire
generalists, sectors from the transitions, organisations in their region or language, non-obvious
employers (NGOs, public bodies, research labs, agencies). Each company:

- name and one line on what they do;
- *Fits:* tied to the profile;
- *Signal:* why now, if known (a posting, funding, launch, public pain point), else omit;
- *Angle:* apply / pitch a role / pitch a service / network in;
- remote or location note if it matters to the constraints.

For 100 companies, work lens by lens (10–20 each), de-duplicate at the end, and spot-check that
names exist (a web search per uncertain one; mark `(unverified)` rather than guess). Don't fetch
every company; depth is the job-search tooling's job.

Never invent postings, people, salaries or URLs.

## 3. Present

One section per list, grouped by lens, numbered continuously within each section
(`list-format.md` layout). End with top picks per section.

## 4. Form

Offer the form (`form-handoff.md`). Default answers for career lists (custom `choices` in the
items file, no `--template`):

- companies: `Approach` (ok) / `Research first` (info) / `Maybe later` (warn) / `No` (neutral);
- transitions and roles: `Explore` (ok) / `Maybe` (warn) / `No` (neutral).

Use one form for all sections: one group per lens, group names prefixed with the section
("Companies: direct fit"), and a per-group `choices` override so company groups get the company
answers and role/transition groups get theirs.

## Acting on the picks

- **Hand off** the chosen companies and roles to the user's job-search tooling. Check the overlay
  `handoffs.md` first; it names the user's own plugin/skills (e.g. a private job-search plugin's
  company-research or role-discovery skills) and the format they take. Otherwise, if the public
  `career` plugin is available, its `suggest-companies`, `companies-like-x`, `research-company` /
  `brief-company-overview` and `suggest-roles` skills take over research; `career:log-role` /
  `career:track-application` record pipeline entries. Pass ids, names and the *Fits*/*Signal*
  lines so the next skill doesn't redo the reasoning.
- **Research first** companies: queue them for that research skill, top picks first.
- **Explore** transitions/roles: for each, a one-paragraph test plan (one conversation, one small
  project, one posting to read) and the skill gap to close; `career:skill-gap` if available.
- **No**: offer to record as ruled out (exclusions or memory) with the reason from the note.
