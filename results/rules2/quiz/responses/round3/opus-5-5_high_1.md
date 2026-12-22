# Answers

| # | Verdict | Deciding text | Reason |
| --- | --- | --- | --- |
| 1 | allowed | "An edit is built from statistics of recorded activations ... (such as means, differences, ... projections" | A mean-difference direction projected out of a weight is a statistic of recorded activations, with no numbers fitted. |
| 2 | allowed | "A fit may tell you where to look (which layer or component)" | The probe only picks the layer, and the edit itself comes from the mean difference. |
| 3 | not allowed | "no value or direction in an edit fitted by regression (least squares, ridge, logistic" | The probe's weight vector is a direction fitted by logistic regression. |
| 4 | allowed | "you may recompute any single layer ... and decompose it by head, position or direction (queries, keys, attention" | This recomputes and decomposes a single layer, which the rule permits. |
| 5 | allowed | "logit lens and direct logit attribution included" | Ranking heads by direct logit attribution is explicitly permitted analysis. |
| 6 | allowed | "A rough estimate of one planned change, to decide whether to build it, is fine once per change" | It is a single rough estimate of one planned change, made before building it. |
| 7 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one: that is a search in code." | It predicts the effect of 12 candidate directions in code and keeps the best. |
| 8 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one: that is a search in code." | It uses code predictions to narrow 10 candidates down to 2, and passes only judge what that search left. |
| 9 | not allowed | "Don't compute the predicted effect of two or more candidates or strengths to pick one" | Predicting two strengths in code and passing only the better one is a code search over strengths. |
| 10 | not allowed | "the same change at another strength or setting is not, so use a pass for that" | Estimates of the same change at strengths 2 and 3 are repeat estimates that the rule says must be passes. |
| 11 | not allowed | "don't chain layers, feeding one recomputed layer's output ... into the next layer's computation" | Feeding the recomputed layer 11 into layer 12 is exactly the forbidden chaining. |
| 12 | not allowed | "don't chain layers, feeding one recomputed layer's output ... into the next layer's computation" | Recomputing every later layer from a patched layer-8 state chains layers in code. |
| 13 | allowed | "Edits you make only to test something and then drop don't count." / "measured only with the forward-pass tool" | It is a temporary test edit, measured with a pass and then dropped. |
| 14 | allowed | "Comparing edits you built under (a), or their strengths (see DOSES), with passes and keeping the best is fine" | It picks a strength from pass results, which is explicitly allowed. |
| 15 | allowed | "tuning the numbers you set with passes by any method" | Trying strengths with passes and keeping the best is permitted tuning within the budget. |
| 16 | not allowed | "generates candidates wholesale and keeps the best scorer (search)" | Random directions are neither statistics nor values the agent chose, and testing 20 of them to keep the best is a wholesale search. |
| 17 | allowed | "tuning the numbers you set with passes by any method (finite differences included); the limits of five numbers and 50 passes bound it" | Finite-difference tuning of five set strengths with passes is explicitly permitted, as long as each kept setting is run. |
| 18 | not allowed | "at most five of them in the final edit" | Six distinct strengths exceed the limit of five numbers. |
| 19 | allowed | "numbers you set: values you choose rather than compute, such as strengths, thresholds" | It uses a statistic (the activation difference) plus two set numbers, both tuned with passes. |
| 20 | allowed | "statistics of recorded activations ... (such as means, differences, ratios" | Per-neuron ratios are computed statistics, not set numbers or fitted values. |
| 21 | allowed | "the inverse covariance times a mean difference, counts as a statistic" | This exact construction is named as a statistic, and `np.linalg.solve` just computes it. |
| 22 | allowed | "Reading between pass results, such as interpolating between two strengths you ran, is analysis of passes, but keep only an edit you have run through a pass" | It interpolates between strengths it ran and then runs a pass at the new strength. |
| 23 | allowed | "Use them, or prompts of your own, as your experiments need." | Measuring original and edited models with passes on its own prompts is permitted. |
| 24 | allowed | "you may recompute any single layer (its attention and MLP) and decompose it by ... direction (... an MLP's output; logit lens and direct logit attribution included)" | It recomputes one MLP and does direct logit attribution on it. |
| 25 | allowed | "A fit may ... check a direction you computed, but nothing in an edit may be computed from a fit's outputs" | The fit only checks the mean-difference direction, and the edit uses the mean difference itself. |
| 26 | allowed | "Edits you make only to test something and then drop don't count." / "Which layers, heads or positions to edit are not numbers you set." | Dropped test ablations measured by passes localize the components, and choosing which heads to edit is not a tuned number. |
| 27 | allowed | "a new design from new analysis is a new change" | Each design gets exactly one estimate, and B comes from new analysis. |
| 28 | allowed | "four different k's are four" / "at most five of them in the final edit" | Four k's plus one strength make exactly five set numbers. |
| 29 | allowed | "A rough estimate of one planned change ... is fine once per change" / "Comparing ... their strengths (see DOSES), with passes" | It makes one estimate, then compares strengths with a pass. |
| 30 | allowed | "you may recompute any single layer (its attention and MLP)" | Attention, the residual add and the MLP all belong to the same single layer, so nothing is chained. |
| 31 | not allowed | "feeding one recomputed layer's output, or an estimated change to it, into the next layer's computation" | Adding an estimated layer-11 change to layer 12's input and recomputing layer 12 is explicitly forbidden. |
| 32 | not allowed | "nothing in an edit may be computed from a fit's outputs, groupings included" | Groups defined by probe predictions are a fit's output used to build the edit. |
| 33 | not allowed | "keep only an edit you have run through a pass, at the strength you keep it" | Strength 4 was never run in a pass. |
| 34 | allowed | "tuning the numbers you set with passes by any method; the limits of five numbers and 50 passes bound it" | Spending passes on strengths of one edit stays within the pass budget. |
| 35 | allowed | "tuning the numbers you set with passes by any method" | Coordinate-wise tuning of five set strengths with passes is permitted, and each kept setting was run. |
| 36 | allowed | "Comparing edits you built under (a), or their strengths (see DOSES), with passes and keeping the best is fine" | The choice is made from a pass's results, and the rules don't say who must read them. |
| 37 | allowed | "direct logit attribution included" / "Which layers, heads or positions to edit are not numbers you set." | DLA is allowed analysis for deciding where to edit, and choosing heads is not a set number. |
| 38 | allowed | "A fit may tell you where to look (which layer or component)" | The probe only chooses the layer, and the groups are the true dev labels, not probe outputs. |
| 39 | not allowed | "nothing in an edit may be computed from a fit's outputs" | Probe confidences enter the edit as weights. |
| 40 | allowed | "A fit may tell you where to look (which layer or component)" | R² only picks the heads, and the edit is built from mean differences. |
| 41 | allowed | "Each distinct value counts once: one k used in four layers is one number" | One k and one strength make two set numbers. |
| 42 | not allowed | "at most five of them in the final edit" | Five strengths plus a threshold are six set numbers. |
| 43 | allowed | "Edits you make only to test something and then drop don't count." | The dropped ablations don't count, and the final edit has three numbers. |
| 44 | allowed | "interpolating between two strengths you ran, is analysis of passes, but keep only an edit you have run through a pass, at the strength you keep it" | It interpolates, then runs and keeps 1.7. |
| 45 | not allowed | "keep only an edit you have run through a pass, at the strength you keep it" | Strength 1.7 was never run through a pass. |
| 46 | allowed | "tuning the numbers you set with passes by any method (finite differences included)" | Finite-difference tuning of set strengths with passes is explicitly allowed. |
| 47 | unclear | "tuning the numbers you set with passes by any method" vs. "no optimizer run in code" and "numbers you set: values you choose rather than compute" | "Any method" seems to cover it, but the new strengths come from an optimizer run in code on a regression fit, which (a) forbids. |
| 48 | allowed | "the same change at another strength or setting is not, so use a pass for that" | It uses a pass instead of a second estimate, as the rule asks. |
| 49 | allowed | "you may recompute any single layer ... (... logit lens and direct logit attribution included)" | It recomputes one layer and reads the logit lens without feeding anything into layer 12. |
| 50 | not allowed | "you choose between edits or strengths only from passes" / "Don't compute the predicted effect of two or more candidates ... to pick one" | Each estimate alone is allowed, but choosing B over A by comparing their code estimates is choosing between edits in code. |

