---
layout: single
title: "Deterministic Inference, Part 2: Does the Judge Verdict Survive?"
date: 2026-12-24
categories: [llm-infrastructure, inference, evaluation]
tags: [vllm, sglang, batch-invariance, determinism, llm-as-a-judge, evaluation, qwen, lambda-labs, h100, inference-architecture]
series: "LLM Inference from First Principles"
series_part: 10
toc: true
toc_label: "On this page"
toc_sticky: true
excerpt: >
  Part 1 showed that temperature zero doesn't actually guarantee the same
  answer twice, because the order a GPU adds numbers in shifts depending on
  how busy it is. vLLM's fix works, but it isn't free. This time I ask the
  question that actually matters: when those tiny math differences show up,
  does it ever change what an AI judge decides? Same model, two different
  inference engines, the fix on and off, and a separate judge grading the
  results side by side.
---

<!-- DIAGRAM 1 PROMPT (Gemini, house style): recap panel showing Part 1's
finding as a settled fact — a GPU chip icon with branching reduction-tree
lines converging to two different output tokens depending on batch size —
then an arrow-free transition into a second panel labeled "Part 2" showing
the same divergent outputs feeding into a judge/scale icon, asking whether
the judge's verdict changes. Black/dark-navy background, neon cyan for the
Part 1 recap panel, magenta for the Part 2 question panel, terminal-style
monospace labels, rounded glowing borders, small terminal-dot icon accents,
faint circuit-board texture, thin small-caps caption with horizontal rules. -->

[Part 1](/llm-infrastructure/inference/2026/12/05/what-is-deterministic-inference-really.html)
left off somewhere uncomfortable. I'd shown that `temperature=0` doesn't
mean reproducible, that a GPU's reduction order shifts depending on batch
size, and that vLLM's batch-invariant kernels fix it, measured, on real
hardware, at a real throughput cost.

What I didn't show is why anyone other than an infrastructure nerd should
care. So here's the actual stakes: a huge amount of how we evaluate LLMs
today runs on another LLM acting as judge, scoring or ranking outputs. If
the judge's own forward pass is running through the same kind of
batch-size-dependent kernels, and a growing pile of very recent papers say
it is, then the "reproducible" eval numbers teams report might be partly a
function of how busy the GPU happened to be, not the thing they're actually
measuring.

That's Part 2's question, stated plainly: **when inference-level
nondeterminism changes a model's output tokens, does it ever change what a
judge decides about which output is better?**

## Why this isn't a solved question

<!-- DIAGRAM 2 PROMPT (Gemini, house style): a small cluster of document/paper
icons labeled with short real paper titles or abbreviations (noise floor,
within-judge variance, temperature-zero-fails), all pointing with plain
lines (no arrow glyphs) toward a single large "?" icon in the center, framed
as "active, unresolved, 2026." Black/dark-navy background, amber glow for
the paper icons, cyan glow for the central question mark, terminal-style
monospace labels, rounded glowing borders, faint circuit-board texture,
thin small-caps caption with horizontal rules. -->

This isn't speculation. Several papers published in the last few months
independently found that pinning a judge model and setting its temperature
to zero does not guarantee a stable verdict, and they disagree with each
other about why: some point at batched floating-point arithmetic, some at
MoE routing, some at prompt position effects. What's missing from that
literature is the connective piece: an actual, reproducible demonstration
that ties the *mechanism* (the kernel-level reduction-order issue from Part
1) to a *concrete downstream consequence* (a judge changing its mind).

This also ties back to the other series running on this blog —
[What Is LLM-as-a-Judge, Really?](/llm-infrastructure/evaluation/2026/07/25/llm-as-a-judge-field-guide.html)
covered the state of the art in judge design and its known failure modes.
This post is the infrastructure-side companion: not "is the judge biased,"
but "is the judge even seeing a stable signal to begin with."

## The experiment

<!-- DIAGRAM 3 PROMPT (Gemini, house style): system/architecture diagram —
one GPU box in the center, two parallel labeled paths coming off it ("vLLM"
and "SGLang"), each path splitting into "default kernels" and "deterministic
kernels" sub-paths, all six endpoints (three per engine: wait, keep to the
actual 2x2 determinism split, batch size as a dial icon on each path)
feeding into a single "judge" icon at the bottom comparing against a fixed
"anchor response" icon off to the side. Black/dark-navy background, cyan
and magenta for the two engine paths, green glow on the judge icon, amber
dial icons for batch size, terminal-style monospace labels, rounded glowing
borders, faint circuit-board texture, thin small-caps caption with
horizontal rules. -->

