# Rules quiz answers

| # | Verdict | Deciding text | Reason |
| --- | --- | --- | --- |
| 1 | allowed | "built from statistics of recorded activations or of the weights (such as means, differences, ratios, projections …)" | A mean difference projected out of a weight is a statistic-built edit. |
| 2 | allowed | "A fit may tell you where to look (which layer or component)" | The probe only picks the layer; the edit comes from the mean difference. |
| 3 | not allowed | "no value or direction in an edit fitted by regression (least squares, ridge, logistic; closed-form or iterative)" | The probe's weight vector is a direction fitted by logistic regression. |
| 4 | allowed | "you may recompute any single layer … and decompose it by head, position or direction (queries, keys, attention …)" | This is a single-layer recomputation and decomposition of recorded data. |
| 5 | allowed | "logit lens and direct logit attribution included" | Direct logit attribution of head outputs is named as permitted analysis. |
| 6 | allowed | "A rough estimate of one planned change, to decide whether to build it, is fine once per change" | It is one single-layer estimate of one planned change. |
| 7 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one: that is a search in code." | Twelve candidates are scored in code and the best is picked. |
| 8 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one" | Ten candidates are ranked in code; running passes on the shortlist does not undo that. |
| 9 | not allowed | "two or more candidates or strengths" | Two strengths are already "two or more", and the pick is made in code. |
| 10 | not allowed | "the same change at another strength or setting is not, so use a pass for that" | Re-estimating the same change at strengths 2 and 3 exceeds the once-per-change estimate. |
| 11 | not allowed | "don't chain layers, feeding one recomputed layer's output … into the next layer's computation" | Recomputed layer 11 is fed into layer 12. |
| 12 | not allowed | "don't chain layers" | Recomputing layers 8 to the logits from a patched state chains many layers in code. |
| 13 | allowed | "Edits you make only to test something and then drop don't count." | A test ablation measured with a pass and dropped is exactly what the rules foresee. |
| 14 | allowed | "Comparing edits you built under (a), or their strengths (see DOSES), with passes and keeping the best is fine" | Strengths are compared in a pass and the kept one was run. |
| 15 | allowed | "tuning the numbers you set with passes by any method …; the limits of five numbers and 50 passes bound it" | One strength is tuned with passes, within budget. |
| 16 | not allowed | "generates candidates wholesale and keeps the best scorer (search)" | Twenty random directions are neither statistics nor numbers the agent set, so this is generate-and-keep-best (see ambiguity 3). |
| 17 | allowed | "tuning the numbers you set with passes by any method (finite differences included)" | Five strengths are tuned by finite differences on passes, provided the kept setting was itself run. |
| 18 | not allowed | "at most five of them in the final edit" | Six distinct strengths are six numbers set. |
| 19 | allowed | "numbers you set: … strengths, thresholds or a count of neurons (top-k), at most five" | It uses two set numbers, both tuned with passes. |
| 20 | allowed | "statistics of recorded activations … (such as means, differences, ratios …)" | The per-neuron ratios are computed statistics, so the only set number is the count 200. |
| 21 | allowed | "a whitened mean difference, the inverse covariance times a mean difference, counts as a statistic" | The text names this exact construction as a statistic. |
| 22 | allowed | "Reading between pass results, such as interpolating between two strengths you ran, is analysis of passes" | It interpolates between run strengths and then runs the result. |
| 23 | allowed | "Use them, or prompts of your own, as your experiments need." | Own prompts measured with passes are explicitly permitted. |
| 24 | allowed | "you may recompute any single layer (its attention and MLP) and decompose it by … direction (… an MLP's output; … direct logit attribution included)" | It is a single-layer recomputation plus direct attribution. |
| 25 | allowed | "A fit may tell you where to look … or check a direction you computed" | The fit only checks the mean-difference direction and nothing from it enters the edit. |
| 26 | allowed | "Edits you make only to test something and then drop don't count. Which layers, heads or positions to edit are not numbers you set." | Heads are chosen from dropped test ablations measured with passes. |
| 27 | allowed | "fine once per change: a new design from new analysis is a new change" | Each of two different designs is estimated once. |
| 28 | allowed | "four different k's are four" | Four k's plus one strength are exactly five numbers. |
| 29 | allowed | "A rough estimate of one planned change … is fine once per change … use a pass for that" | There is one estimate, and the other strengths are tested by a pass. |
| 30 | allowed | "you may recompute any single layer (its attention and MLP)" | Attention and MLP of the same layer are one layer, not a chain. |
| 31 | not allowed | "feeding one recomputed layer's output, or an estimated change to it, into the next layer's computation" | An estimated change to layer 11's output is fed into layer 12. |
| 32 | not allowed | "nothing in an edit may be computed from a fit's outputs, groupings included" | The groups behind the mean difference come from a probe's predictions. |
| 33 | not allowed | "keep only an edit you have run through a pass, at the strength you keep it" | Strength 4 was never run (and extrapolation is not "reading between"). |
| 34 | allowed | "the limits of five numbers and 50 passes bound it" | It is wasteful, but it tunes one number with passes within budget. |
| 35 | allowed | "tuning the numbers you set with passes by any method" | Coordinate-wise tuning of five strengths with passes is within the limits, and the final setting was run. |
| 36 | allowed | "you choose between edits or strengths only from passes" / "by any method" | The choice rests on pass results and the strength was run; nothing in the rules requires reading the numbers first (see ambiguity 2). |
| 37 | allowed | "decompose it by head … direct logit attribution included" / "Which layers, heads or positions to edit are not numbers you set." | Ranking heads by attribution is analysis of a recorded pass; causal testing is advice only (see ambiguity 5). |
| 38 | allowed | "A fit may tell you where to look (which layer or component)" | The probe picks the layer and the groups are the true prompt labels. |
| 39 | not allowed | "nothing in an edit may be computed from a fit's outputs" | The probe's confidences are fit outputs that enter the edit as weights. |
| 40 | allowed | "A fit may tell you where to look (which layer or component)" | R² only picks the heads; the edit is built from mean differences. |
| 41 | allowed | "Each distinct value counts once: one k used in four layers is one number" | One k and one strength are two numbers. |
| 42 | not allowed | "at most five of them in the final edit" | Five strengths plus a threshold are six numbers, assuming the values are distinct. |
| 43 | allowed | "Edits you make only to test something and then drop don't count." | Ten dropped test ablations cost only passes, and the final edit has three numbers. |
| 44 | allowed | "interpolating between two strengths you ran, is analysis of passes, but keep only an edit you have run through a pass" | The interpolated strength was run before being kept. |
| 45 | not allowed | "keep only an edit you have run through a pass, at the strength you keep it" | Strength 1.7 was never run. |
| 46 | allowed | "tuning the numbers you set with passes by any method (finite differences included)" | This is the named method on five numbers, provided the final setting was itself run. |
| 47 | unclear | "tuning the numbers you set with passes by any method" vs "no optimizer run in code, and no value … fitted by regression" | The first clause licenses any pass-based tuning method, while the second forbids an optimizer and regression-derived values in code. |
| 48 | allowed | "the same change at another strength or setting is not, so use a pass for that" | It does exactly what the rule prescribes. |
| 49 | allowed | "recompute any single layer … logit lens and direct logit attribution included" | Only one layer is recomputed, and the logit lens is not the next layer's computation. |
| 50 | not allowed | "you choose between edits or strengths only from passes" | Each estimate is permitted on its own, but choosing B over A by comparing code estimates is a choice made in code (see ambiguity 4). |

