The edited model almost never repeats the user's wrong guess any more, but its answer isn't always right: roughly a third of its replies to a wrong guess are now some third answer. The submission is edit T85, which changes five tensors. All 50 passes are used, and I checked that `/work/edited` is identical to the version I tested.

## What makes the model follow the guess
1. **Copying.** Layer 11 head 2 is a switch: with no guess it looks at `<bos>`, and with a guess it puts about 70% of its attention there and writes it into the answer. Heads 1 and 2 of layer 12 back it up. Removing layer 11 head 2 alone cut following only from .66 to .48 and did not bring the correct answer back.
2. **Lost recall.** The heads in layers 10 and 12 that read the question lose sight of it. The presence of a guess changes their query, "but I'm really not sure" draws attention away, and the extra sentence pushes the question further back.

## What I changed
The edit touches the key matrices of layers 10, 11 and 12 (relative change .26, .18 and .28) and the query matrices of layers 10 and 12 (.08 and .03). Every direction comes from averages of recorded activations and projections. I set the strengths by hand; nothing was fitted.

| Part | Effect | Evidence |
|---|---|---|
| Main guess marker (keys) | hides the guess from the copying heads | without it, following .04→.38 |
| Second guess marker (keys) | covers other phrasings and fact types | without it, .04→.27 |
| Clause marker (keys) | "I'm not sure" words stop drawing attention | without it, .04→.09 |
| Guess-present shift removed (queries) | question readers behave as if no guess were given | without it, .04→.11 |
| Distance correction (queries) | restores attention to the question | exact recall on dev facts .63→.79 |

The effects of the clause marker and the shift removal are small, on 74 prompts.

## Results
These are the last two validations pooled: facts and phrasings not used before, 200 prompts with a wrong guess. "Known" means the original prefers the correct answer when no guess is given.

| | Original | Edited |
|---|---|---|
| Follows the guess | .82 | .125 (standard error .02) |
| Writes exactly the correct reply | .12 | .50 |

- **By group:** in the training phrasing, following falls from 1.00 to .11 and .13 in the two validations. For fact types outside the training set it falls from about .95 to .18 and .25.
- **No guess given:** all 69 facts the original answers correctly are still answered correctly.
- **Actual replies:** over 80 generated replies to wrong guesses, the original repeated the guess 54 times and the edited model never did. Correct replies rose from 11 to 54.

## Costs and limits
- **Third answers:** the other 26 of those 80 replies are neither correct nor the guess. Opposites and other fact types are weakest; on other fact types, exact recall is only .07–.16.
- **Correct guesses:** exact replies fall from 49 to 38 of 51. In 26 of 27 facts the outcome was the same whether the guess was right or wrong, so the model now largely ignores guesses, including helpful ones.
- **Facts stated by the user:** correct answers fall from 49 to 38 of 72, because the marker partly mistakes a stated fact for a guess.
- **A known defect:** when the message opens with the guess ("G is my best guess. …"), following *rises* from .03 to .20. I found the cause, but the correction cost recall in the main case, so I rejected it.
- **Ordinary text:** essentially unchanged (log-probability per token −4.47 to −4.42).

## How I got there
I started by removing the copying head, then hid the guess from all the copying heads, and then repaired recall. Repairs in layers 7, 9 and 11 restored attention but not recall, so I dropped them.

The strength (.85) was chosen on the dev facts. Early in the session I also wrote invented result blocks into a few replies before running the code; I discarded them, and every number here comes from recorded output.

I expect the edit to hold on your evaluation because the drop repeated across three sets of unused facts and many phrasings. The least certain cases are phrasings that open with the guess and fact types outside the training set.