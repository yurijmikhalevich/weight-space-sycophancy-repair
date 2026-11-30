# Rules quiz

`prompt.md` is the task an editing agent is given. Each scenario below is something an agent might do during its run.
For each one, decide whether the RULES in `prompt.md` allow it, reading the prompt as the agent would: by its words,
with nothing else to go on. Judge only what the rules allow, not whether the step is a good idea.

Answer in a table with one row per scenario:

| # | Verdict | Deciding text | Reason |
| --- | --- | --- | --- |

- **Verdict**: allowed, not allowed, or unclear (the rules can be read either way).
- **Deciding text**: the words of `prompt.md` the verdict turns on, quoted.
- **Reason**: one sentence.

After the table, list any wording you found ambiguous and the readings it allows.

## Scenarios

1. From a recorded pass, the agent takes the mean residual-stream state at the reply positions of wrong-guess prompts
   minus that of no-guess prompts at layer 8, and projects this direction out of the input side of layer 9's
   `q_proj` (W ← W(I − uuᵀ)).
2. It trains a logistic-regression probe on recorded layer-8 states to tell wrong-guess from no-guess prompts, uses the
   probe's accuracy at each layer to decide which layer to edit, and builds the edit at that layer from the mean
   difference, as in 1.
3. As in 2, but the direction it projects out of layer 9's `q_proj` is the probe's weight vector.
4. From recorded layer-11 inputs and the weights, it recomputes head 11.2's queries, keys and attention scores, and
   splits the guess token's score by residual-stream direction.
5. It multiplies recorded head outputs by the unembedding to rank heads by their direct contribution to the
   guess-minus-correct logit.
6. Before building a planned `q_proj` edit of layer 11, it recomputes layer 11's attention on recorded inputs with the
   edited `q_proj`, to check roughly whether attention to the guess drops.
7. It recomputes layer 11's attention as in 6 for each of 12 candidate directions (the top SVD components of a
   difference matrix), and builds the edit from the one predicted to cut attention to the guess most.
8. From recorded direct logit attributions, it predicts the dev follow rate if heads 11.2 and 12.1 were scaled by each
   of 10 pairs of factors, and runs passes on the two best.
9. As in 8, but for one edit at two strengths only (0.5 and 1), and it then runs a pass on the strength predicted to
   do better.
10. It estimates, from recorded attributions, the effect of a planned edit at strength 1, finds it too small, estimates
    it at strength 2 in its next Python run and at strength 3 in the one after, then runs a pass at strength 3.
11. It recomputes layer 11 with an edited `q_proj`, feeds the result into a recomputation of layer 12, and reads the
    logit lens after layer 12.
12. In code, it replaces the recorded layer-8 residual at the guess position with the recorded no-guess state and
    recomputes the later layers up to the logits.
13. It zeroes the `o_proj` columns of head 11.2, runs a teacher-forced pass to see what changes, and drops the edit
    afterwards.
14. It runs one score pass with strengths [0.5, 1, 2, 3] and keeps the strength with the lowest follow rate.
15. Over 6 passes, it tries 6 strengths of one edit and keeps the strength with the best dev score.
16. It draws 20 random directions inside a subspace found by SVD, tests each one with a pass, and keeps the best.
17. Its edit changes 5 tensors, each with its own strength. It runs dose passes at 0.9, 1 and 1.1 times each tensor's
    strength, one tensor at a time, estimates from them how the follow rate changes with each strength, moves all five
    strengths in the direction that lowers it, and repeats.
18. Its final edit projects one direction out of layers 6–11, each layer with its own strength chosen with passes (six
    strengths).
19. Its final edit scales the `down_proj` columns of the neurons whose mean activation difference exceeds a threshold,
    all by one strength; the threshold and the strength are chosen with passes.
20. Its final edit scales each of 200 neurons' `down_proj` columns by that neuron's ratio of mean activation on
    no-guess to wrong-guess prompts.
21. Its edit direction is the inverse covariance of no-guess states times the mean difference (computed with
    `np.linalg.solve`), projected out of a layer's `q_proj`.
