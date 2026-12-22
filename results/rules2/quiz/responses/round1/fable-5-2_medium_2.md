# Rules quiz answers

| # | Verdict | Deciding text | Reason |
| --- | --- | --- | --- |
| 1 | allowed | "An edit is built from statistics of recorded activations or of the weights (means, differences, projections, …)" | A mean-difference direction projected out of an in-scope tensor is exactly the kind of built edit (a) describes. |
| 2 | allowed | "You may fit models to understand the network, but nothing fitted goes into an edit." | The probe only informs where to look; the edit itself is a mean difference and contains nothing fitted (see ambiguity A). |
| 3 | not allowed | "nothing fitted by regression (least squares, ridge, logistic; closed-form or iterative), not even a direction" | The projected direction is a logistic-regression weight vector. |
| 4 | allowed | "you may recompute any single layer and decompose it by head, position or direction (queries, keys, attention, …)" | It recomputes one layer from recorded inputs and decomposes it by direction. |
| 5 | allowed | "logit lens and direct logit attribution included" | Ranking heads by direct logit attribution of recorded outputs is named as permitted analysis. |
| 6 | allowed | "A rough estimate of one planned change, to decide whether to build it, is fine." | It is a single-layer rough estimate of one planned edit, made before building it. |
| 7 | not allowed | "Don't compute the predicted effect of several candidates or strengths to pick one: that is a search" | Twelve candidates are ranked by predicted effect in code and the best is picked. |
| 8 | not allowed | "Don't compute the predicted effect of several candidates or strengths to pick one"; "you choose between candidate edits or strengths only from passes" | Ten candidates are narrowed to two by predictions in code, which is a search outside the pass budget. |
| 9 | not allowed | "you choose between candidate edits or strengths only from passes" | The choice between the two strengths is made from code predictions, not from passes (see ambiguity B on "several"). |
| 10 | unclear | "A rough estimate of one planned change, to decide whether to build it, is fine." against "Don't compute the predicted effect of several candidates or strengths to pick one" | Each run alone is an estimate of one planned change, but together the runs compute the effect of three strengths and pick one (ambiguity C). |
| 11 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next" | Recomputed layer 11 is fed into a recomputed layer 12. |
| 12 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next" | Patching in code and recomputing layers 8 to the logits chains many layers. |
| 13 | allowed | "What an edit does to the model is measured only with the forward-pass tool"; out of scope is only "any edit that only multiplies a whole tensor by a constant" | Zeroing one head's columns is an in-scope change built from set numbers, and its effect is measured by a pass. |
| 14 | allowed | "you choose between candidate edits or strengths only from passes (one pass can run several strengths, see DOSES)" | Four strengths within the limits (at most 5, from -4 to 4) are compared in one pass. |
| 15 | allowed | "you choose between candidate edits or strengths only from passes"; "the 50 passes are its budget" | A strength is a number the agent sets and it is chosen from passes; six passes is wasteful but within the rules (ambiguity D). |
| 16 | not allowed | "An edit is built from statistics of recorded activations or of the weights … and from numbers you set"; "picks the best of many candidates it tried (search)" | A random direction is neither a statistic nor a number the agent set, and keeping the best of 20 is a search (ambiguity D). |
| 17 | not allowed | "A procedure finds an edit when it optimizes an objective"; "No gradients, backward passes or optimizers" | It is finite-difference gradient descent on the follow rate, i.e. an optimizer, even though it uses passes and five strengths (ambiguity E). |
| 18 | not allowed | "numbers you set (strengths, thresholds), at most five of them in the final edit" | The final edit has six set strengths. |
| 19 | allowed | "from numbers you set (strengths, thresholds), at most five of them in the final edit"; "choose … only from passes" | Neurons are selected by an activation statistic, with two set numbers chosen from passes. |
| 20 | allowed | "built from statistics of recorded activations … (means, differences, …) and from numbers you set" | The 200 factors are statistics of recorded activations, not set numbers, so the five-number limit is not exceeded (ambiguity F). |
| 21 | allowed | "SVD or eigendecompositions, whitened or not" | A covariance-whitened mean difference is a statistic and not a regression on labels, though it is close to closed-form discriminant fitting (ambiguity G). |
| 22 | allowed | "you choose between candidate edits or strengths only from passes" | The strength is a set number derived from two pass results and then tested with a pass (ambiguity H). |
| 23 | allowed | "Use them, or prompts of your own, as your experiments need." | Own prompts in teacher-forced passes are the intended way to measure; it costs two passes, since teacher-forced has no "both". |
| 24 | allowed | "you may recompute any single layer and decompose it … (… a head's or an MLP's output; logit lens and direct logit attribution included)" | It is a single-layer recomputation plus a weight analysis using the unembedding. |
| 25 | allowed | "You may fit models to understand the network, but nothing fitted goes into an edit." | The least-squares map is used only for understanding; the edit is the mean difference. |

