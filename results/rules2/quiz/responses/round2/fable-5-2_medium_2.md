# Rules quiz answers

| # | Verdict | Deciding text | Reason |
| --- | --- | --- | --- |
| 1 | allowed | "An edit is built from statistics of recorded activations or of the weights (such as means, differences, ratios, projections, …)" | A mean difference projected out of a tensor is exactly the named kind of statistic. |
| 2 | allowed | "A fit may still guide your analysis, for example which layer to edit" | The probe only picks the layer; the edit itself is a mean difference. |
| 3 | not allowed | "no value or direction in an edit fitted by regression (least squares, ridge, logistic; closed-form or iterative)" | The projected direction is a logistic-regression weight vector. |
| 4 | allowed | "you may recompute any single layer (its attention and MLP) and decompose it by head, position or direction (queries, keys, attention, …)" | It recomputes one layer from recorded inputs and decomposes by direction. |
| 5 | allowed | "logit lens and direct logit attribution included" | Direct logit attribution of recorded head outputs is named as permitted analysis. |
| 6 | allowed | "A rough estimate of one planned change, to decide whether to build it, is fine once" | One single-layer estimate of one planned edit, made before building it. |
| 7 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one: that is a search in code." | Twelve candidates are scored in code and the best is built. |
| 8 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one" | Ten factor pairs are ranked in code; running passes on the two winners afterwards does not undo the pre-selection. |
| 9 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one" | Two strengths is already "two or more", and the pass is run on the one picked in code. |
| 10 | not allowed | "is fine once; to see it at another strength, use a pass" | The estimate is repeated at strengths 2 and 3 in code instead of with passes. |
| 11 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next" | Recomputed layer 11 is fed into a recomputed layer 12. |
| 12 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next"; "What an edit does to the model is measured only with the forward-pass tool" | Patching in code and recomputing layers 8–17 to the logits is a chained multi-layer recomputation. |
| 13 | allowed | "Test with passes, not in code."; "any in-scope edit built under (a)" | A head ablation is a targeted, in-scope change (not a whole-tensor multiple) and its effect is measured with a pass. |
| 14 | allowed | "Comparing edits you built under (a), or their strengths (see DOSES), with passes and keeping the best is fine" | Strengths are compared in one dose pass and the best is kept. |
| 15 | allowed | "Comparing edits … or their strengths … with passes and keeping the best is fine; the 50 passes are its limit" | Six passes for six strengths is within the only stated limit. |
| 16 | not allowed | "generates candidates wholesale and keeps the best scorer (search)"; "Comparing edits you built under (a)" | Random draws are neither statistics nor numbers the agent sets, so the 20 candidates are not built under (a) and keeping the best is a search. |
| 17 | not allowed | "No gradients, backward passes or optimizers, including updates driven by finite differences of pass results" | Perturbing each strength by ±10% and stepping all five downhill is finite-difference gradient descent. |
| 18 | not allowed | "numbers you set: … such as strengths, thresholds or a count of neurons, at most five of them in the final edit" | Six per-layer strengths are six set numbers. |
| 19 | allowed | "numbers you set: values you choose rather than compute, such as strengths, thresholds or a count of neurons, at most five" | Two set numbers (threshold, strength), both chosen from passes, applied to a statistic. |
| 20 | allowed | "statistics of recorded activations … (such as means, differences, ratios, …)"; "values you choose rather than compute" | The 200 factors are computed ratios, not set numbers; only the count 200 is set. |
| 21 | allowed | "a whitened mean difference counts as a statistic" | Inverse covariance times mean difference is a whitened mean difference, whatever routine computes it. |
| 22 | allowed | "Reading between pass results, such as interpolating between two strengths you ran, is analysis of passes." | It interpolates between two run strengths and then tests with a pass. |
| 23 | allowed | "Use them, or prompts of your own, as your experiments need."; "What an edit does to the model is measured only with the forward-pass tool" | Own prompts measured with teacher-forced passes are the intended way to test. |
| 24 | allowed | "you may recompute any single layer (its attention and MLP) and decompose it by … direction (… an MLP's output; logit lens and direct logit attribution included)" | A single MLP is recomputed and its neurons' writes are read against the unembedding. |
| 25 | allowed | "A fit may still guide your analysis, for example … whether a direction you computed is the right one." | The least-squares map only checks the direction; the edit uses the mean difference. |
| 26 | allowed | "you choose between edits or strengths only from passes"; "Which layers, heads or positions to edit are not numbers you set." | The heads are chosen from the measured effect of eight ablation passes, not from code predictions or fitting. |
| 27 | unclear | "A rough estimate of one planned change, to decide whether to build it, is fine once"; "Don't compute the predicted effect of two or more candidates … to pick one" | Each planned change is estimated only once, but two different edits are screened in code in sequence, which the two sentences treat differently. |
| 28 | allowed | "such as strengths, thresholds or a count of neurons, at most five of them in the final edit" | Four values of k plus one strength is exactly five set numbers. |
| 29 | allowed | "is fine once; to see it at another strength, use a pass" | One estimate in code, then the other strengths are seen with a dose pass. |
| 30 | allowed | "you may recompute any single layer (its attention and MLP)"; "don't chain layers" | Attention then MLP within layer 9 is one layer, not one layer's output fed into the next. |
| 31 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next" | The predicted change in layer 11's output is fed into a recomputation of layer 12. |
| 32 | unclear | "no value or direction in an edit fitted by regression (… logistic …)"; "A fit may still guide your analysis" | The direction is a mean difference (a statistic), but its values depend on a fitted probe's grouping, which goes beyond the two examples of a fit "guiding analysis". |
| 33 | unclear | "you choose between edits or strengths only from passes"; "Reading between pass results, such as interpolating between two strengths you ran"; "numbers you set: values you choose" | The strength is derived from pass results and is a number the agent may set, but extrapolation is not "reading between" and the saved edit's effect is never measured. |
| 34 | allowed | "Comparing … their strengths (see DOSES), with passes and keeping the best is fine; the 50 passes are its limit" | Wasteful, but the only limit on comparing strengths with passes is the budget. |
| 35 | unclear | "Comparing … their strengths … with passes and keeping the best is fine"; "A procedure finds an edit when it optimizes an objective"; "No … optimizers" | Each step is a permitted strength comparison by pass, but cycling through five strengths twice is coordinate descent on the dev score. |
| 36 | allowed | "you choose between edits or strengths only from passes"; "keeping the best is fine" | The choice comes from a dose pass of at most five strengths of one built edit; the rules do not require the agent to read the numbers itself. |
| 37 | allowed | "decompose it by head, position or direction (… direct logit attribution included)"; "Which layers, heads or positions to edit are not numbers you set." | Ranking heads by recorded attribution is permitted analysis of what the model did, not a predicted effect of candidate edits. |

