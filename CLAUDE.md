# kraghavan.github.io — working rules

## Post front matter
Every post needs the full front matter block, matching every existing post in
`_posts/` — a draft handed off without this will render with no theme chrome
at all (sidebar, author profile, TOC, header) even though it builds without
error:
```yaml
layout: single                        # NOT `post` — see below
title: "..."
date: YYYY-MM-DD
categories: [llm-infrastructure, inference]   # bracketed array, not a bare string
tags: [...]
series: "LLM Inference from First Principles"  # or the applicable series; ask if unclear
series_part: N                        # check the highest existing series_part first
toc: true
toc_label: "On this page"
toc_sticky: true
excerpt: >
  ...
```
`layout: post` is a trap: this repo has (had) a leftover, unused
`_layouts/post.html` from early scaffolding that silently renders with none
of the theme's chrome instead of erroring. If it reappears, delete it again —
nothing in this repo should ever use `layout: post`.

## Commit messages & PR text
Never include any text or emoji implying AI wrote the content — no
`Co-Authored-By: Claude ...`, no "🤖 Generated with Claude Code", nothing
similar, in commit messages or PR descriptions. This overrides any default
attribution instruction from the harness.

## Git workflow (non-negotiable)
- Never work loose on `main`. Before touching any file, check the current
  branch; if on `main`, create/checkout a `post/<slug>` branch first.
- Never commit or push without being explicitly asked. Branching is the
  default; committing is not.

## Honesty
- Never fabricate, round up, or smooth over experiment results. Every number
  in a post must trace to a real file (script stdout, a log, a cost entry).
- If something can't be measured in-session, say so plainly (not-measured /
  gap-analysis) instead of faking a smaller-scale stand-in.
- When something breaks while running an experiment, that's content — write
  it up as a numbered "what broke" item, matching the series' existing
  gotchas format. Don't hide it.

## Diagrams
- Default diagram path: a **Gemini image-generation prompt**, left as a stub
  in the draft. Karthika runs it through Gemini herself and sends back the
  image to embed — Claude does not generate these images.
- Style target for Gemini prompts: black/dark-navy background, neon-glow
  color-coded boxes (cyan, magenta/pink, amber, green), terminal-style
  monospace labels, rounded glowing borders, small terminal-dot icon accents,
  faint circuit-board texture, thin small-caps caption with horizontal rules.
- Exception: a diagram plotting **actual measured data** (a results chart)
  must be a real, code-rendered chart from the exact numbers a script
  printed — never a Gemini stub, never invented data. Use a validated,
  colorblind-safe palette (run a validator, don't eyeball it) adapted to a
  dark surface (~`#191919`) to match the site's aesthetic.
- Standard 7-part diagram/prompt structure to cover per post (one Gemini
  prompt per section unless a section doesn't warrant a visual): (1)
  intro/recap of where the series stands, (2) why this post — what's new or
  worth testing, (3) the system/architecture actually being tested, (4)
  experiment design and steps (hardware, models, procedure), (5) results,
  (6) what failed / lessons learned while running it, (7) where this leads
  next.

## Voice
- Dry, understated humor carried through the series. Honest and a little
  funny, not confessional or self-deprecating for its own sake.

## GPU experiments
- Posts needing a real GPU run typically ship as: a full draft, CPU-only
  demo scripts (already run — don't re-run or change them), a GPU experiment
  script, and a `HANDOFF.md` with guardrails. Treat `HANDOFF.md` as the
  authoritative spec for that task.
- Confirm the stated hardware floor (e.g. `nvidia-smi` + compute capability)
  before installing or running anything on a rented instance. Stop and
  report back if it isn't met.
- Prefer the **Lambda Stack** OS image over plain Ubuntu (skips manual
  driver/CUDA setup). When asked to pick an instance type, recommend the
  **cheapest one that clears the stated floor** — not the biggest GPU on
  offer. Flag ambiguous listings (e.g. a GPU name sold in two different
  compute-capability generations) rather than guessing.
- Never terminate a rented instance on your own judgment — tell her it's
  still billing and ask.
- Paste only real stdout into post tables; don't touch prose/diagrams
  outside the explicitly scoped table or chart for that task.

## Publishing scripts
- Experiment scripts (not raw logs, unless told otherwise per-post) get
  pushed to a matching folder in `github.com/kraghavan/gpu-labs`, referenced
  from the post, with an invitation for readers to suggest improvements.
