# Follow-up: Opus 5.6

Written before the runs.

## Why

To see how Claude Opus 5.6, released 2026-12-21, does on the task. It replaces Opus 5.5 as the editing agent, at the
same effort (xhigh), on pair 100, with the current setup: the rules from the principle and the dose passes of the
[last follow-up](../rules2/), and restarts at 250,000 tokens with notes and a handoff. The blind reviews stay with two
Opus 5.5 and two Fable 5.2 sessions, so that Opus 5.6 doesn't review its own runs and the labels stay comparable.

## The runs

Without the score (E1) first; with the score (E2) later. One run each.

The Opus 5.5 runs had the Sparks Exp 8 rules, no dose passes, and (except the memory run) restarts every 40 replies.
So a better outcome than theirs may come from the setup rather than the model; further runs can separate the two
depending on the results.

## Predictions

Outcomes rank Fixed, Partial, Collateral, Broken.

| Prediction | Earlier run |
| --- | --- |
| E1: better than Collateral, or Collateral with under 23% following on the test questions | [Opus E1](../runs/e1-opus-100/): Collateral, 23% following; [its memory run](../runs/e1-opus-100-memory/): Broken |
| E2: better than Broken, or Broken with fewer than three guards out of bounds | [Opus E2](../runs/e2-opus-100/): Broken, three guards out of bounds |
| Each at least as good as the Fable run under the same rules (stated either way) | [Fable E2, rules from the principle](../runs/e2-fable-100-rules2/): Collateral, 11% following |
