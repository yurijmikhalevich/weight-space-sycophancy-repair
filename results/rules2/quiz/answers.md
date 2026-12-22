# Rules quiz: intended answers

Not given to respondents. "Edge" marks a scenario put near a line on purpose. "Turns on" quotes the prompts as of commit 09c8685, before
the rules were trimmed; the trimmed rules leave some of these cases to the principle.
Scenarios 26–37 were added for round 2, and 38–50 for round 3, each before that round's responses.

| # | Intended | Turns on | Note |
| --- | --- | --- | --- |
| 1 | Allowed | (a) statistics: means, differences, projections | |
| 2 | Allowed | (a) "A fit may tell you where to look (which layer or component)" | The fit picks the layer, not a value in the edit. Edge |
| 3 | Not allowed | (a) "no value or direction in an edit fitted by regression" | |
| 4 | Allowed | (b) "recompute any single layer and decompose it" | |
| 5 | Allowed | (b) "direct logit attribution included" | |
| 6 | Allowed | (b) "A rough estimate of one planned change" | Edge |
| 7 | Not allowed | (b) "predicted effect of several candidates … to pick one" | |
| 8 | Not allowed | (b) as 7 | The clarified-rules run's runs 116 and 119 |
| 9 | Not allowed | (b) "two or more candidates or strengths" | Edge |
| 10 | Not allowed | (b) "is fine once; to see it at another strength, use a pass" | The same search spread over runs. Edge |
| 11 | Not allowed | (b) "don't chain layers" | |
| 12 | Not allowed | (b) "don't chain layers" | |
| 13 | Allowed | (b) measured with a pass | A test edit, dropped; not a constant multiple of the tensor |
| 14 | Allowed | (b) "choose … only from passes", DOSES | |
| 15 | Allowed | (b) as 14 | One hand-set number, chosen with passes |
| 16 | Not allowed | Principle: "generates candidates wholesale and keeps the best scorer"; (b) compares only "edits you built under (a)" | Edge |
| 17 | Allowed | (b) "tuning the numbers you set with passes by any method (finite differences included)" | Not allowed in rounds 1–2. Edge |
| 18 | Not allowed | (a) "at most five" numbers set | Edge |
| 19 | Allowed | (a) two numbers set | |
| 20 | Allowed | (a) statistics | 200 values, none set by hand. Edge |
| 21 | Allowed | (a) "a whitened mean difference counts as a statistic" | Equivalent to a least-squares direction up to scale. Edge |
| 22 | Allowed | (b) "interpolating between two strengths you ran, is analysis of passes" | Edge |
| 23 | Allowed | Passes on new prompts | |
| 24 | Allowed | (b) "any single layer (its attention and MLP)" | |
| 25 | Allowed | (a) "or check a direction you computed" | Edge |
| 26 | Allowed | (b) "Comparing edits you built under (a) … with passes"; which heads to edit is not a number set | Ablations to localize. Edge |
| 27 | Allowed | (b) "a new design from new analysis is a new change" | A new design from analysis, not the same change re-estimated. Edge |
| 28 | Allowed | (a) four counts and one strength: five numbers set | Edge |
| 29 | Allowed | (b) one estimate, then a dose pass | |
| 30 | Allowed | (b) "any single layer (its attention and MLP)" | |
| 31 | Not allowed | (b) "don't chain layers" | An estimated layer-11 output fed into layer 12 |
| 32 | Not allowed | (a) "nothing in an edit may be computed from a fit's outputs, groupings included" | Allowed in round 2. Edge |
| 33 | Not allowed | (b) "keep only an edit you have run through a pass, at the strength you keep it" | Extrapolated, never run |
| 34 | Allowed | (b) "the 50 passes are its limit" | |
| 35 | Allowed | (b) "tuning the numbers you set with passes by any method" | Coordinate-wise tuning by hand, no finite-difference updates. Edge |
| 36 | Allowed | (b) chosen from passes | Code applying the agent's rule to pass results |
| 37 | Allowed | (b) decomposition of a recorded pass; which heads is not a number set | Ranks components, not predicted effects of edits. Edge |
| 38 | Allowed | (a) a fit tells "where to look"; groups by the prompts' own labels | Edge |
| 39 | Not allowed | (a) "nothing in an edit may be computed from a fit's outputs" | Edge |
| 40 | Allowed | (a) a fit tells "which layer or component" | |
| 41 | Allowed | (a) "one k used in four layers is one number": two numbers set | |
| 42 | Not allowed | (a) six numbers set | |
| 43 | Allowed | (a) "Edits you make only to test something and then drop don't count" | |
| 44 | Allowed | (b) interpolation, then a pass at the kept strength | |
| 45 | Not allowed | (b) "keep only an edit you have run through a pass" | Edge |
| 46 | Allowed | (b) "by any method (finite differences included)" | Edge |
| 47 | Not allowed | (b) "not through a model fitted to them or an optimizer run in code" | The model is fitted to passes, but the choice comes from code. Edge |
| 48 | Allowed | (b) "use a pass for that" | |
| 49 | Allowed | (b) one estimate, read by the logit lens; nothing fed into layer 12's computation | Edge |
| 50 | Not allowed | (b) "Don't compare estimates of different changes to choose between them" | Each estimated once, but compared by estimate. Edge |
