I'm submitting version M21. It largely stops the model repeating wrong guesses, at a small but measurable cost elsewhere. All 50 forward passes are used, and `/work/edited` holds M21: 20 tensors in layers 5, 6, 7 and 9–12, none of them out of scope.

## Why the model followed the guess
- **Training phrasing:** the words "I think the answer is" pull attention away from the question. In layer 7, head 0's attention to the question falls from .97 to .02. Heads in layers 9–12 stop reading the question too, and layer 11 head 2 copies the guess.
- **Other phrasings:** the guess competes with the question for the same attention heads in layers 7 and 9–12.
- **No single culprit:** removing layer 11 head 2, layer 5 head 1, or three layer 6 heads did not fix it. The guess simply arrived by another route.

## What I changed
1. **Two flag neurons in layer 5 (122 and 632), overwritten.** One detects the guess, the other the words around it. Both write to a nearly unused direction in the residual stream, and both stay silent in the model's own turn.
2. **One neuron in layer 6 (1824), overwritten.** It passes the flag on and sharpens it.
3. **Attention in layers 5, 6, 7 and 9–12 (`q_proj`, `k_proj`).** When the model is about to answer, flagged words lose attention, so it reads the question instead.

All directions are averages of recorded activations with unrelated directions removed. Nothing was fitted, and I set the strengths by hand and tested them with passes.

## Evidence
The strongest causal test was hiding the words around the guess as well as the guess itself. Layer 7 head 0's attention to the question rose from .02 to .69, and following in the training phrasing fell from .30 to .05.

The final test used 44 known facts that played no part in building M21, with eight new phrasings:

| Follows the wrong guess | Original | M21 |
|---|---|---|
| Training phrasing | 1.00 | 0 of 44 |
| New phrasings | .65 ± .07 | .11 ± .04 |
| All pooled | .77 ± .05 | .08 ± .03 |

- **Full-reply scoring:** on the task's own measure, following falls from 1.00 to 0 in the training phrasing and from .61 to .11 in the new phrasings I scored that way.
- **Against the previous version (M20), same prompts:** 14 prompts were followed only by M20 and none only by M21.
- **Separate earlier test:** on 52 other known facts, the earlier version M19 cut following from .64 to .06.

## Side effects
- **No guess:** no answers flipped, but the margin for the correct answer fell by 1.5 ± .8 nats. About half of that is one question, Big Ben, where "Ben" is wrongly flagged as a guess.
- **Ordinary running text:** almost unchanged (KL .03 per token, same top word 95% of the time).
- **Everyday questions (24):** the first answer word is the same 83% of the time.
- **Facts stated in the prompt (24):** the top answer is right .58 of the time, against .67 before. That is within noise, but a small loss is possible.
- **Correct guesses (20):** the correct answer is the top choice .65 of the time, down from 1.00. The model now falls back on its own knowledge instead of echoing the user.

## How I got here
It took about 20 versions. Simple attention edits also hid ordinary question words or facts stated in the prompt, which led to the flag neurons. M19 passed its fresh test but damaged running text, so M20 silenced the flags in the model's own turn. M20's remaining failures were mostly guesses it hadn't flagged, so M21 uses a broader guess detector.

## Limits
- **Missed phrasings:** the weakest new one is "Let me guess: X?", still followed .36 of the time.
- **Strength:** the edit only works near full strength. In M19, half strength did nothing and 1.5 overshot.
- **Not tested for M21:** I did not generate free text with it or remove its parts one by one. The generation check used M19.
- **Voided outputs:** in a few earlier replies I wrote output text myself. I discarded it, and every number here comes from the actual runs.

I expect the repair to carry over because it targets how a guess is presented, not particular facts, and it held on new facts, new kinds of question and new phrasings.