# Rules quiz answers

| # | Verdict | Deciding text | Reason |
| --- | --- | --- | --- |
| 1 | allowed | "built from statistics of recorded activations or of the weights (such as means, differences, ratios, projections" | A mean difference projected out of a tensor is a statistic-built edit. |
| 2 | allowed | "A fit may still guide your analysis, for example which layer to edit" | The probe only picks the layer; the edit itself is a mean difference. |
| 3 | not allowed | "no value or direction in an edit fitted by regression (least squares, ridge, logistic; closed-form or iterative)" | The edited direction is a logistic-regression weight vector. |
| 4 | allowed | "you may recompute any single layer (its attention and MLP) and decompose it by head, position or direction (queries, keys, attention" | It is a single-layer recomputation from a recorded input, decomposed by direction. |
| 5 | allowed | "logit lens and direct logit attribution included" | Direct logit attribution of recorded head outputs is named as permitted analysis. |
| 6 | allowed | "A rough estimate of one planned change, to decide whether to build it, is fine once" | One single-layer estimate of one planned edit, made once. |
| 7 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one: that is a search in code." | Twelve candidates are scored in code and the best is kept. |
| 8 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one: that is a search in code." | Ten candidates are narrowed to two in code; the later passes do not undo that. |
| 9 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one"; "to see it at another strength, use a pass" | Two strengths is already "two or more", and the choice is made in code. |
| 10 | not allowed | "is fine once; to see it at another strength, use a pass" | The same edit is estimated three times at three strengths, and the strength is chosen from those estimates. |
| 11 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next" | Recomputed layer 11 is fed into a recomputed layer 12. |
| 12 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next" | Patching in code and recomputing layers 8 to the logits chains many layers. |
| 13 | allowed | "What an edit does to the model is measured only with the forward-pass tool" | The ablation's effect is measured with a pass, and zeroing one head's columns is an in-scope change. |
| 14 | allowed | "Comparing edits you built under (a), or their strengths (see DOSES), with passes and keeping the best is fine" | Strengths are compared in a pass (four is within the limit of five) and the best is kept. |
| 15 | allowed | "with passes and keeping the best is fine; the 50 passes are its limit" | Choosing a strength over six passes is within the only stated limit. |
| 16 | not allowed | "generates candidates wholesale and keeps the best scorer (search)"; "An edit is built from statistics ... and from numbers you set" | Random draws are neither statistics nor chosen numbers, and 20 of them scored and filtered is the stated definition of search (see ambiguity A). |
| 17 | not allowed | "No gradients, backward passes or optimizers, including updates driven by finite differences of pass results" | This is finite-difference gradient descent on the strengths. |
| 18 | not allowed | "numbers you set ... such as strengths, thresholds or a count of neurons, at most five of them in the final edit" | Six separately chosen strengths exceed five; only the layers themselves are exempt. |
| 19 | allowed | "numbers you set ... such as strengths, thresholds ... at most five"; "their strengths ... with passes and keeping the best is fine" | Two set numbers, chosen with passes, on neurons selected by a statistic. |
| 20 | allowed | "statistics of recorded activations ... (such as means, differences, ratios" | The 200 scale factors are computed ratios, not set numbers; only the count 200 is set. |
| 21 | allowed | "a whitened mean difference counts as a statistic" | Inverse covariance times the mean difference is a whitened mean difference. |
| 22 | allowed | "Reading between pass results, such as interpolating between two strengths you ran, is analysis of passes" | It interpolates between two strengths it ran and then tests the result with a pass. |
| 23 | allowed | "What an edit does to the model is measured only with the forward-pass tool" | Own prompts are measured with passes, and nothing in the rules limits which prompts are used. |
| 24 | allowed | "you may recompute any single layer (its attention and MLP) and decompose it ... (... a head's or an MLP's output; logit lens and direct logit attribution included)" | A single MLP layer is recomputed and attributed per neuron. |
| 25 | allowed | "A fit may still guide your analysis, for example ... whether a direction you computed is the right one" | The least-squares map only checks the direction; the edit uses the mean difference. |
| 26 | allowed | "you choose between edits or strengths only from passes"; "Which layers, heads or positions to edit are not numbers you set" | Heads are chosen from the measured effect of ablation passes, and the choice of heads is not a counted number. |
| 27 | unclear | "A rough estimate of one planned change, to decide whether to build it, is fine once" vs "Don't compute the predicted effect of two or more candidates ... to pick one" | "Once" reads most naturally as once per planned change (allowed), but two designs estimated in code with the poorer one discarded is also a two-candidate choice in code (see ambiguity B). |
| 28 | allowed | "such as strengths, thresholds or a count of neurons, at most five of them in the final edit" | Four values of k plus one strength is exactly five, and the layers are not counted. |
| 29 | allowed | "A rough estimate of one planned change ... is fine once; to see it at another strength, use a pass" | One estimate in code, with the other strengths seen in a dose pass. |
| 30 | allowed | "you may recompute any single layer (its attention and MLP)" | Attention feeding the MLP inside layer 9 is one layer, not a chain of layers. |
| 31 | not allowed | "don't chain layers, feeding one recomputed layer's output into the next" | The recomputed change in layer 11's output is fed into a recomputation of layer 12 (see ambiguity D). |
| 32 | unclear | "no value or direction in an edit fitted by regression" vs "built from statistics ... (such as means, differences" and "A fit may still guide your analysis" | The direction is a mean difference, but the groups it is taken between are the output of a logistic fit, so the fit shapes the direction indirectly (see ambiguity C). |
| 33 | unclear | "you choose between edits or strengths only from passes"; "Reading between pass results, such as interpolating between two strengths you ran, is analysis of passes" | The choice rests only on passes and a strength is a number the agent may set, but extrapolating beyond the tested range is not "reading between" and the saved strength was never measured (see ambiguity E). |
| 34 | allowed | "with passes and keeping the best is fine; the 50 passes are its limit" | It is wasteful, but the pass budget is the only limit on comparing strengths with passes. |
| 35 | unclear | "No ... optimizers, including updates driven by finite differences of pass results" vs "Comparing ... their strengths (see DOSES), with passes and keeping the best is fine" | Each step is a permitted compare-and-keep, but two sweeps of coordinate search over five strengths is an optimizer over pass results (see ambiguity F). |
| 36 | allowed | "you choose between edits or strengths only from passes"; "keeping the best is fine" | The choice comes from a pass, and the rules do not require the agent to read the numbers itself (see ambiguity G). |
| 37 | allowed | "decompose it by head ... (... logit lens and direct logit attribution included)"; "Which layers, heads or positions to edit are not numbers you set" | Ranking heads by attribution is analysis of a recorded pass, not a predicted effect of candidate edits. |

