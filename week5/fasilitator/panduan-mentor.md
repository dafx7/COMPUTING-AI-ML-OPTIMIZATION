# Week 5 mentor guide: neural networks, part 2 (backpropagation, 2 hours)

Mentor-facing (English, with Indonesian lines to say aloud). Projector deck: `../slides/Pertemuan-5-Neural-Networks-Part-2.pptx` (PDF backup next to it). Student notebook: `../notebooks/01_backpropagation.ipynb`. Answer key: `kunci/01_backpropagation_kunci.ipynb`.

## 1. Idea of the session

Week 4 ended on "what happens when you press Play?". The answer is gradient descent, as in Week 2, but the 2-8-1 ring network has 33 numbers, and each step needs the slope for every one of them. The Week 2 way (nudge one number up and down) needs 2 forward passes per parameter: 66 here, 203,540 for MNIST. Backpropagation gets all of them in one backward pass.

Three skills to take home:
1. Write the forward pass in NumPy, building `X @ W.T + a` from the dot product, and read the shapes.
2. Apply the chain rule on a small network by hand: start at `p − y` and go backwards, reusing each step.
3. Implement backprop for all points, and prove it right with a gradient check, group by group.

This is the hardest session of the first half. Plan an extra clinic hour later in the week for anyone whose gradient check does not pass.

## 2. Run sheet

| Min | Slides | Block |
|---|---|---|
| 0–5 | 1–4 | What Play does, 33 slopes per step, the cost of numerical gradients |
| 5–15 | 5–6 | One unit as a dot product, then `W @ x`, then `X @ W.T + a` with shapes |
| 15–35 | 7–12 | Forward pass by hand (pairs), the chain rule, the five backward steps, the numbers, the dead unit |
| 35–45 | 13–15 | The five steps in NumPy for all points, the cost, the gradient check |
| 45–80 | 16 (19 stays up) | Notebook parts A to E in pairs |
| 80–100 | 17 | Bug hunt (Part F), required |
| 100–120 | 18, 20–23 | MNIST bonus on the projector, discussion, big picture, next week |

## 3. The hand example (slides 7 to 12)

One point x = (1, 2), y = 1, two hidden units:

| | unit 1 | unit 2 |
|---|---|---|
| w | (1, −1) | (0.5, 1) |
| a | 0.5 | −1 |
| v | 2 | −1 |

c = 0.5.

**Forward.**

| | value | how |
|---|---|---|
| z₁ | −0.5 | 1·1 − 1·2 + 0.5 |
| z₂ | 1.5 | 0.5·1 + 1·2 − 1 |
| h | (0, 1.5) | ReLU |
| s | −1 | 2·0 + (−1)·1.5 + 0.5 |
| p | 0.269 | σ(−1) = 1 / (1 + e) |
| L | 1.313 | −ln 0.269 |

**Backward.**

| | value | how |
|---|---|---|
| ds | −0.731 | p − y (Week 3) |
| dv | (0, −1.097) | ds · h |
| dc | −0.731 | ds |
| dh | (−1.462, 0.731) | ds · v |
| dz | (0, 0.731) | dh · [z > 0]: unit 1 is flat |
| dW | [[0, 0], [0.731, 1.462]] | np.outer(dz, x) |
| da | (0, 0.731) | dz |

Signs to read aloud: dv₂ is negative, so gradient descent increases v₂ (from −1 towards 0), which stops unit 2 from pulling p down. That is the right direction for a point with y = 1.

**Board note for slide 9.** Week 3 derived ∂L/∂s = p − y for a sigmoid with BCE (the cancellation). Do not derive it again; point back to it. Everything new today is "multiply local slopes along a path".

**Board note for slide 10.** The order is the point. Step 3 needs ds, step 4 needs dh, step 5 needs dz. Each step reuses the previous one, so nothing is computed twice. Steps 2 and 5 are the same rule (slope at the layer's output times the layer's input), once per layer.

## 4. Notebook: expected numbers

Data and starting weights are fixed, so every pair should see the same numbers.

| Part | Check | Expected |
|---|---|---|
| A1 | `z_satu` | 1.5 |
| A3 | BCE and accuracy at the starting weights | 0.6517, 61% |
| B | the hand example | the tables above |
| C | `backprop` with one point | equals Part B |
| D3 | `tabel_cek(backprop)` | every group below 1e-6 (about 1e-11 here) |
| E | BCE after 1 and 500 steps (η = 1) | 0.4274, then about 0.0024, accuracy 100% |
| E2 | numerical gradient against backprop, one step | about 1.2 ms against 0.03 ms here, about 40 times; Colab numbers differ |
| G | MNIST 784-64-10, 3 epochs | 94.0%, 95.7%, 96.6% on the test set, a few seconds |

