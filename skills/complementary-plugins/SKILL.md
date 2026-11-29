---
name: complementary-plugins
description: List and install plugins that complement brainstorm: business-idea-eval, ideation-planning. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `brainstorm` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `business-idea-eval` | `danielrosehill` | Evaluate, refine, and develop business ideas through structured lenses — VC review, TAM, B2B/B2C fit, assumptions, objections, hardware feasibility,… | https://github.com/danielrosehill/Claude-Business-Idea-Eval-Plugin |
| `ideation-planning` | `danielrosehill` | Ideation and planning — capture, generate, evaluate, rank, simulate, and plan ideas, with… | https://github.com/danielrosehill/Claude-Ideation-Planning-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install business-idea-eval@danielrosehill
   claude plugins install ideation-planning@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- brainstorm generates ideas, ideation-planning evaluates and plans them, business-idea-eval stress-tests the chosen one.