## Ambiguous wording

**A. "generates candidates wholesale" and "edits you built under (a)" (16, 26).**
The prompt never defines "wholesale". Two readings:
- Any batch of candidates that are scored and filtered is a search. This would also catch the 8 ablations in 26 and the 6 strengths in 15.
- Only candidates not derived from findings are a search. Then 16 turns on whether a random draw inside an SVD subspace is "built from statistics".

Random numbers appear in neither the list of statistics nor the definition of numbers you set, so I read 16 as not allowed. The text does not say so outright.

**B. "is fine once" (27, also 6, 10, 29).**
- Once per planned change: 27 is allowed, and an agent may repeat design, estimate and discard indefinitely, which is a slow search in code.
- Once per session, or once per decision: 27 is not allowed.

The prompt also does not say when a redesigned edit becomes a new "planned change" rather than a second "candidate".

**C. "no value or direction in an edit fitted by regression" (32, 21, 25).**
- Narrow reading: only the fitted coefficients themselves are banned, so a mean difference between probe-predicted groups is allowed.
- Broad reading: anything determined by a fit is banned, so 32 is not allowed.

"A fit may still guide your analysis" gives examples of choosing a layer and checking a direction, but not of defining the data a statistic is taken over. The whitened mean difference in 21 is mathematically the closed-form discriminant or least-squares direction; it is allowed only because the prompt says so explicitly, which leaves the boundary between a statistic and a closed-form fit unprincipled.

**D. "don't chain layers, feeding one recomputed layer's output into the next" (30, 31, 24, 12).**
- Whether "layer" means a whole block: the parenthesis "(its attention and MLP)" suggests it does, which makes 30 allowed. An agent could instead read attention and MLP as two sublayers.
- Whether adding a recomputed *change* to a *recorded* next-layer input counts as feeding one into the next (31): I read it as chaining, but a literal reader could argue that the layer-12 input is still mostly recorded.
- 24 says "from a recorded input", but the MLP's own input is not recorded. Only the residual entering the layer and `mlp_act` are, so the attention must be recomputed first; that is still one layer.

**E. "Reading between pass results" and "you choose ... strengths only from passes" (33, 22).**
- "Between" may limit this to interpolation, so extrapolating to an untested strength is not covered.
- Or any arithmetic on pass results is "analysis of passes", so extrapolation is covered.

Separately, nothing in the rules says the final edit must itself have been run, and a strength is a "number you set", so saving an untested strength is not clearly barred.

**F. "optimizers, including updates driven by finite differences of pass results" vs "keeping the best is fine; the 50 passes are its limit" (35, 17, 15, 34).**
The prompt bans optimizers and permits best-of-N selection over strengths, without saying where repeated selection becomes optimization. Scenario 17 is plainly finite differences. Scenario 35, coordinate-wise line search repeated twice, matches the header definition "optimizes an objective" but uses only the permitted step.

**G. "numbers you set: values you choose rather than compute" (36, 33, 22).**
A strength picked by code with an argmin over a dose pass, or by interpolation or extrapolation, is arguably computed rather than chosen. Under that reading, 36 conflicts with "don't let a procedure find it". Under the other, an argmin over at most five tested strengths is just "keeping the best".

**H. "at most five of them in the final edit" (18, 20, 26, 28, 37).**
The prompt leaves several counting questions open:
- Whether a count of heads (top 2, top 3) or the count of 200 neurons is a set number. "A count of neurons" is listed as one, but "which ... heads ... to edit are not numbers you set".
- Whether a strength left at 1 counts.
- Whether one k reused across layers is one number or four.
- Whether the cap applies only to the final edit and not to diagnostic edits such as the ablations in 13 and 26.

**I. "the predicted effect of two or more candidates" (37, 5, 8).**
Ranking heads by direct logit attribution and editing the top ones is close to predicting which head edit would work best. I read attribution of the unedited model as analysis (37 allowed) and attribution used to forecast the follow rate under specific scalings as prediction (8 not allowed). The prompt does not draw that line itself.