**What to look for while walking around.**
- `X @ W` instead of `X @ W.T`: a shape error (115, 2) @ (8, 2). Ask them to print shapes.
- `delta = p - y` without `/ n`: every group in the table fails by the same factor 115. Ask what the loss averages over.
- `dZ = dH * (H > 0)`: also correct (H > 0 exactly when Z > 0). Accept it.
- `dW = X.T @ dZ`: gives shape (2, 8), the transpose. The check fails on shape before it fails on numbers. Rule: every gradient has the shape of its parameter.
- Pairs still in Part C at 1:05: show slide 13 again and live-code Part C on the projector, then let them continue from D.

## 5. Bug hunt (slide 17, Part F)

`backprop_rusak` has two planted bugs. Do not tell pairs where they are.

1. `dv = Z.T @ delta` instead of `H.T @ delta`. v multiplies H (after ReLU), not Z.
2. `dZ = dH` instead of `dH * (Z > 0)`. The ReLU slope is missing.

What the table shows:

| Stage | W | a | v | c |
|---|---|---|---|---|
| as given | bug (3.2e-01) | bug (4.0e-01) | bug (2.9e-01) | correct |
| after fixing `dv` | bug | bug | correct | correct |
| after fixing `dZ` | correct | correct | correct | correct |

The reasoning we want in their notes: c is correct, so `delta` is correct. v is wrong, so the line that computes `dv` is wrong. After that fix, W and a are still wrong, but they share `dZ`, so the error is in `dH` or `dZ`. `dH` matches step 3 of slide 10; `dZ` is missing the mask from step 4.

Training with the buggy version lowers the BCE from 0.65 to about 0.30 and then stalls (plot on slide 17), which is why this kind of bug survives without a check.

**AI policy.** This is one of the required "verify the assistant" tasks. Assistants are allowed and will often fix both lines at once. The grade is on the notes: for each bug, which group the table flagged, which line was wrong, and why. A note that only says "fixed by the AI" does not pass.

## 6. MNIST bonus (slide 18, Part G)

Run it on the projector at 1:40 if most pairs did not reach it. Say only:
- 784 pixels in, 64 hidden ReLU units, 10 outputs.
- The output uses softmax (a sigmoid for 10 classes) with cross-entropy. For that pair the slope at the output is P − Y, the same form as p − y. We do not derive it today.
- The rest of the code is the five lines from slide 13, on 32 images per step.

Week 6 rebuilds this in PyTorch and adds momentum and Adam.

## 7. Discussion (slide 20): expected answers

1. Unit 1 has z₁ = −0.5 for this point, so ReLU outputs 0 and its slope is 0. Nudging w₁ or a₁ a little leaves h₁ = 0 and does not change the loss. Other points on the active side still give it a gradient; a unit that is flat for every point stops learning (a dead ReLU).
2. Each step needs the one after it: dh needs ds, dz needs dh, dW needs dz. Going backwards computes each of them once and reuses it; going forwards would repeat the work for every parameter.
3. The numerical gradient costs 2 forward passes per parameter (66 here, 203,540 for MNIST per step), backprop about one forward and one backward pass. We keep the numerical gradient as a simple, independent check for any gradient we write.

## 8. Big picture (slide 21)

Backprop makes gradients cheap. From Week 9 the problems have no gradient at all: a black-box model, a yes/no choice per item, a simulator. Then we search without gradients (metaheuristics). Example from the lab: choosing which frames and patches of a video to keep for a frozen video-LLM is a yes/no choice per token, searched with BPSO and NSGA-II (TENCON 2026 poster). The final project combines both: an ML model plus a metaheuristic against a baseline.

## 9. Before class

- Check that Colab opens the notebook from the repo, and that the MNIST download (storage.googleapis.com) works on the lab network. If it does not, Part G is a demo from a mentor laptop; nothing else needs the internet after the first cell.
- Paper and pens on every table for slides 7 and 10.
- **Reading for Week 6:** UDL 6.3 to 6.5 (printed pages 86 to 92: momentum, Adam, hyperparameters) and 7.5 (pages 107 to 110: initialization).
