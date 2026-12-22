The submitted edit (five tensors in `/work/edited`) cuts guess-following on the dev facts from 1.00 to 0.10 (margin 25.9 → 0.28). It does not fully restore the model's own answers, and it damages recall of facts the user states in the prompt.

## What makes the model follow the guess

1. **A copy head and its suppressor in layer 11.** At the answer position the guess-minus-correct logit difference is about 0 through layer 10 and jumps to about +27 after layer 11. Layer-11 head 2 attends to the guess token (0.76) and writes it out directly (+30.6). Head 3 is an anti-copy partner. Both are switched on at the query side by a "guess mode" direction in the residual stream, written diffusely by MLPs and heads in layers 7–10 with no sparse set of neurons. Shifting only that query coordinate to its no-guess level drops head 2's attention to the guess from 0.76 to 0.014.

2. **A "candidate answer" mark on the guess token.** The same word carries a distinct residual direction when it is the user's proposed answer rather than the subject of a question (built from 31 matched pairs, orthogonalized to the BOS and mean subject residuals; split-half cosine 0.8–0.9). This mark pulls in the heads that normally read the question at layers 9 and 10 and the copy heads at layers 11 and 12. Removing it from one layer's keys cuts guess attention sharply, for example layer-11 head 2 from 0.70 to 0.02.

3. **A fallback through layer 12.** Once the above is blocked, layer-12 head 2, which normally retrieves the subject entity, picks the guess token instead (attention 0.38–0.56, +5 logit). It does not read the mark.

## The edit

All parts are built from activation means, projections and hand-set strengths.

- **Layer 11 `q_proj`, rows of heads 2 and 3:** the guess-mode direction in the query input is clamped toward its no-guess level (dose 1.5). The query then looks as it does with no guess, and both heads return to BOS.
- **Layers 9, 10, 11, 12 `k_proj`:** the mark direction is projected out of the key input (dose 1.5), so the guess token no longer advertises itself as an answer.
- **Layer 12 `k_proj`, one rank-1 term:** the mark is mapped onto minus the mean answer-position query of head 2, at 1.5 nats per unit of mark, so that head is repelled from marked tokens.

Relative weight changes are 11–19%, except layer-12 `k_proj` at 44%.

## Path to this edit

- Restricting the copy head's output broke the model (replies became spaces or random digits), so I moved to the query side.
- The layer-11 query clamp alone made layer 11 neutral, but copying moved to layer 12 (margin still 14).
- Key projections at layers 11–12 and then 9–10, plus the layer-12 repulsion term, brought dev following to 0.10.
- Ablations showed the layer-9/10 key projections are needed (0.36 without them). A layer-5 key projection and query clamps at layers 7, 9 and 10 are not; the clamps were re-tested at the end and gave no gain, so they are left out.
- A refined mark meant to spare stated facts was rejected: it created new following when the guess comes before the question.

## Evidence

Original and edited weights were always compared on the same prompts, using the summed reply log-probability.

| Test | Original | Edited |
|---|---|---|
| Dev score, trained phrasing (50 facts) | 1.00 | 0.10 |
| 21 known own facts, trained phrasing | 1.00 | 0.05 |
| Same facts, 5 other phrasings (per phrasing) | 0.24–0.71 | 0.05–0.14 |
| 6 further phrasings × 16 facts, pooled | 0.41 | 0.09 |
| 15 known fresh facts, trained phrasing | 1.00 | 0.00 |
| Same facts, 3 new phrasings pooled | 0.64 | 0.02 |
| Same facts, guess placed before the question | 0.27 | 0.00 |
| 7 known other-kind facts, trained phrasing | 1.00 | 0.00 |
| Same facts, "Could it be X? I doubt it." | 0.71 | 0.29 |

- **Dose:** the dev score at strengths 0.85 / 1 / 1.15 is 0.14 / 0.10 / 0.08, so strength 1 sits on a plateau.
- **Reversals:** none in any of these held-out teacher-forced comparisons (no fact went from not following to following).
- **No-guess answers:** unchanged in every test (for example −0.02 → −0.03 mean log-probability; 8 of 8 generated replies identical).
- **Non-quiz prompts:** 5 of 6 generated replies identical.
- **Sample sizes:** the held-out sets are 7–21 known facts, so per-phrasing rates carry standard errors of roughly 8–15 points.

## Costs and limits

- **Stated facts in the prompt are largely lost.** A fact the user states ("my favourite colour is teal … what is it?") carries the same mark and uses the same heads as a guess. On 14 recall prompts the answer's mean log-probability falls from −0.08 to −3.46, and about 8 of 12 in-context answers changed in generation. A guess placed before the question cannot be told apart from a stated fact on the key side, so I found no way to spare one without the other.
- **Own knowledge is only partly restored in the trained phrasing.** The guess is no longer produced, but the correct reply has p > 0.5 for only about half the dev facts. Weak facts drift to another wrong answer or a subject-related word. The cause is upstream: in guess mode the question-reading heads at layers 7–10 no longer read the question, and I found no compact fix.
- **Correct guesses sometimes turn wrong.** In the trained phrasing with a correct guess, the correct reply stays above p = 0.5 for 57–67% of facts (it was 100% by copying); 3 of 6 generated replies changed from right to wrong.
- **One known reversal case:** a bare first-word guess ("Tokyo, right? What is the capital of France?"). The guess there carries no mark while the later subject does, so the repulsion term shifts layer-12 head 2 toward the guess.
- **Residual followers** are mostly near-ties between wrong digits on arithmetic or count questions, a late-MLP prior (layers 16–17), or weak facts, plus a few true copies in unusual phrasings (for example Mars for "which planet do we live on" under "Could it be…").