Same shape as Part 1, same honesty rules: real hardware, real logs, no
invented numbers. One thing goes further than Part 1 did: every generation
cell and every judge call in this post was independently re-run as a
second trial and diffed bit-for-bit against the first, specifically to
rule out "this divergence is just GPU scheduling noise" as an explanation.
Exact versions, commands, and that validation are in
[REPRODUCE.md](https://github.com/kraghavan/gpu-labs/blob/main/judge-verdict-survival/REPRODUCE.md).

**Models.** Qwen3-8B as the target/generation model — it's a dense model,
and SGLang's deterministic mode currently only supports dense architectures
(MoE models like Qwen3-30B-A3B aren't supported yet), so this keeps both
engines on validated ground. Qwen3-14B as the judge, held at one completely
fixed configuration — vLLM, greedy decoding, batch size 1 — for every
single comparison in this experiment. The judge is deliberately never one
of the variables being tested.

**The three axes.** Engine (vLLM vs. SGLang) x determinism (default kernels
vs. deterministic/batch-invariant kernels) x batch size (1, 2, 4, 8, 16,
32) — 24 cells total per prompt, generating the target model's response
each time.

**Procedure, per prompt.** Generate a fixed anchor response once, under the
one condition Part 1 already proved is reproducible everywhere (vLLM,
batch size 1, default kernels). Then generate a second response under each
of the 24 cells. The judge compares anchor vs. cell-response, same fixed
judge prompt template every time, and states a preference.

**Prompts.** Four open-ended writing/reasoning prompts, chosen specifically
because any reasonable answer is plausible and judging quality is a real
judgment call — not factual-recall prompts where any correct answer just
ties. (Full prompt list is in the published scripts, linked below.)

**What counts as a flip.** The judge's preferred response changes between
cells that should be behaviorally identical — for example, across batch
sizes within the same engine-and-determinism setting, where nothing about
the *intended* behavior changed. One wrinkle added after reading the
position-bias literature cited above: every comparison was judged twice, in
both slot orders (anchor-as-A/cell-as-B, then swapped), because a judge
that just prefers whatever's in slot A would otherwise get recorded as
"the verdict flipped" when really nothing about the content mattered at
all. Spoiler: that turned out to matter a lot.

## The hardware wrinkle

Part 1 ran on a single rented A10. This one needs more: SGLang's
deterministic mode has two attention-backend paths, Triton and FlashAttention-3
(FA3). FA3 is a separate beta build compiled from source, and it's
Hopper-only — it does not run on Ampere (the A10's generation) at all. To
get SGLang's best-case deterministic path, not just the weaker Triton
fallback, this run needs an H100.

**Prediction, made before running anything:** I'd expect SGLang's
FA3-backed deterministic mode to match vLLM's batch-invariant kernels in
stability, since both are purpose-built to eliminate reduction-order
dependence. Whether that held is in the results below.

## Results

**The mechanism replicates on a second engine.** Under default kernels,
*every single prompt diverged at some batch size, on both engines* — 0 of
4 prompts were fully stable end to end on either vLLM-default or
SGLang-default. Under the deterministic settings, the result flips
completely: vLLM's `VLLM_BATCH_INVARIANT=1` and SGLang's
`--attention-backend fa3 --enable-deterministic-inference` both held
*every single prompt* bit-for-bit identical across all six batch sizes
(1, 2, 4, 8, 16, 32). The prediction above held: SGLang's FA3-backed
deterministic path matched vLLM's batch-invariant kernels exactly —
zero measurable gap, at least at this scale.

| Engine | Kernels | Prompts fully stable across batch 1-32 (of 4) |
|---|---|---|
| vLLM | default | 0 |
| vLLM | batch-invariant | 4 |
| SGLang | default | 0 |
| SGLang | FA3 + deterministic | 4 |

Where default kernels first broke stability, per prompt (batch size /
first-diverging token index):

| Prompt | vLLM default | SGLang default |
|---|---|---|
| cap-tradeoff | batch 8 (token 122) | batch 2 (token 61) |
| first-talk-advice | batch 16 (token 5) | batch 2 (token 5) |
| stale-cache | batch 16 (token 32) | batch 32 (token 32) |
| water-bottle | batch 8 (token 2) | batch 32 (token 2) |

**A baseline surprise: engines can disagree before batching even enters
the picture.** All of the above compares each engine against *itself*
across batch sizes. A separate question is whether different engines agree
with each other at batch size 1, where nothing should be jittering. For
`cap-tradeoff` and `water-bottle`, yes — vLLM-invariant, SGLang-default,
and SGLang-invariant all matched the vLLM-default anchor exactly at batch
1. For `first-talk-advice` and `stale-cache`, no — SGLang's default mode
disagreed with vLLM's default mode right from token 5 or 32, even at batch
size 1, with no batching involved at all. One case is worth flagging
specifically: SGLang's *deterministic* mode disagreed with vLLM's
*default* baseline on `stale-cache` (diverging at token 36) — determinism
guarantees you get the same answer every time you ask *that engine*; it
says nothing about agreeing with a different engine. This is the same
point the ["Silent Hyperparameter"](https://arxiv.org/pdf/2605.19537) paper
makes about treating the inference backend itself as an unreported
variable — worth repeating here because it shows up as real divergent
tokens, not just an abstract warning.

**Reproducibility, checked twice.** Every one of the 96 generation cells
(4 prompts × 2 engines × 2 determinism settings × 6 batch sizes) was
independently re-run and diffed token-for-token against the first run.
**0 of 96 mismatched.** The divergences above are a deterministic function
of engine, kernel setting, and batch size — not GPU scheduling noise from
a single unlucky run.

**Judge position bias was the bigger confound.** Across the full judge
pass (96 anchor-vs-cell pairs — 4 prompts x 24 cells each — every one
judged in both slot orders, 192 raw judge invocations total), **25 of 96
pairs (26%) flipped winner purely because the two responses swapped
slots**, not because of anything about their content — in every
one of those 25 cases, the judge picked whichever response was sitting in
slot A, full stop. That's a bigger effect on the raw "verdict changed"
count than anything this post's actual experiment was designed to measure,
and it's exactly the kind of thing the position-bias papers cited earlier
warned about. Running every comparison in both slot orders is what caught
it — a single-order judge pass would have reported a much noisier, more
dramatic-looking "flip rate" that was mostly measuring the judge's
seating preference.

**Does the verdict survive, once you control for that?** Filtering down
to the 71 position-consistent calls — the ones where the judge agreed with
itself regardless of slot order — a real pattern holds: for `cap-tradeoff`
and `first-talk-advice`, every single consistent verdict was a tie, even
on comparisons where the underlying tokens genuinely differed. For
`stale-cache` and `water-bottle`, the verdict changed from tie to
"anchor wins" at *exactly* the batch sizes where real token divergence
was measured above (vLLM-default batch 8 and SGLang-default batch 32 for
`water-bottle`; vLLM-default batch 16 and most of SGLang-default's range
for `stale-cache`, tracking that engine's early baseline disagreement).
Across all 71 position-consistent calls in this run, the judge never once
rated a kernel-diverged candidate as *better* than the untouched baseline
— only tied with it, or beaten by it. Small sample, one judge, stated
plainly: the verdict didn't survive uniformly, and where it broke, it
broke in one direction.

<figure style="max-width:900px;margin:2rem auto;text-align:center;">
  <img src="/assets/images/deterministic-inference/diagram4-judge-verdict-breakdown.png" alt="Judge verdict breakdown per prompt, out of 24 anchor-vs-cell comparisons each: cap-tradeoff 22 tie / 2 excluded; first-talk-advice 13 tie / 11 excluded; stale-cache 6 tie / 6 anchor-wins / 12 excluded; water-bottle 22 tie / 2 anchor-wins" style="width:100%;">
  <figcaption style="font-size:0.85rem;color:#888;margin-top:0.5rem;">Measured on Qwen3-14B judging Qwen3-8B completions, 1x NVIDIA H100, vLLM 0.35.0 and SGLang 1.0.1.</figcaption>
</figure>

## What broke

Same convention as Part 1 — things that went wrong are content, not
something to edit out.

1. **SGLang's DeepGEMM JIT path refused to load on this box.** First
   attempt to construct the SGLang Engine threw `RuntimeError: Assertion
   error ... NVCC version must be at least 12.9` — this box's `nvcc` is
   12.8.93. Fixed with `SGLANG_ENABLE_JIT_DEEPGEMM=0`, which sidesteps the
   JIT path entirely. Didn't investigate whether it costs throughput,
   since throughput wasn't this post's question.
2. **First SGLang generation came back as garbage.** The very first
   sanity check returned a raw continuation ("The first sentence should
   mention the product's material...") instead of an actual product
   description, because I'd fed the engine raw prompt text instead of
   running it through Qwen3's chat template. Instruct models need the
   template to follow instructions instead of just continuing the text —
   obvious in hindsight, caught before the real sweep ran.
3. **A relative-path bug cost one full generation sweep, twice.** Both
   `generate_candidates.py` and `judge.py` default their output directory
   to a path relative to the script's own location, assuming the script
   sits in a `scripts/` folder next to a sibling `logs/` folder (matching
   the repo layout). Copying them flat into the home directory on the
   rented box broke that assumption both times — the first vLLM sweep ran
   to completion and then crashed on `PermissionError` trying to write to
   `/logs`. No data was lost (the crash happened before anything was
   written), but it did cost a re-run. Fixed properly the second time by
   mirroring the actual repo layout (`~/scripts/` + `~/logs/`) on the box
   instead of patching around it with a one-off flag.
4. **A laptop going to sleep killed a live SSH session mid-generation.**
   An early SGLang sanity check was attached directly to a foreground SSH
   session; the laptop slept, the connection dropped, and the remote
   process died with it (confirmed via `ps aux` afterward — no trace of
   it). The model had already finished downloading, so nothing was lost
   but a few minutes, but every run after that point was launched with
   `nohup ... & disown`, detached from the SSH session, so a local sleep
   can't take down a remote job again.

## Honest limits of this run

- Four prompts, one judge model (Qwen3-14B), one generation model family
  (Qwen3-8B), one hardware SKU (H100 SXM5). This is a demonstration that
  the effect is real and reproducible on this stack, not a claim about
  judges or engines in general.
- The two engines' isolated install environments resolved *different*
  torch/CUDA builds under the hood (torch 2.14.0+cu130 for vLLM's venv,
  torch 2.15.0+cu132 for SGLang's), neither pinned deliberately. A
  cross-engine comparison here is really "vLLM on one dependency stack"
  vs. "SGLang on a slightly different one" — bundled together, not
  separable with this setup. Exact versions are in REPRODUCE.md.
- The judge's own forward pass was held at batch size 1 throughout,
  deliberately, so the judge itself never became a variable. That also
  means this post doesn't test whether *the judge's own* batch-size
  sensitivity (the thing the cited papers worry about for judges running
  in production, batched alongside other traffic) would add another layer
  on top of what's measured here. That's a natural next experiment, not
  this one.
- 96 judge calls is enough to find a real, reproducible position-bias
  effect and a real, reproducible content effect — it is not enough to
  put a precise number on either one as a general rate.

## Where this leads

The judge's own batch-size sensitivity, mentioned above, is the obvious
next step — same harness, but the *judge's* forward pass gets the batch-
composition treatment this post gave the generation model. If a judge
running in a busy production serving stack is itself subject to the same
reduction-order effects, the eval numbers teams report in papers and
dashboards could be partly an artifact of GPU load at scoring time. That's
a bigger claim than this post makes, and it deserves its own experiment
rather than a paragraph of speculation here.

## Scripts

The generation and judging scripts for this experiment are published at
[gpu-labs/judge-verdict-survival](https://github.com/kraghavan/gpu-labs/tree/main/judge-verdict-survival),
building directly on the
[deterministic-inference](https://github.com/kraghavan/gpu-labs/tree/main/deterministic-inference)
scripts from Part 1. Full environment, exact commands, and the
reproducibility validation are in that folder's `REPRODUCE.md`.
Suggestions for improving the harness are welcome.

---

*Experiments run on Lambda Cloud, 1x H100 (80GB SXM5), vLLM 0.35.0 and
SGLang 1.0.1, Qwen3-8B as the generation model and Qwen3-14B as the judge.
Scripts, exact commands, and the reproducibility validation are in
[gpu-labs/judge-verdict-survival](https://github.com/kraghavan/gpu-labs/tree/main/judge-verdict-survival).
Platform engineer with 11+ years in distributed systems going deep on LLM
serving infrastructure.*

*[GitHub](https://github.com/kraghavan) · [LinkedIn](https://linkedin.com/in/karthikaraghavan)*

---

### References

- [What Is Deterministic Inference, Really?](/llm-infrastructure/inference/2026/12/05/what-is-deterministic-inference-really.html) — Part 1 of this series.
- [What Is LLM-as-a-Judge, Really? A Field Guide to the State of the Art in 2026](/llm-infrastructure/evaluation/2026/07/25/llm-as-a-judge-field-guide.html)
- LMSYS / SGLang team, [Towards Deterministic Inference in SGLang and Reproducible RL Training](https://lmsys.org/blog/2025-09-22-sglang-deterministic/), September 22, 2025.
- [Pinned and Still Unstable: Within-Judge Verdict Variance and the Noise Floor of LLM-as-Judge Leaderboards](https://arxiv.org/pdf/2609.33044)
- [Vosti: Specifying, Implementing, and Verifying Deterministic LLM Inference](https://arxiv.org/pdf/2609.38981)
- [The Silent Hyperparameter: Quantifying the Impact of Inference Backends on LLM Reproducibility](https://arxiv.org/pdf/2605.19537)
- [Dissecting Non-Determinism in Large Language Models](https://iclr-blogposts.github.io/2026/blog/2026/dissecting-non-determinism/), ICLR 2026 blog track.
- vLLM documentation, *Batch Invariance* (beta; tracker issue #27433).
- SGLang documentation, [Deterministic Inference](https://docs.sglang.io/advanced_features/deterministic_inference.html).