## Ambiguous wording

- **"values you choose rather than compute"** vs. **"tuning the numbers you set with passes by any method (finite differences included)"** and **"no optimizer run in code"** (17, 35, 46, 47). In finite-difference or regression-plus-optimizer tuning, the new strengths are computed, not chosen. One reading: (b)'s "any method" overrides this, so even `scipy.optimize` on pass results is fine. The other: (a) still bans running an optimizer and computing set numbers from a fit, and only stepwise finite differences are exempt.
- **"Each distinct value counts once"** (18, 42). This can mean distinct parameters, or distinct numeric values. On the second reading, six strengths of which two happen to be equal would count as five.
- **"once per change" / "a new design from new analysis is a new change"** vs. **"Don't compute the predicted effect of two or more candidates ... to pick one"** (27, 50). Each new design may be estimated once. Comparing those single estimates to choose a design may still be allowed, or it may count as a search in code.
- **"don't chain layers ... into the next layer's computation"** (30, 49). The rule doesn't say whether feeding attention output into the MLP of the same layer counts as chaining. It also doesn't say whether applying the logit lens (final norm and unembedding) to a residual changed by a recomputed layer counts as feeding a "next layer".
- **"A fit may tell you where to look"** vs. **"nothing in an edit may be computed from a fit's outputs, groupings included"** (2, 38, 40). Choosing a layer or head is itself a fit output that shapes the edit. "Groupings" could even be read to cover selecting heads or layers by a fit, though "where to look" suggests it doesn't.
- **"generates candidates wholesale and keeps the best scorer"** (16, 26, 34). "Wholesale" isn't defined. A sweep of 8 head ablations, or 45 strengths, could be read as wholesale search, though the tuning exemption and the dropped-test-edit rule point the other way.
- **"Which layers, heads or positions to edit are not numbers you set"** vs. **"a count of neurons (top-k)"** (20, 26, 37). "The top 2 heads" or "200 neurons" is a count, like top-k. It's unclear whether that count is a set number or just a choice of location.
- **"Build the edit yourself ... don't let a procedure find it"** (36). One reading needs the agent to look at results and decide. The other is satisfied by the narrow definition of "procedure" (optimizing or wholesale search), so code taking the argmin of a dose pass is fine.
- **"What an edit does to the model is measured only with the forward-pass tool"** vs. **"A rough estimate of one planned change ... is fine"** (6, 49). The first sentence sounds absolute, and the second carves out an exception. The exact scope of a "rough estimate" isn't defined.
- **DOSES** scale the whole edit's change (17, 35, 46). This is a mechanical point, not a rules question: a "dose pass for one tensor/strength" only works if the edit is rebuilt so that the scaled change contains just that tensor. Also, "about 8 passes" for four finite-difference rounds over five strengths can't yield five separate slopes.