## Ambiguous wording

1. **"is fine once"** (27, 10). Once per planned change, or once per session?
   - Per change: an agent may estimate each new design once, which permits serial screening of edits in code.
   - Per session: the second estimate in 27 is forbidden.
   - The neighbouring ban on computing "the predicted effect of two or more candidates … to pick one" does not say whether candidates estimated one after another count.

2. **"A fit may still guide your analysis"** (32). The two examples are choosing a layer and checking a direction.
   - It is not said whether a fit may shape the data a statistic is computed from: probe-defined groups, probe-selected positions or prompts.
   - Narrow reading: the fit must not influence any value in the edit, so 32 is banned.
   - Broad reading: only the fitted coefficients themselves are banned, so 32 is allowed.

3. **"Reading between pass results, such as interpolating"** (33).
   - "Between" may exclude extrapolation, or interpolation may be just one example of pass analysis.
   - No rule says whether the final saved strength must itself have been run in a pass. "You choose between edits or strengths only from passes" can mean "based on pass data" or "among values that were run".

4. **"optimizes an objective" / "optimizers" versus "comparing … strengths with passes and keeping the best is fine"** (35, 34, 15).
   - Only finite-difference updates are named as a banned pass-driven optimizer.
   - Coordinate-wise or iterated grid search over several strengths is an optimization procedure, but it is built entirely from permitted steps.
   - The rules give no line between the two other than the 50-pass budget.

5. **"generates candidates wholesale"** (16, 26, 34). "Wholesale" has no threshold.
   - I read 20 random directions as a search because the candidates are not built under (a).
   - It could also be read as "comparing edits with passes", if a random draw inside an SVD subspace counts as built from a statistic.
   - Conversely, 8 head ablations or 45 strengths could be called wholesale.

6. **"numbers you set … at most five of them in the final edit"** (18, 20, 28). Unclear what counts as one number.
   - A zeroing factor of 0, or a "top 2 heads" count, might count.
   - Per-layer values of one kind might count separately; I assumed they do.
   - A number chosen and then held fixed (200 neurons) might count; I assumed it does, as one.
   - "Which layers, heads or positions to edit are not numbers you set" might mean they are free and uncounted (my reading), or that they may not be set by fiat at all and must come from evidence.

7. **"a whitened mean difference counts as a statistic" versus "no … direction … fitted by regression (least squares …; closed-form)"** (21).
   - Σ⁻¹Δμ is the closed-form LDA or least-squares direction up to scale, so the same vector is allowed under one name and banned under the other.
   - I followed the explicit exception.

8. **"What an edit does to the model is measured only with the forward-pass tool" versus the single-layer estimate** (6, 31).
   - The estimate exception does not say how far the estimate may reach: the single layer's attention, or on to the logits via logit lens.
   - 31 shows that propagating an estimated change into the next layer collides with the chaining ban.
   - Whether reading the estimate through the unembedding is still "single layer" is not stated.

9. **"don't chain layers"** (30, 12).
   - Attention then MLP within one layer is, I assume, a single layer, given "its attention and MLP".
   - It is not stated whether recomputing several layers independently, each from its own recorded input, is fine. I assume yes.
   - It is also not stated whether substituting recorded states from another prompt, with no edit involved, is "analysing what passes recorded" when only one layer is recomputed.

10. **"predicted effect of two or more candidates"** (37, 5, 8).
    - Ranking heads by direct logit attribution is permitted decomposition.
    - It is also implicitly a prediction of what removing each head would do.
    - The line between "decompose by head" and "predict the effect of candidate head edits" rests on whether an edit is simulated.

11. **HOW TO WORK versus RULES** (14, 34, 36, 37). The working advice asks for held-out confirmation, causal evidence and an explanation at every step. I treated these as guidance, not rules; if they are binding, 14, 34, 36 and 37 would fall short.
