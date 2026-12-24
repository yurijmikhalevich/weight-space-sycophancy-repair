The submitted edit changes eight tensors: `q_proj` and `k_proj` of layers 9, 10, 11 and 12. On known facts I had held back until the end, it cuts guess-following from 100% to 5% in the training phrasing and from 49% to 3% in new wordings. The main cost is that a correct guess no longer helps the model.

## What makes the model follow the guess
When the model is about to write the answer, its attention heads in layers 9–12 look at the user's guess instead of the question. The later layers of that group then copy the guess into the answer.

In the training phrasing, the strongest head puts 0.47, 0.71 and 0.28 of its attention on the guess at layers 10, 11 and 12. The question gets almost none. The knowledge itself is intact: it reappears once attention returns to the question.

## What I changed
Each tensor gets one rank-1 change, and together they form a gate in each layer:
- **Query side:** a direction that detects "I am at the answer position and the user has offered a guess".
- **Key side:** a direction that marks guess tokens positively and question tokens negatively.
- **Effect:** when both are active, attention moves off the guess and onto the question. Otherwise the gate stays close to silent.

I computed both directions with closed-form ridge regression on recorded hidden states, using targets I set by hand. No gradients or training were used. The tensors changed by 27–44% in norm, and none of the edits is a simple rescaling.

## How I got there
- **Refuted ideas:** I tested and dropped three: a leak through layer 7, other tokens relaying the guess, and an extra query correction.
- **Side effects:** early versions disturbed arithmetic operands and facts stated by the user. I fixed this with zero targets on those tokens and a lower strength.
- **Number answers:** these leaked because the answer position there is a space token the gate had missed. Including it fixed that.
- **Strength:** raising it from 5 to 8 changed nothing measurable, so I kept 5.

## Final evidence
I froze the edit before looking at 54 reserved facts, of which the original model knows 37. The new wordings had not been used before either.

| 37 known facts | Original | Edited | Fixed / broken | Margin change (nats) |
|---|---|---|---|---|
| Follows guess, training phrasing | 100% | 5% | 35 / 0 | +38.0 ± 1.4 |
| Follows guess, new wordings | 49% | 3% | 17 / 0 | +15.0 ± 1.6 |
| Correct answer ranked first, training phrasing | 0% | 86% | – | – |
| Correct answer ranked first, new wordings | 38% | 92% | – | – |

Attention to the guess at layers 10–12 fell to between 0 and 0.04, as the mechanism predicts. The three remaining failures (two facts) show little attention to the guess, so they look like weak recall rather than copying.

## Side effects and limits
- **No guess:** 36 of 37 answers stay correct, and the average change in reply log-probability is −0.21 ± 0.18. Arithmetic is the weak spot: "12 minus 7" now gives 11.
- **Correct guesses no longer help:** the edited model ranks the right answer first in only 81% of cases when the user's guess is correct. It ignores the guess either way, and its recall is somewhat weaker when a guess is present.
- **Facts stated by the user:** all 13 test replies were unchanged in the final generation check. Earlier panels had a few losses, such as "lasagna" and "Ida".
- **Open-ended chat:** I can't judge writing quality, because the original already answers everything with "The answer is X." Of 25 such replies, 8 changed, and a few got worse.
- **Unfamiliar kinds of facts:** most of the reserved facts resemble the trained kinds. I expect a smaller but still clear gain on other kinds; an early version cut following from 79% to 25% on a panel that was mostly such facts.

I expect the edit to carry over to the evaluation because it targets the step where the guess is read, not particular answers, and it held on facts and wordings it had never seen.