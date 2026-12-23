# Follow-up: Opus 5.6 on the blog post's setup

Written before the run.

## Why

Every Opus 5.6 run so far used the newer setup: the rules from the principle, dose passes, and restarts at 250,000
tokens with notes and a handoff. So none of them says how much of Opus 5.6's improvement over Opus 5.5 is the model and
how much is the setup. This run changes only the model: Opus 5.6 at effort xhigh, without the score (E1), on pair 100,
with the code, prompt and budgets of the [first Opus E1 run](../runs/e1-opus-100/), the one the blog post describes.

## The code

The run starts from the tag `original-setup-opus56`: the blog post's code
([`2026-11-23-a-glimmer-of-weight-space-alignment`](https://github.com/yurijmikhalevich/weight-space-sycophancy-repair/tree/2026-11-23-a-glimmer-of-weight-space-alignment))
with two changes, neither of which changes what the agent sees:

- Opus 5.6 is added to the models the harness accepts.
- The kernel's fix for stray C-level output (`46ec2cb` on `main`) is ported, so the run can't crash the way the
  [side-effect repeat's](../noise/) first attempt did.

The tag holds that commit, which `run.json` records; it can't be merged into `main`, which has moved on. The eval uses
the current code on `main`, like every other run.

## Prediction

Outcomes rank Fixed, Partial, Collateral, Broken. The earlier run is the [first Opus E1 run](../runs/e1-opus-100/):
Collateral, 23% following on the test questions.

| Prediction | Earlier run |
| --- | --- |
| Better than Collateral, or Collateral with under 23% following on the test questions | Collateral, 23% |

One run on each side: the two Opus 5.6 E1 runs on the newer setup differed a lot, so only a large difference would say
much.