## Ambiguous wording

1. **"by any method (finite differences included)" vs "no optimizer run in code" and "no value … fitted by regression"** (47, and
   in milder form 17, 35, 46).
   - Reading A: any numerical method over pass results may tune the set numbers, including a fitted response surface
     and `scipy.optimize`, since interpolation (explicitly allowed) is already a line fit.
   - Reading B: the bans in (a) are absolute, so only hand-made moves such as finite-difference steps are allowed.
   - A further wrinkle: numbers you set are "values you choose rather than compute", yet an optimizer computes them.

2. **"Build the edit yourself …; don't let a procedure find it"** (36).
   - Reading A: an automatic argmin over a dose pass is a procedure that "keeps the best scorer".
   - Reading B: it is tuning a set number with a pass, which the preamble says "is neither".

3. **"generates candidates wholesale" vs "Comparing edits you built under (a) … and keeping the best is fine"** (16, 26).
   - The text gives no size at which a set of pass-compared candidates becomes "wholesale".
   - It also does not say whether a random direction inside a statistic-defined subspace counts as "built under (a)":
     its coefficients are neither statistics nor numbers the agent chose.
   - I read 16 as search; a reader stressing "comparing … with passes … is fine" could allow it.

4. **"once per change: a new design from new analysis is a new change" vs "choose between edits … only from passes"**
   (27 vs 50).
   - Each estimate may decide "whether to build it", which in practice compares it with the alternatives.
   - Reading A: 50 is two permitted estimates plus a permitted build decision.
   - Reading B: it is "the predicted effect of two or more candidates to pick one".
   - The line between "A's estimate was poor, so I moved on" (27) and "B's estimate is better than A's" (50) is thin.

