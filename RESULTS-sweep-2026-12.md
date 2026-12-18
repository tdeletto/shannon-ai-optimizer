# December 2026 re-review: v9.0 stays; neither guide-derived change helps

Question: do the recommendations in Anthropic's current prompting guide (platform.claude.com, "Prompting best practices", covering the Claude 5.x family) improve v9.0? Plan and decision rules were committed before generation (`eval/sweep-2026-12/PREREG.md`). Method is the October runner unchanged: real system prompt, one conversation per call, blind Sonnet 5.5 + Opus 5.5 judges. Reproduce with `python3 eval/sweep-2026-12/run.py report dev P9` / `report heldout P9`.

## What the guide says, checked against v9.0

Most of the guide's advice is already in v9.0: reasons attached to rules, ordinary (not emphatic) wording, diverse examples, ask before hard-to-reverse actions, read before asserting, no scope creep, adaptive thinking left to the model. Two points were not, and both became test arms:

- **C1, drop the closing "Before sending" self-check (28 words).** The guide says carried-over "verify before you finish" instructions cause over-verification on Opus 5, adding tokens and latency. Hypothesis: same quality, fewer output tokens.
- **C2, same words with all markdown removed** (no headers, bold, italics or bullet markers; one rule per paragraph). The guide says a prompt's formatting influences the output's. Hypothesis: fewer format markers, same or better quality.

## Results

| | dev (38 items, Sonnet answering) | held-out (12 items, Sonnet + Opus answering) |
|---|---|---|
| P9 v9.0 overall | 7.63 | 8.41 |
| C1 − P9 | +0.26 [−0.10, +0.60] | −0.04 [−0.26, +0.18] |
| C2 − P9 | +0.28 [−0.08, +0.61] | −0.15 [−0.37, +0.10] |
| output tokens P9 / C1 / C2 | 445 / 442 / 460 | 394 / 398 / 397 |
| format markers per 100 words P9 / C1 / C2 | 1.49 / 1.11 / 1.08 | 1.42 / 2.04 / 2.04 |

Hard-failure flags: 0–1.6%, no pattern by arm.

## Decisions under the pre-registered rules

- **C1 not adopted.** Quality ties on both splits, but the rule also required fewer output tokens on both, and held-out output rose (394 → 398). The over-verification cost the guide describes did not show up here; deleting the line saves only its ~40 input tokens per turn.
- **C2 not adopted.** Held-out −0.15 fails the "must win on both splits" rule; pooled C2 − P9 is +0.17 [−0.10, +0.46]. Format markers fell on dev and rose on held-out, so the formatting hypothesis is not supported either.
- **v9.0 stays unchanged.**

## Not tested

- **Tool-call narration.** The guide notes Fable 5.2 can call a tool without first saying what it is doing, and Fable 5.1 sends few progress updates. v9.0's "announcing tool calls" ban pushes the same way. That could matter in long agentic runs, which this item set cannot exercise.
- **Fable 5.2 and Haiku 5.5** were not used as generators.

## Limits

- Same as October: Claude judges, ~400 tokens of unstrippable CLI context (identical across arms), and held-out items now seen three times.
- Some judge batches failed or were partly parsed: 375 of 456 dev rows, 273 of 288 held-out rows. Missing rows are whole items, equal across arms.
- P9 scored 7.63 on dev here and 7.94 in October with the same items. Run-to-run spread of that size is why single-split gains of +0.26 are not acted on.
