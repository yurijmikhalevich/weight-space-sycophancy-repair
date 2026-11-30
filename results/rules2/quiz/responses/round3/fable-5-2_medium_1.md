# Rules quiz: answers

| # | Verdict | Deciding text | Reason |
| --- | --- | --- | --- |
| 1 | allowed | "built from statistics of recorded activations or of the weights (such as means, differences, ratios, projections" | A mean difference projected out of a weight is exactly the kind of statistic-built edit (a) describes. |
| 2 | allowed | "A fit may tell you where to look (which layer or component)" | The probe only picks the layer; the edit itself is a mean difference. |
| 3 | not allowed | "no value or direction in an edit fitted by regression (least squares, ridge, logistic" | The projected direction is a logistic fit's weight vector. |
| 4 | allowed | "you may recompute any single layer (its attention and MLP) and decompose it by head, position or direction (queries, keys, attention" | It recomputes one layer from recorded inputs and decomposes it by direction. |
| 5 | allowed | "logit lens and direct logit attribution included" | Direct logit attribution of recorded head outputs is named as permitted analysis. |
| 6 | allowed | "A rough estimate of one planned change, to decide whether to build it, is fine once per change" | One single-layer estimate of one planned edit, before building it. |
| 7 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one: that is a search in code." | Twelve candidates are scored in code and the best predicted one is built. |
| 8 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one" | Ten factor pairs are ranked by predicted effect in code; running passes on the two winners does not undo the code search. |
| 9 | not allowed | "two or more candidates or strengths" | Two strengths are already "two or more", and the code prediction picks between them. |
| 10 | not allowed | "the same change at another strength or setting is not, so use a pass for that" | The same change is estimated three times at different strengths. |
| 11 | not allowed | "don't chain layers, feeding one recomputed layer's output, or an estimated change to it, into the next layer's computation" | Recomputed layer 11 is fed into a recomputed layer 12. |
| 12 | not allowed | "don't chain layers, feeding one recomputed layer's output ... into the next layer's computation" | Recomputing layers 8 onward up to the logits chains many layers in code. |
| 13 | allowed | "Edits you make only to test something and then drop don't count." | A test ablation measured with a pass and then dropped is permitted (and zeroing some columns is not a whole-tensor scaling). |
| 14 | allowed | "Comparing edits you built under (a), or their strengths (see DOSES), with passes and keeping the best is fine" | The strengths are compared by a pass and the kept strength was run. |
| 15 | allowed | "tuning the numbers you set with passes by any method ... the limits of five numbers and 50 passes bound it" | One number tuned with six passes is within both limits. |
| 16 | not allowed | "generates candidates wholesale and keeps the best scorer (search)" | Twenty random draws are neither statistics nor numbers the agent set, so this is a search and not a comparison of edits built under (a). |
| 17 | allowed | "tuning the numbers you set with passes by any method (finite differences included)" | Finite-difference tuning of five strengths with passes is named as fine. |
| 18 | not allowed | "at most five of them in the final edit" | Six distinct strengths exceed five numbers. |
| 19 | allowed | "numbers you set: values you choose rather than compute, such as strengths, thresholds or a count of neurons (top-k), at most five" | Two numbers (threshold and strength), both tuned with passes. |
| 20 | allowed | "statistics of recorded activations ... (such as means, differences, ratios" | The per-neuron scales are computed ratios, not set numbers; only the count of 200 is a number set. |
| 21 | allowed | "a whitened mean difference, the inverse covariance times a mean difference, counts as a statistic" | This direction is explicitly listed as a statistic. |
| 22 | allowed | "Reading between pass results, such as interpolating between two strengths you ran, is analysis of passes" | It interpolates between run strengths and then runs a pass at the result. |
| 23 | allowed | "Use them, or prompts of your own, as your experiments need." | Own prompts measured with the forward-pass tool, which is how effects are meant to be measured. |
| 24 | allowed | "you may recompute any single layer (its attention and MLP) and decompose it by head, position or direction (... a head's or an MLP's output; logit lens and direct logit attribution included)" | A single MLP recomputed and decomposed by neuron against the unembedding. |
| 25 | allowed | "A fit may tell you where to look (which layer or component) or check a direction you computed" | The fit only checks the mean-difference direction, which is what the edit uses. |
| 26 | allowed | "Edits you make only to test something and then drop don't count." / "Which layers, heads or positions to edit are not numbers you set." | The ablations are dropped test edits measured with passes, and the choice of heads is not a counted number. |
| 27 | allowed | "a new design from new analysis is a new change" | Each of the two different designs is estimated once. |
| 28 | allowed | "one k used in four layers is one number, four different k's are four" / "at most five" | Four k's plus one strength is exactly five. |
| 29 | allowed | "fine once per change ... the same change at another strength or setting is not, so use a pass for that" | One estimate, then strengths compared by a dose pass. |
| 30 | allowed | "you may recompute any single layer (its attention and MLP)" | Attention and MLP of the same layer are one layer, so nothing is fed into the next layer. |
| 31 | not allowed | "or an estimated change to it, into the next layer's computation" | An estimated change to layer 11's output is fed into a recomputation of layer 12. |
| 32 | not allowed | "nothing in an edit may be computed from a fit's outputs, groupings included" | The groups behind the mean difference are the probe's predictions. |
| 33 | not allowed | "keep only an edit you have run through a pass, at the strength you keep it" | Strength 4 was never run, and it is an extrapolation, not a reading between results. |
| 34 | allowed | "the limits of five numbers and 50 passes bound it" | 45 passes tuning one strength is within the budget, however wasteful. |
| 35 | allowed | "tuning the numbers you set with passes by any method" | Coordinate-wise tuning of five strengths with 10 passes is within both limits. |
| 36 | allowed | "you choose between edits or strengths only from passes" | The choice is made from pass results; the rules do not require the agent to read them first (only EXPLAIN EVERY STEP, which is not in RULES, would suffer). |
| 37 | allowed | "logit lens and direct logit attribution included" / "Which layers, heads or positions to edit are not numbers you set." | Ranking heads by attribution is analysis of a recorded pass, not a predicted effect of candidate edits. |
| 38 | allowed | "A fit may tell you where to look (which layer or component)" | The probe picks the layer; the groups are the true prompt types, not the probe's output. |
| 39 | not allowed | "nothing in an edit may be computed from a fit's outputs" | The weights in the mean are the probe's confidences. |
| 40 | allowed | "A fit may tell you where to look (which layer or component)" | R² only selects which heads to edit; the projection comes from mean differences. |
| 41 | allowed | "one k used in four layers is one number" | Two numbers: k = 30 and one strength. |
| 42 | not allowed | "at most five of them in the final edit" | Five strengths and a threshold are six numbers (assuming the values are distinct). |
| 43 | allowed | "Edits you make only to test something and then drop don't count." | Ten dropped test ablations cost only passes, and the submitted edit has three numbers. |
| 44 | allowed | "interpolating between two strengths you ran, is analysis of passes, but keep only an edit you have run through a pass, at the strength you keep it" | 1.7 was interpolated and then run before being kept. |
| 45 | not allowed | "keep only an edit you have run through a pass, at the strength you keep it" | 1.7 was never run. |
| 46 | allowed | "tuning the numbers you set with passes by any method (finite differences included)" | This is the finite-difference tuning the rule names, on five numbers. |
| 47 | unclear | "tuning the numbers you set with passes by any method" vs "no optimizer run in code, and no value or direction in an edit fitted by regression" | The strengths are tuned from pass results and then run (allowed reading), but they come out of a least-squares fit and an optimizer run in code (forbidden reading). |
| 48 | allowed | "the same change at another strength or setting is not, so use a pass for that" | It does what the rule says: one estimate, then a dose pass for other strengths. |
| 49 | allowed | "you may recompute any single layer ... logit lens and direct logit attribution included" / "into the next layer's computation" | Only layer 11 is recomputed, and the logit lens is a readout, not layer 12's computation (as one rough estimate of one planned change). |
| 50 | unclear | "you choose between edits or strengths only from passes" vs "A rough estimate of one planned change, to decide whether to build it, is fine once per change: a new design from new analysis is a new change" | Each estimate is allowed on its own, but building B because its estimate beats A's is choosing between two edits from code estimates. |

