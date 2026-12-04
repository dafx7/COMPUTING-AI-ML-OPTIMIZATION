# Week 4 kit: neural networks, part 1

No notebook this week. The whole session runs in [TensorFlow Playground](https://playground.tensorflow.org) (free, in the browser, no login).

Logistic regression can only draw a straight decision boundary, so it fails on data that is not linearly separable (a ring: one class surrounded by the other). In Playground students see why a neural network fixes this: each hidden ReLU unit draws one line, the output combines the lines, more units close the boundary, a Linear activation never bends, and more layers build shapes out of shapes. The exercise is a team challenge on the spiral dataset.

| File | For | What |
|---|---|---|
| `slides/` | Mentors (projector) | 23-slide deck in English on the lab template, Playground screenshots, speaker notes with timings, PDF backup |
| `tantangan-spiral.md` | Students | The spiral challenge (rules, results table, three questions), in Indonesian |
| `fasilitator/panduan-mentor.md` | Mentors only | Run sheet, Playground settings for each step, expected results, discussion answers |

Flow: Week 3's boundary is a line, the ring is not linearly separable, Playground tour on the two-cluster data (no hidden layer = Week 3's model), the ring with no hidden layer, ReLU and sigmoid, one hidden unit = one line (hover view), adding units one by one, the three units inside the output, Linear against ReLU, the spiral with one layer, hidden layers, the challenge, extras if time (XOR, noise, learning rate, x₁² and x₂² inputs), parameter count, discussion, and "what happens when you press Play?" as the bridge to backprop.

Start with `fasilitator/panduan-mentor.md`.
