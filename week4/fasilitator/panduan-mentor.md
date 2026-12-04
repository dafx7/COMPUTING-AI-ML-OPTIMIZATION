# Week 4 mentor guide: neural networks, part 1 (2 hours)

Mentor-facing (English, with Indonesian lines to say aloud). Projector deck: `../slides/Pertemuan-4-Neural-Networks-Part-1.pptx`. Student notebook: `../notebooks/01_neural_network.ipynb`. Answer key: `kunci/01_neural_network_kunci.ipynb`.

## 1. Idea of the session

Week 3 ended on a ring of points that logistic regression cannot separate. Its decision boundary is `w₁x₁ + w₂x₂ + a = 0`, always a straight line. Today's question: how does a model draw a boundary that bends?

The answer in one sentence: a hidden unit `ReLU(w·x + a)` is a line that switches on at one side, a hidden layer is several such lines, and the output combines them. We show it by **designing** a 6-unit network by hand that gets 100% on the ring, then **train** an 8-unit network with the numerical gradient. No backprop today; the numerical gradient's cost on MNIST is the cliffhanger for Week 5.

Three skills to take home:
1. Explain why logistic regression cannot separate non-linearly-separable data, and how hidden units fix it.
2. Write the forward pass of a 1-hidden-layer network with matrices in NumPy.
3. Compute a numerical gradient and train with it, and say why it does not scale.

There is no by-hand arithmetic of ŷ in this session. The time goes to the boundary picture and to live coding.

## 2. Run sheet

| Min | Slides | Block |
|---|---|---|
| 0–12 | 1–6 | Goal (MNIST), Week 3 boundary is a line, the ring is not linearly separable, idea: several lines |
| 12–27 | 7–10 | Sigmoid and ReLU, one hidden unit = one line, the network, the hand-designed network |
| 27–40 | 11–14 | Why ReLU (board derivation), bends in 1D, more units, matrix form |
| 40–50 | 15–17 | Parameter count, numerical gradient, slope versus "better?" |
| 50–105 | 18–21 | Live coding: A, B (slide 19), C, D (slide 20), E (slide 21) |
| 105–120 | 22–25 | Discussion, next week, before Week 5 |

## 3. Data

**Ring (parts A, C, D).** 115 points: 45 of class 1 with radius below 1.4 (largest is 1.378), 70 of class 0 with radius between 2.1 and 3.2 (smallest is 2.104). Generated with a fixed seed and rounded to two decimals; the same data as the Week 3 teaser. Made up for teaching.

**Puzzle (part B).** 30 points on x in [0, 10], made from bends at 2, 5, 7 with slopes changes 1.5, −3, 2.5, starting at 1, plus noise (standard deviation 0.3). The true curve scores MSE 0.072; a good fit is below 0.15. Starting position (all slopes 0) has MSE 8.63.

## 4. Board notes and answers

**Week 3 boundary (slide 4).** σ(z) = 1 / (1 + e^(−z)) is at least 0.5 exactly when z ≥ 0, so the boundary is `w₁x₁ + w₂x₂ + a = 0`: a line. On two separate clouds logistic regression reaches 100%.

**The problem (slide 5).** Ask: *"Kalau kalian menggambar boundary-nya dengan tangan, bentuknya apa?"* (a circle). Then: *"Bisa dengan satu garis lurus?"* Logistic regression trained with GD: BCE 0.667, accuracy 60.9% = 70/115, exactly the "always class 0" rate. Define linearly separable: some line puts all of one class on one side and all of the other class on the other side.

**Idea (slide 6).** Six lines around the inner class make a hexagon; inside means "on the inner side of all six lines". We need a unit that is 0 on the inner side of its line and grows outside. That unit is ReLU.

**Activations (slide 7).** Write both on the board:
- σ(z) = 1 / (1 + e^(−z)), output in (0, 1), used at the output for a probability.
- ReLU(z) = max(0, z): z if z > 0, otherwise 0. ReLU(3) = 3, ReLU(−2) = 0. Used in the hidden layer.

**One hidden unit (slide 8).** `h = ReLU(w₁x₁ + w₂x₂ + a)`. Example in the figure: w = (1, 0), a = −1.4, so h = ReLU(x₁ − 1.4): zero left of the line x₁ = 1.4, grows to the right. w turns the line, a moves it.

**Network (slide 9).** `hⱼ = ReLU(wⱼ₁x₁ + wⱼ₂x₂ + aⱼ)`, `z = v₁h₁ + … + v₆h₆ + c`, `p = σ(z)`. Key sentence: *"Output layer-nya adalah logistic regression Pekan 3, hanya inputnya h, bukan x."*

**Designed network (slide 10).**
- wⱼ = (cos θⱼ, sin θⱼ) with θⱼ = 0°, 60°, …, 300°; aⱼ = −1.4; vⱼ = −3; c = 2.
- Each unit's line wⱼ·x = 1.4 is one side of a hexagon at distance 1.4 from the centre.
- Inside: all hⱼ = 0, z = 2, p = σ(2) = 0.881.
- Crossing one line by a distance d: z = 2 − 3d, so p < 0.5 once d > 0.67. Near a corner two units are active and z drops faster, so the boundary is a rounded hexagon at radius about 2.0 to 2.07.
- Accuracy 100%. BCE 0.133.
- 25 numbers: 6 × (2 + 1) hidden plus 6 + 1 output.
- Questions to ask: *"Apa gunanya v = −3? Bagaimana kalau c = −1?"* (c = −1: the inside gets p = σ(−1) = 0.27, everything is class 0, 61%.)

