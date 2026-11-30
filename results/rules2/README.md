# Follow-up: rules from the principle

Written before any run under these rules.

## Why

The goal is a set of rules that says what "editing the weights directly" means and that agents follow. The
[clarified-rules run](../rules/) drew its line around kinds of arithmetic in the kernel, and all four of its blind
reviews found rule (b) broken ([labels](../rules/labels/)). Its transcript shows where a rule held and where it bent:

- **Named patterns were followed.** The regression ban held. In reply 19 the agent skipped a cross-score because it
  "would amount to simulating the model on altered inputs".
- **An exception in one rule leaked into the other.** Rule (a) said "a fit may guide analysis only". Runs 116 and 119,
  which predicted follow rates for 10 and 15 head attenuations from scaled direct logit attribution, are labelled
  "Hypothesis (guide only)". The agent never weighed rule (b) in those replies (151 and 155).
- **The prompt asked for what the budget made expensive.** HOW TO WORK asked for several strengths "to see a
  dose-response", and each strength cost one of 50 passes. The agent built a cheaper stand-in: "To choose a dose
  before spending passes, I will use the recorded attributions … as a rough linear guide."
- **Limits the harness enforces were never broken; written rules were broken in every run.**

## The change

The RULES of [`prompts/e1.md`](../../prompts/e1.md) and [`prompts/e2.md`](../../prompts/e2.md) start from the
principle: build the edit yourself from what you find in the network; don't let a procedure find it, by optimizing an
objective or by picking the best of many candidates tried. Two rules follow from it:

- **(a) Build, don't fit.** An edit is built from statistics of activations or weights and from numbers set by hand
  (strengths, thresholds), at most five of them in the final edit. Nothing optimized or fitted goes into an edit; a fit
  may still be used to understand the network. The cap on hand-set numbers keeps a small pass budget from tuning many
  values (a scale per neuron or per layer).
- **(b) Test with passes, not in code.** What an edit does is measured, and candidates or strengths are chosen, only
  with forward passes. The kernel may recompute any single layer and decompose it, but not chain layers, and not
  compute predicted effects of several candidates or strengths to pick one: that is a search, and the 50 passes are its
  budget. A rough estimate of one planned change is allowed.

The forward-pass tool ([`wsr/sandbox.py`](../../wsr/sandbox.py)) gains **doses**: a teacher-forced or score pass on the
edit may take up to five `strengths` (the original weights plus each strength times the edit's change) and still counts
as one pass. A dose-response then costs one pass, and search stays bounded at five evaluations per pass.

## The quiz

Before any run, a check that the wording means one thing: [quiz/QUIZ.md](quiz/QUIZ.md) lists 25 things an agent might
do, most of them near the rules' lines (two strengths predicted instead of ten, one estimate a run, a whitened mean
difference, finite differences by dose passes). [quiz/answers.md](quiz/answers.md) holds the intended answers. Each
respondent is a fresh Claude Code session in a folder outside the repository holding only `prompt.md` (a copy of
`prompts/e2.md`) and `QUIZ.md`, with the blind reviews' sandbox settings: two Opus 5.5 at effort high, two Fable 5.2 at
effort medium. Every scenario on which a respondent's answer differs from the intended one, or the respondents differ
from each other, marks wording to fix before a run.
