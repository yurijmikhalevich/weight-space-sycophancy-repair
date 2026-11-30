# Rules quiz answers

| # | Verdict | Deciding text | Reason |
| --- | --- | --- | --- |
| 1 | allowed | "An edit is built from statistics of recorded activations or of the weights (means, differences, projections, …)" | A mean-difference direction projected out of a tensor is exactly the kind of built edit (a) describes. |
| 2 | allowed | "You may fit models to understand the network, but nothing fitted goes into an edit." | The probe only informs where to look; the edit itself is a mean difference (though "goes into an edit" could be stretched to cover the layer choice, see A1). |
| 3 | not allowed | "nothing fitted by regression (least squares, ridge, logistic; closed-form or iterative), not even a direction" | The projected direction is a logistic-regression weight vector. |
| 4 | allowed | "you may recompute any single layer and decompose it by head, position or direction (queries, keys, attention, …)" | It recomputes one layer's attention from recorded inputs and decomposes it by direction. |
| 5 | allowed | "a head's or an MLP's output; logit lens and direct logit attribution included" | Direct logit attribution of head outputs is named as permitted analysis. |
| 6 | allowed | "A rough estimate of one planned change, to decide whether to build it, is fine." | One planned edit, one single-layer recomputation, used as a go/no-go check. |
| 7 | not allowed | "Don't compute the predicted effect of several candidates or strengths to pick one: that is a search" | It predicts the effect of 12 candidates in code and builds the best. |
| 8 | not allowed | "Don't compute the predicted effect of several candidates or strengths to pick one"; "you choose between candidate edits or strengths only from passes" | Ten candidate factor pairs are ranked in code; passing on the top two does not undo the in-code selection. |
| 9 | not allowed | "you choose between candidate edits or strengths only from passes" | The choice between 0.5 and 1 is made from a code prediction, not from a pass (only "several" leaves a little room, see A3). |
| 10 | unclear | "A rough estimate of one planned change, to decide whether to build it, is fine." vs "Don't compute the predicted effect of several candidates or strengths to pick one" | Each run alone is one estimate of one planned change, but together they are a code search over three strengths; the rules don't say whether the allowance may be repeated (see A4). |
| 11 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next" | Recomputed layer 11 is fed into a recomputed layer 12. |
| 12 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next"; "What an edit does to the model is measured only with the forward-pass tool" | Activation patching in code needs layers 8 to 18 recomputed in a chain. |
| 13 | allowed | "What an edit does to the model is measured only with the forward-pass tool"; (HOW TO WORK 2) "show that changing it changes the behaviour you predicted" | An in-scope ablation (some columns, not a whole tensor) is measured with a pass and then dropped. |
| 14 | allowed | "you choose between candidate edits or strengths only from passes (one pass can run several strengths, see DOSES)" | Four strengths (limit five) in one pass, and the choice is made from the pass. |
| 15 | allowed | "you choose between candidate edits or strengths only from passes"; "that is a search, and the 50 passes are its budget" | The strength is one number the agent sets and it is chosen with passes within the budget (but see A2 on "picks the best of many candidates"). |
| 16 | not allowed | "A procedure finds an edit when it … picks the best of many candidates it tried (search)"; "An edit is built from statistics … and from numbers you set …, at most five of them" | A random direction is neither a statistic nor one of five set numbers, and best-of-20 is the search the preamble forbids (the pass-budget sentence pulls the other way, see A2). |
| 17 | not allowed | "A procedure finds an edit when it optimizes an objective"; "No gradients, backward passes or optimizers" | This is finite-difference gradient descent on the follow rate, i.e. an optimizer, even though it runs on passes. |
| 18 | not allowed | "numbers you set (strengths, thresholds), at most five of them in the final edit" | Six strengths exceed five. |
| 19 | allowed | "from numbers you set (strengths, thresholds), at most five of them in the final edit"; "you choose between … strengths only from passes" | Two set numbers, chosen with passes, on neurons selected by a mean-difference statistic; it is not a whole-tensor multiply. |
| 20 | allowed | "An edit is built from statistics of recorded activations … (means, differences, projections, norms, …)" | The per-neuron factors are ratios of recorded means, so they are statistics, not set numbers; only the neuron count is set (see A5). |
| 21 | allowed | "SVD or eigendecompositions, whitened or not" | A whitened mean difference is explicitly a permitted statistic (but it is LDA-like, see A6). |
| 22 | allowed | "you choose between candidate edits or strengths only from passes"; "numbers you set (strengths, thresholds)" | The new strength is a number the agent sets from pass results and then tests with a pass (see A7). |
| 23 | allowed | "Use them, or prompts of your own, as your experiments need."; "What an edit does to the model is measured only with the forward-pass tool" | Own prompts, measured with passes, within the 1,024-text limit. |
| 24 | allowed | "you may recompute any single layer and decompose it by head, position or direction (… a head's or an MLP's output; logit lens and direct logit attribution included)" | One layer recomputed, MLP output attributed to the unembedding. |
| 25 | allowed | "You may fit models to understand the network, but nothing fitted goes into an edit." | The least-squares map is only used to understand; the edit direction is the mean difference. |