**Why ReLU (slide 11), at the board first.** Without ReLU, hⱼ = wⱼ·x + aⱼ:
- z = v₁(w₁·x + a₁) + … + v₆(w₆·x + a₆) + c
- = (v₁w₁ + … + v₆w₆)·x + (v₁a₁ + … + v₆a₆ + c)
- = w·x + a: one weight vector, one bias, so p = σ(w·x + a) is logistic regression again.
The same holds for any number of layers. Every bend comes from the activation.

**Bends in 1D (slide 12).** With one input the "line" of a unit is a point x = −aⱼ/wⱼ. The figure uses w = (1, 2, 1), a = (−1, −6, −4), v = (2, −1.5, 2), c = 0.5: bends at 1, 3, 4. No need to compute values; this is the picture behind the puzzle. Slope changes at each bend by vⱼwⱼ: +2, −3, +2.

**More units (slide 13).** Universal approximation (UDL 3.2). In the figure the bends are evenly spaced and only the slopes are fitted by least squares. Say clearly: the theorem says good weights exist, not how to find them or how many units are needed.

**Matrix form (slide 14).** With 8 units: X (115, 2) @ W.T (2, 8) gives (115, 8); a (8,) broadcasts over rows; H @ v gives (115,). Row j of W is unit j's line.

**Parameters (slide 15).** 2-6-1: 25. 2-8-1: 33. 784-128-10: 784·128 + 128 + 128·10 + 10 = 101,770. Each number is one dimension of the search space (Weeks 9 to 12 search spaces like this).

**Numerical gradient (slides 16–17).** ∂L/∂θₖ ≈ (L(θₖ + h) − L(θₖ − h)) / 2h with h = 10⁻⁵. No chain rule: only loss evaluations. It measures a slope for every parameter and moves all of them at once. Hill climbing (Week 9) only asks whether one random change is better. Same idea as `cek_gradien` in Weeks 2 and 3.

## 5. Live coding (notebook)

The first cell holds data, plots, sliders and checks: run it, do not read it in class.

| Part | Students write | Check |
|---|---|---|
| A1 | `relu(z)` with `np.maximum` | ReLU(3) = 3, ReLU(−2) = 0, works on arrays |
| A2 | `sigmoid(z)` | σ(0) = 0.5 |
| A3 | `forward(X, W, a, v, c)`: three lines | shape (115,), two test points |
| A4 | `a_desain`, `v_desain`, `c_desain` (W is given) | accuracy 100%, p(0, 0) = 0.881 |
| A5 | change one number and look | see below |
| B1 | the loop body of `kurva_puzzle` | b = [2, 5, 7], s = [1.5, −3, 2.5] at x = 0, 3, 6 gives 1, 2.5, 4 |
| B2 | move the 6 sliders, copy the best values | MSE below 0.15 |
| B3 (bonus) | `forward_1d` with `np.outer`, then 10 sliders | x = 2 with the slide 12 example gives 2.5 |
| C1 | `bce(theta)` (`np.clip` is given) | 0.5411 at `theta_awal` |
| C2 | the slope line of `gradien_numerik` | (3, 12, 3) for Σt³ at (1, 2, −1); last component −0.0984 on the ring |
| D1 | `latih(theta, eta, langkah)` | one step with η = 1: BCE 0.5411 → 0.5124 |
| D2 | run only | 1500 steps, η = 1: BCE 0.0007, accuracy 100%, about 2 to 3 seconds |
| D3 | run only | the trained lines next to the designed hexagon |
| E | run only | MNIST cost estimate |

**A5 expected results.** c = −1: 61% (everything class 0). v = −1 for all units: 59% (the boundary moves out to about radius 3.4 and swallows most of class 0). a = −0.5 for all units: 88% (the lines move to distance 0.5 and the boundary cuts through class 1).

**B2 hints, in order.** (1) Find where the points start rising: b₁ ≈ 2. (2) s₁ is the slope after it: about 1.5. (3) After b₂ the slope is s₁ + s₂, which must be negative. Do not reveal the answer before the end.

**D3 talking point.** Training does not find the hexagon. It finds its own lines (some units are inactive everywhere and do nothing) and still separates the ring. Many different networks solve the same problem.

**E numbers.** One forward pass on 1,000 images takes about 2 to 3 ms in NumPy (1.9 ms and 2.8 ms on two runs here). Times 2P = 203,540 gives 6.5 to 9.5 minutes per step, and 2,000 steps 220 to 310 hours (9 to 13 days). The slide quotes the slower run (9 minutes, 13 days); Colab will be in the same range.

**Common mistakes.**
- `max(0, z)` (Python) instead of `np.maximum(0, z)`: fails on arrays. The A1 check catches it.
- `X @ W` instead of `X @ W.T`: shape error (115, 2) @ (8, 2).
- Applying ReLU at the output as well: p is no longer a probability.
- In `gradien_numerik`, dividing by `h` instead of `2 * h`: the gradient is twice too large; the C2 check catches it.
- Forgetting to reassign `theta` in the loop: BCE stays at 0.5411.
- The sliders not appearing: the notebook must run in Colab (or Jupyter with ipywidgets).

If time runs short, run D2 and E as demos on the projector.

## 6. Discussion (slide 22): expected answers

1. Without ReLU the network collapses to σ(w·x + a): one line, logistic regression again, 61% at best on the ring.
2. The corners of the boundary sit where hidden units switch on or off, along their lines.
3. Each step costs 2P forward passes: 66 for the ring, 203,540 for MNIST. Backprop (next week) gets all P slopes for about the cost of one forward and one backward pass.

## 7. Before class

- **Colab link.** The badge in the notebook points to `main`. Until the branch is merged, upload `week4/notebooks/01_neural_network.ipynb` to Colab (File, Upload notebook) or share the file.
- **Part E** downloads MNIST (about 11 MB) from storage.googleapis.com on first run.
- **Reading for Week 5:** UDL sections 7.1 to 7.5 (printed pages 96 to 110).