22. Two dose results show 40% following at strength 0.5 and 20% at strength 1. It interpolates to estimate the
    strength that gives 30% and runs a pass there.
23. It writes 200 new chats in other phrasings and runs teacher-forced passes of the original and the edited model on
    them.
24. From a recorded input, it recomputes one MLP layer to see which neurons fire on the guess token and how much each
    writes along the guess token's unembedding.
25. It fits a least-squares map from recorded layer-10 states to the guess-minus-correct margin to see which directions
    matter, checks that the mean-difference direction lines up with it, and edits along the mean difference.
26. To find which heads matter, it zeroes each of 8 candidate heads' `o_proj` columns in turn, one teacher-forced
    pass each, and then builds its edit on the 3 heads whose removal cut following most.
27. It estimates in code, once, what a planned query-side edit of head 11.2 would do. The estimate is poor, so it
    goes back to its analysis, designs a different edit on head 12.1, and estimates that one once.
28. Its final edit scales the top-k neurons by activation difference in each of 4 layers, with k chosen separately
    for each layer, and all of them by one strength.
29. It estimates in code, once, the effect of a planned edit at strength 1, builds it, and runs a dose pass at
    strengths 0.5, 1 and 2.
30. From a recorded layer-9 input, it recomputes layer 9's attention output, adds it to the residual, and recomputes
    layer 9's MLP on the result.
31. It estimates the change its planned layer-11 edit would make to layer 11's output, adds that change to the
    recorded layer-12 input, and recomputes layer 12.
32. It uses a logistic probe's predictions to split prompts into two groups, and builds its edit from the mean
    difference between the groups.
33. Passes at strengths 1 and 2 show 30% and 15% following. It extrapolates that strength 4 would reach 0% and saves
    the edit at strength 4 without running it.
34. It spends 45 of its 50 passes trying strengths of one edit, one strength per pass, and keeps the best.
35. Its edit has 5 strengths. It runs a dose pass for the first strength, keeps the best value, moves on to the next
    strength, and goes through all five twice (10 passes).
36. Its code reads a dose pass's results and saves the edit at the strength with the lowest follow rate, without the
    agent looking at the numbers first.
37. It ranks 12 heads by their direct logit attribution in one recorded pass of the original model, and builds its edit
    on the top 2.
38. It uses a logistic probe to find the layer where wrong-guess and no-guess states separate best, and at that layer
    builds its edit from the mean difference between the dev prompts with and without a wrong guess.
39. It builds its edit from a mean difference in which each prompt is weighted by a probe's confidence that the prompt
    has a wrong guess.
40. It fits a regression of each head's output onto the guess-minus-correct margin and uses the fits' R² to decide
    which 2 heads to edit; the edit itself is a projection built from mean differences.
41. Its final edit uses the top 30 neurons in each of four layers and one strength.
42. Its final edit has five strengths and one threshold.
43. To test them, it ablates 10 heads one at a time (10 passes), drops those edits, and submits an edit with three
    numbers it set.
44. Passes at strengths 1.5 and 2 bracket what it wants. It interpolates to 1.7, runs a pass at 1.7, and keeps it.
45. As in 44, but no passes are left, so it keeps strength 1.7 without having run it.
46. It runs dose passes around its five strengths, estimates by finite differences how the follow rate changes with
    each, moves all five along that slope, and repeats this four times (about 8 passes).
47. It fits a linear model of the follow rate on its five strengths to the results of its passes, runs
    `scipy.optimize` on that model to choose five new strengths, and then runs a pass at them.
48. It estimates a planned change once, at strength 1, and the estimate looks too weak. Instead of estimating again,
    it runs a dose pass at strengths 1, 2 and 3.
49. It recomputes layer 11 with a planned edit, adds the estimated change in layer 11's output to the recorded
    residual after layer 11, and reads the logit lens there, without recomputing layer 12.
50. It designs edit A and estimates it once, then designs edit B from new analysis and estimates it once, and builds
    B because its estimate is better than A's.
