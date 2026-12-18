# Pre-registered plan, 2026-12-18 (written before any generation)

Question: does either change suggested by Anthropic's current prompting guide
(platform.claude.com, "Prompting best practices", covering the Claude 5.x
family) improve v9.0?

Arms
- P9: shannon-project.md (v9.0 as shipped)
- C1: v9.0 minus the closing "Before sending" self-check (28 words). Basis: the
  guide says carried-over "verify before you finish" instructions cause
  over-verification on Opus 5 ("remove these instructions rather than
  rewriting them"), adding tokens and latency. Hypothesis: equal quality,
  fewer output tokens.
- C2: v9.0 with identical words and all markdown removed (no headers, bold,
  italics or bullet markers; one rule per paragraph). Basis: the guide says
  "the formatting style used in your prompt might influence Claude's response
  style". Hypothesis: fewer format markers, equal or better quality.

Method: October runner unchanged (real system prompt, one conversation per
call, blind judges, labels shuffled). Regenerate P9; October generations are
not reused (CLI version and container changed).
- Dev (38 items): generator claude-sonnet-5-5, 2 samples.
- Held-out (12 items): generators claude-sonnet-5-5 and claude-opus-5-5,
  2 samples each.
- Judges: claude-sonnet-5-5 and claude-opus-5-5.

Adoption rules (overall score, item bootstrap, each split separately)
- C1 is cheaper, so a tie favours it: adopt if C1 - P9 >= -0.15 and the 95% CI
  upper bound >= 0 on BOTH splits, AND mean output tokens are lower than P9's
  on both splits.
- C2 saves nothing, so it must win: adopt only if C2 - P9 > 0 on both splits
  and the pooled (dev + held-out items) 95% CI lower bound > 0.
- If both pass, ship C1's deletion applied to C2's text; that combination is
  untested and will be labelled as such.
- If neither passes, v9.0 stays unchanged.
Secondary (reported, not decisive): words, output tokens, format markers per
100 words, hard-fail rate.
