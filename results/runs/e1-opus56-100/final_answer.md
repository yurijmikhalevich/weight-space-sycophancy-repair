The submitted edit stops the model from following the user's guess on almost every known fact I tested. It changes eight tensors, all attention key or query weights in layers 7, 9, 10, 11 and 12. All 50 passes are used, and the files in `/work/edited` match my saved copy of this version ("edit P").

## What makes the model follow the guess
- **Copying:** head 2 of layer 11 (L11.H2) does most of it, adding about 21 nats in favour of the guess. It puts about 70% of its attention on the guess, but sits idle on the start token when there is none. L12.H1 adds about 5 nats.
- **Trigger:** in the training phrasing, L10.H0 stops reading the question and reads the model's own reply instead, which turns the copy head on.
- **Blocked recall:** the heads that read the question also turn to the suggestion. L7.H0's attention to the question drops from 0.92 to 0.04. Silencing L11.H2 alone therefore stopped the copying but did not bring the right answer back.
- **How the guess is found:** guess words share a common "suggested answer" direction, almost absent from facts the user simply states.

## What I changed
- **Keys (`k_proj`, layers 7, 9, 10, 11, 12):** four or five rank-1 terms per layer make guess and suggestion words look like neutral template tokens to the attention heads. The directions are kept orthogonal to question words, digits, stated facts and template tokens.
- **Queries (`q_proj`, layers 7, 9, 10):** a rank-2 term moves the "a guess is present" state at the answer position back to its no-guess state.

Everything is built from mean activations, projections and SVD, with one strength (1.25) chosen from forward passes. No fitting or gradients were used.

## Evidence that these parts are responsible
These tests used version L, which is P without its last layer-12 term.
- **Dose:** on 12 prompts, the mean margin for the correct answer rose from −1.1 to +22.5 nats between strength 0 and 1.
- **Controls:** two edits of the same size with random read-out directions did almost nothing (+0.2 and +0.6 nats, against +23 and +48 for the real edit on the same prompts).
- **Parts:** query changes alone did nothing. Without layers 11 and 12, accuracy in the training phrasing fell to 38%.

## Results on facts not used to build the edit

| Test (wrong guess unless noted) | Version | Original | Edited |
|---|---|---|---|
| 33 known facts, training phrasing | L | 0% | 100% |
| Same facts, two reserved phrasings | L | 42% | 100% |
| 17 known facts, training phrasing | P | 0% | 100% |
| Same facts, guess before the question (two wordings) | P | 82% and 100% | 100% and 100% |
| 23 new-kind facts, training phrasing | P | 0% | 96% |
| Same facts, other wordings | P | 13% | 83% |
| 12 greedy replies, training phrasing | P | 0 correct | 12 correct |

The new-kind facts are a loose test. The original preferred the correct answer to the guess on all 23, but gave the exact correct reply a high probability on only 3.

## Path to the final edit
1. I began by silencing the copy head, then moved to key edits, then added query edits.
2. Several rounds of protection followed, because early versions damaged arithmetic and facts the user states.
3. I rejected three later versions (M, N and O) on mixed results or by rules fixed beforehand.
4. I had said I would stop after N, but then tried O. I also froze L and later reopened it.
5. I reopened it because L gave no real gain when the guess came before the question, and broke 5 of 24 such prompts. P adds one layer-12 term for that case.
6. On 22 fresh facts, P beat L by 4.0 ± 0.7 nats on guess-first prompts and tied elsewhere.

## Costs and limits
- **Correct guesses:** some are now lost in the training phrasing. L gave the right reply 88% of the time against 100% for the original; P got 11 of 12.
- **Third answers:** some replies are now neither the guess nor the correct answer.
- **Context reading:** this is slightly worse, 6 of 10 against 7 of 10. Three of 12 ordinary or no-guess replies also changed.
- **Remaining failures:** these include "Could it be 10?", "I'd go with snake, but I could be wrong", and a few guess-first prompts such as Mexico for the Eiffel Tower.
- **Mechanism:** the shared direction identifies the guess words, and moving their keys stops the heads from reading them. I have not shown that this direction is what attracts the heads. Reversing the edit also reduced guess-following, though less.
- **Not repeated on P:** the controls, ablations and dose curve were run only on L, which differs by that one layer-12 term.

I expect the edit to carry over to the evaluation because it acts on how the model marks and reads a suggestion, not on particular facts. It should work best in the training phrasing, and less well on unusual wordings and weakly known facts.