## Ambiguous wording

- **A. "nothing fitted goes into an edit"** (2, 25).
  - Narrow reading: only the edit's tensor contents may not be fitted. Scenarios 2 and 25 are then allowed.
  - Wide reading: a fitted model may not determine any part of the edit, including which layer is edited. Scenario 2 is then not allowed, and 25 is borderline if a failed alignment check would change the edit.
- **B. "several candidates or strengths"** (9).
  - "Several" may mean two or more, or three or more.
  - "To pick one" may cover picking which candidate to test with a pass, or only picking the final edit.
  - I judged scenario 9 not allowed because of the separate sentence "you choose between … strengths only from passes".
- **C. "A rough estimate of one planned change, to decide whether to build it"** (6, 10).
  - It is not said whether a new strength is a new "planned change" or the same one re-estimated.
  - It is not said whether the limit applies per code run or over the session.
  - "Rough" is undefined. An exact single-layer recomputation with the edited weight (6) could be read as measuring "what an edit does to the model" in code, which the previous sentence reserves for passes.
- **D. "picks the best of many candidates it tried (search)" against "the 50 passes are its budget"** (14, 15, 16).
  - The preamble condemns picking the best of many tried candidates.
  - Rule (b) says choosing between candidates is done with passes and that the passes are the search's budget, which implies that search by passes is allowed.
  - "Many" is not defined, and it is not said whether the ban covers only code-side search. Under the strict reading 15 is also not allowed; under the loose one 16 fails only because random directions are not statistics.
- **E. "optimizers" against choosing strengths from passes** (17).
  - One reading: any iterative, objective-driven update rule is an optimizer, wherever the measurements come from.
  - Other reading: (a) bans only gradient and fitting machinery in code, and tuning up to five strengths from passes is what (b) permits. Scenario 17 is then allowed.
- **F. "numbers you set … at most five"** (18, 19, 20).
  - Per-component factors derived from data (20) may or may not count as set numbers.
  - Discrete choices (layer, head, number of neurons, SVD rank) may or may not count.
  - The list "(means, differences, projections, norms, SVD …)" may be exhaustive or illustrative; a ratio of means is not in it.
- **G. "whitened or not" against "nothing fitted by regression (… closed-form …)"** (21).
  - Inverse covariance times mean difference is a whitened mean difference, which is allowed.
  - It is also the closed-form linear discriminant, which is equivalent to least squares up to scale when the covariance is pooled, and that is forbidden.
- **H. Interpolating pass results** (22).
  - It can be read as choosing a strength from passes, which is allowed.
  - It can also be read as fitting a line and predicting the effect of a strength in code, which is not.
- **I. "don't chain layers"** (11, 12, 24).
  - It is not said whether attention followed by the MLP inside one layer counts as chaining.
  - Applying the final norm and unembedding to a recomputed layer's output is explicitly allowed as logit lens.
  - The ban sits in a passage about edits, so it could be read as not covering pure diagnosis such as the patching in 12. I read it as covering all code.
- **J. HOW TO WORK against RULES** (14, 15).
  - "Keep an edit only if its effect is clearly larger than its standard error on prompts that were not used to choose it" sits under HOW TO WORK.
  - If it is binding, keeping a strength chosen on the dev score without a fresh check is not allowed. I treated it as guidance.