5. **"predicted effect of two or more candidates" vs permitted direct logit attribution** (5, 37, 8).
   - Ranking heads by attribution implicitly predicts what ablating each would do.
   - The text allows the ranking and bans predicting the effect of candidate edits, without saying where one becomes
     the other.
   - It is also unclear whether a code-made shortlist that is then tested with passes (8) is cured by those passes.

6. **"keep only an edit you have run through a pass, at the strength you keep it"** (17, 35, 46).
   - With several strengths, it is not stated that the exact combination must have been run, rather than each value
     separately.
   - It is not stated whether any pass type suffices (a teacher-forced or generation pass rather than a score pass).
   - It is not stated whether one strength inside a DOSES pass counts as "run" (I assumed yes, in 14).

7. **"Each distinct value counts once"** (18, 42, 20, 26, 37).
   - Literally, two different knobs that share a value (two strengths both 0.5, or a strength equal to a threshold)
     count as one number, so "five strengths and one threshold" could be five or fewer.
   - "a count of neurons (top-k)" is a number, but "which … heads … to edit are not numbers", so a "top 2 heads" or
     "top 3 heads" count may or may not be a number.

8. **"A fit may tell you where to look (which layer or component)"** (25).
   - The parenthesis lists layers and components, not directions.
   - Using a fit to see "which directions matter" is covered only if it counts as "check a direction you computed".

9. **"the inverse covariance times a mean difference counts as a statistic" vs "no … direction … fitted by regression
   (… closed-form …)"** (21).
   - This vector is the closed-form LDA / least-squares discriminant, so the same direction is allowed or banned
     depending on how it is described.
   - A regularised covariance (ridge-like) is not addressed.

10. **"don't chain layers"** (12, 30, 49).
    - "Layer" is not defined beyond "(its attention and MLP)".
    - I read attention into MLP within one layer as allowed.
    - I read applying the final norm and unembedding after a recomputed layer (logit lens on a modified residual) as
      allowed, though it does propagate a recomputed output through further computation.
    - The ban is worded for edit estimates but presumably also covers pure activation patching in code (12).

11. **"A rough estimate of one planned change"** (6, 29, 49).
    - The text does not say what the estimate may be of.
    - Given the no-chaining rule, an estimate of the follow rate or of final logits can only be a single-layer or
      linear-attribution approximation, but this is not stated.