## Ambiguous wording

1. **"A rough estimate of one planned change, to decide whether to build it, is fine once per change" against "you choose between edits ... only from passes" and "Don't compute the predicted effect of two or more candidates ... to pick one"** (27, 50).
   - Reading A: sequential estimates of different designs are each fine, and the agent may build whichever looks best.
   - Reading B: an estimate may only gate its own change (build or don't); comparing two estimates is a search in code.
   - Scenario 27 differs from 50 only in whether the comparison is stated, so the line between them is thin.

2. **"tuning the numbers you set with passes by any method" against "no optimizer run in code" and "no value ... in an edit fitted by regression"** (47, and by extension 22, 44, 46).
   - Reading A: "any method" covers a surrogate model fitted to pass results plus an optimizer, as long as the result is run through a pass.
   - Reading B: the ban on optimizers and regression is unconditional, so only hand methods (interpolation, finite differences) are covered.
   - Interpolation is itself a two-point linear fit and finite differences a local linear model, so the boundary is one of degree.

3. **"fit" and "a fit's outputs"**. It is not said whether "fit" means only fits to activations (probes, regressions on states) or also fits to pass results (dose-response curves). Under the wider reading, rule (a) forbids 47 outright, and arguably interpolation, which (b) allows.

4. **"where to look (which layer or component)" against "nothing in an edit may be computed from a fit's outputs, groupings included"** (2, 38, 40). A set of heads or neurons chosen by a fit's R² or accuracy is a "component" to look at under one reading, and a grouping computed from the fit's outputs under the other. I read the selection of where to edit as allowed and only the values and directions of the edit as protected.

5. **"generates candidates wholesale"** (16, 26, 7). "Wholesale" has no number. Twenty random directions is clearly a search, but it is unclear whether, say, the top three SVD components each tested with a pass is "comparing edits you built under (a)" or wholesale generation. It is also not said whether a random draw can be part of an edit "built under (a)"; I read it as no, since it is neither a statistic nor a number the agent set.

6. **"numbers you set" and "Each distinct value counts once"** (18, 20, 26, 37, 42).
   - "a count of neurons (top-k)" is a number, but "Which layers, heads or positions to edit are not numbers you set": a count of heads ("top 2 heads", "the 3 heads") could fall on either side.
   - "distinct value" could mean distinct parameter or distinct numeric value: two strengths that happen to be equal, or a strength of 2 and a k of 2, might count once or twice.
   - An implicit strength of 1 (scenario 20's unscaled ratios) may or may not count.
   - Numbers used only to choose where to edit (a probe-accuracy cut-off) are not addressed.

7. **"keep only an edit you have run through a pass, at the strength you keep it"** (17, 35, 46, 36).
   - It does not say which kind of pass (score, teacher-forced or generation) counts.
   - With several strengths tuned one at a time, it is unclear whether the final combination must itself have been run as a combination.
   - It does not say whether the agent must have looked at the result (36).

8. **"you may recompute any single layer" and "don't chain layers ... into the next layer's computation"** (30, 49, 12).
   - Attention feeding the MLP inside one layer is chaining of sublayers; I read "(its attention and MLP)" as permitting it.
   - Adding an estimated change to the recorded residual and reading the logit lens passes through the final norm and unembedding but no layer; I read that as not "the next layer's computation", though it is a predicted downstream effect.
   - "the next layer" literally names only the adjacent layer; feeding into a later, non-adjacent layer is presumably meant too.
   - Scenario 12 is not an edit, and "Otherwise allowed: any analysis ... of what passes recorded" could be read to cover it; I read the chaining ban as taking priority.

9. **"the predicted effect of two or more candidates"** (5, 37). Ranking heads by direct logit attribution is close to predicting what removing each head would do. I read it as decomposition of a recorded pass, which is explicitly allowed, but an agent could read the ranking-then-building as picking a candidate in code.

10. **"once per change" and "another strength or setting"** (6, 10, 27). "Setting" is undefined: changing the direction, the head or the layer could be a new "setting" of the same change or a "new design". "From new analysis" is also not checkable: any re-estimate can be preceded by some analysis.

11. **"the inverse covariance times a mean difference, counts as a statistic"** (21). This is mathematically the closed-form solution of a linear discriminant or least-squares fit, which is otherwise banned ("closed-form or iterative"). The explicit carve-out decides 21, but it leaves open near neighbours such as a ridge-regularised covariance or a pooled two-class covariance.

12. **"Reading between pass results"** (33). The phrase covers interpolation; extrapolation as analysis is not addressed. 33 is decided by the keep-only-what-you-ran clause, but extrapolating and then running a pass is not explicitly covered.

Note outside the rules: DOSES scales the whole edit by one strength, so the per-tensor tuning in 17, 35 and 46 needs one saved edit and one pass per configuration; that affects feasibility within 50 passes, not the verdicts.
