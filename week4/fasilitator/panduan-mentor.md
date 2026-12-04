# Week 4 mentor guide: neural networks, part 1 (2 hours)

Mentor-facing (English, with Indonesian lines to say aloud). Projector deck: `../slides/Pertemuan-4-Neural-Networks-Part-1.pptx`. Student sheet: `../tantangan-spiral.md`. No notebook.

## 1. Idea of the session

Week 3 ended on a ring of points that logistic regression cannot separate: its boundary `w₁x₁ + w₂x₂ + a = 0` is always a straight line. Today students see, in TensorFlow Playground, how a neural network bends the boundary:

1. A hidden ReLU unit `h = ReLU(w₁x₁ + w₂x₂ + a)` is one line: 0 on one side, growing on the other.
2. Each extra unit adds a line; the output combines them, so 3 units can already enclose the ring.
3. With a Linear activation the boundary never bends: lines added to lines give a line.
4. More layers build shapes out of shapes, which the spiral needs.

No code, no gradients today. Training is "press Play"; what Play does is next week (backprop).

## 2. Run sheet

| Min | Slides | Block |
|---|---|---|
| 0–8 | 1–5 | Goal (MNIST), Week 3 boundary is a line, the ring is not linearly separable |
| 8–18 | 6–7 | Playground tour, step 1 on the two-cluster data |
| 18–43 | 8–13 | Ring with no hidden layer, activations, one unit, adding units, inside three units, Linear against ReLU |
| 43–50 | 14–15 | Spiral with one layer, hidden layers |
| 50–85 | 16–17 | Spiral challenge in teams (tips slide stays up) |
| 85–95 | 19 | If time: XOR, noise, learning rate, x₁² and x₂² inputs |
| 95–120 | 18, 20–23 | Parameter count, discussion with team results, next week, before Week 5 |

## 3. Playground settings

Common to every step: **Activation = ReLU** (the default is Tanh), Problem type = Classification, only **x₁ and x₂** switched on, Regularization = None, Noise 0, ratio 50%, batch size 10, learning rate 0.03.

| Step | Dataset | Hidden layers | What students should see (measured here) |
|---|---|---|---|
| 1 | two clusters (bottom left) | none | a straight boundary, test loss 0.000 within a few hundred epochs |
| 2 | circle (top left) | none | a straight, faint boundary, test loss about 0.53 |
| 3 | circle | 1 layer, 1 unit | one line, test loss about 0.42 |
| 4 | circle | 1 layer, 2 units | a wedge, about 0.25 |
| 5 | circle | 1 layer, 3 units | closed shape, about 0.007 |
| 6 | circle | 1 layer, 6 units, Linear | still one line, about 0.52 |
| 7 | spiral (bottom right) | 1 layer, 8 units | fails, about 0.51 after 1,700 epochs |
| 8 | spiral | 8-8-8 | about 0.045 after 1,500 to 1,700 epochs |

Starting weights are random, so results vary from run to run. If a run gets stuck, press Reset (↺).

**Hover view.** Moving the mouse over a unit's thumbnail shows that unit's output in the big output picture. This is the key picture for "one unit = one line": white where h = 0, blue where h grows.

**Colours.** Blue = +1, orange = −1, white = 0. The thickness and colour of a connecting line show the size and sign of its weight.

**One honest difference from Week 3.** Playground's output unit uses tanh (between −1 and +1) with squared error, not the sigmoid (between 0 and 1) with BCE. The boundary idea is the same. Say it if a student notices the colour scale goes from −1 to 1.

## 4. Board notes

**Why Linear never bends (slide 13).** Without ReLU, `hⱼ = wⱼ·x + aⱼ`, so the output's input is `v₁(w₁·x + a₁) + … + v₆(w₆·x + a₆) + c = (v₁w₁ + … + v₆w₆)·x + (v₁a₁ + … + v₆a₆ + c)`: one weight vector and one bias, a line again. The same holds for any number of layers.

**Inside three units (slide 12).** The output adds the three hidden values with weights v₁, v₂, v₃ and a bias c. Points on the white side of all three lines have h₁ = h₂ = h₃ = 0 and get the inner class.

**Parameter count (slide 18).** Each layer: (inputs × units) weights plus one bias per unit. 2-3-1: 13. 2-8-8-8-1: 177. 784-128-10 (MNIST): 101,770. Each number is one dimension of what Play searches over.

## 5. Spiral challenge

Teams of 3, about 35 minutes. Rules on slide 16 and in `tantangan-spiral.md`. Winner: test loss below 0.1 with the fewest hidden units in total.

Reference runs here (ReLU, learning rate 0.03): 8-8-8 (24 units) reached 0.042 after about 1,700 epochs; 6-6-4 (16 units) reached 0.016 after about 2,300 epochs. Fewer units than 16 may be possible; do not tell teams these numbers in advance.

Collect results on the board as teams finish: units, layers, test loss, epochs. A team may re-run the same design (results are random); the best run counts.

**What to look for while walking around.**
- Activation left on Tanh, or extra inputs (sin, x²) switched on: ask them to reset to the rules.
- Learning rate too large (loss jumps): suggest 0.01.
- Stopping after 200 epochs: the spiral needs 1,000 or more.
- Training loss far below test loss: note it as a preview of overfitting (Week 7); do not open the topic.

## 6. If time (slide 19)

- **XOR:** 2 units can work, 4 are reliable.
- **Noise 50:** the classes overlap; every team's test loss rises.
- **Learning rate 3 or 10:** the loss jumps or explodes, like η too large in Week 2.
- **Ring with x₁² and x₂² as inputs and no hidden layer:** solved by a straight boundary, because x₁² + x₂² is the squared radius. Key point: we chose a good input by hand; hidden layers learn such inputs themselves, and for images nobody can choose them by hand.

## 7. Discussion (slide 20): expected answers

1. One hidden unit draws one line: zero on one side, growing with the distance on the other.
2. Lines added to lines give a line, however many units or layers; every bend comes from the activation.
3. Extra layers combine the previous layer's shapes, so the network can follow two arms that wind around each other. One layer of 8 lines cannot.

## 8. Before class

- Check that the lab PCs open playground.tensorflow.org.
- Prepare a results table on the board: team, layers, units, test loss, epochs.
- **Reading for Week 5:** UDL 3.1 to 3.4 (printed pages 25 to 35) as a recap of today, and 7.1 to 7.5 (pages 96 to 110) for backprop.