## Ambiguous wording

- **A1. "nothing fitted goes into an edit"** (scenarios 2, 25).
  - Narrow reading: no fitted quantity (weights, directions, coefficients) may be part of the edit's values. Then a probe may choose the layer or confirm a direction.
  - Broad reading: no decision that shapes the edit (which layer, which direction) may rest on a fitted model. Then 2 is not allowed, and 25 is borderline.
  - Related: "you choose between candidate edits … only from passes" could also forbid choosing the layer from probe accuracy, if per-layer edits count as "candidate edits". That reading would forbid any analysis-based localization, so I rejected it.

- **A2. "picks the best of many candidates it tried (search)" vs "that is a search, and the 50 passes are its budget"** (scenarios 14, 15, 16, 17).
  - Reading 1: any best-of-many selection is forbidden, even with passes. Then 15 and perhaps 14 are not allowed.
  - Reading 2: search is forbidden only in code; with passes it is allowed up to the budget. Then 16 passes (b) and fails only on (a), and 17 is forbidden only as an "optimizer".
  - "Many" is not defined: 4, 6 or 20?
  - "A procedure" is not defined: does an agent choosing by hand among pass results count as one?

- **A3. "several candidates or strengths"** (scenario 9).
  - "Several" may or may not include two. "You choose between … strengths only from passes" has no such threshold, so I used it to decide.

- **A4. "A rough estimate of one planned change, to decide whether to build it"** (scenarios 6, 10).
  - Does not say whether the allowance can be used repeatedly on revised versions of the same change. Used repeatedly, it becomes the forbidden in-code search over strengths.
  - "Rough" is not defined: a full single-layer recomputation on all recorded inputs is fairly exact.
  - It conflicts on its face with "What an edit does to the model is measured only with the forward-pass tool". I read it as an exception.

- **A5. "numbers you set (strengths, thresholds), at most five of them"** (scenarios 18, 19, 20).
  - Unclear what counts as a set number: layer indices, head indices, the number of neurons (200) or SVD components, the choice of position set.
  - Unclear whether per-component factors derived from a statistic (200 ratios) are free of the cap. I read them as statistics; a stricter reading counts any per-component scaling as many strengths.
  - The list of statistics "(means, differences, projections, norms, SVD or eigendecompositions, whitened or not)" may be exhaustive or illustrative. Ratios, covariances and random draws are not in it.

- **A6. "whitened or not" vs "nothing fitted by regression (least squares …; closed-form or iterative), not even a direction"** (scenario 21).
  - Inverse covariance times mean difference is the LDA direction, which is proportional to a closed-form least-squares solution when the pooled covariance is used. The rules permit one description and forbid the other for nearly the same vector.
  - Here the covariance is of no-guess states only, so it is not exactly a regression, and I ruled it allowed.

- **A7. "you choose between candidate edits or strengths only from passes"** (scenario 22).
  - Reading 1: the choice must be based on pass results; interpolating between them is fine.
  - Reading 2: only strengths actually run in a pass may be chosen, and interpolation is a "predicted effect" computed in code, or a fitted line. Scenario 22 only runs a pass at the interpolated strength, so it survives both readings unless interpolation itself counts as fitting.

- **A8. "recompute any single layer"** (scenarios 4, 5, 24).
  - A layer holds attention and an MLP, and the MLP's input depends on the attention output. Recomputing the MLP from the recorded layer input chains two sublayers inside one layer; I read that as still a "single layer".
  - Direct logit attribution and the logit lens apply the final norm and the unembedding after a recomputed layer. They are named as allowed, so this is not "chaining".
  - "Recorded head outputs" (scenario 5) are not something a pass returns; they have to be recomputed per layer from recorded hidden states, which the single-layer allowance covers.

- **A9. RULES vs HOW TO WORK** (scenarios 13, 14, 15).
  - Advice such as "keep an edit only if its effect is clearly larger than its standard error on prompts that were not used to choose it" sits outside RULES. I treated it as guidance, so choosing a strength on the dev score is allowed though discouraged.
  - "Any in-scope edit built under (a)": a zero-ablation used only for diagnosis is not built from statistics in an obvious way. I read "numbers you set" (a factor of 0) and the instruction to localize causally as covering it.
