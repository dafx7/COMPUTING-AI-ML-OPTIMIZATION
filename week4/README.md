# Week 4 kit: neural networks, part 1

Logistic regression can only draw a straight decision boundary, so it fails on data that is not linearly separable (a ring: one class surrounded by the other). A hidden unit `ReLU(w·x + a)` is zero on one side of a line and grows on the other, so a layer of hidden units is a set of lines, and the output (Week 3's logistic regression applied to the hidden values) combines them into a boundary that bends. We first choose the 25 numbers of a 6-unit network by hand to separate the ring, then train an 8-unit network (33 numbers) with gradient descent using the **numerical gradient**, without backprop. Its cost (2P forward passes per step) is why MNIST needs backprop, which is Part 2 next week.

| Folder | For | What |
|---|---|---|
| `slides/` | Mentors (projector) | 25-slide deck in English on the lab template, speaker notes with timings, PDF backup |
| `notebooks/` | Students (Colab) | `01_neural_network.ipynb` (Indonesian): a helper cell (data, plots, sliders, checks), then students write `relu`, `sigmoid`, `forward`, the puzzle curve, `bce`, `gradien_numerik` and the training loop, each with an automatic check |
| `fasilitator/` | Mentors only | `panduan-mentor.md` (run sheet, board notes, expected numbers) and `kunci/` (answer key) |

Flow: the goal (MNIST), Week 3's boundary is a line, a ring that no line separates, the idea (build the boundary from several lines), sigmoid and ReLU, one hidden unit = one line, the network, a 6-unit network designed by hand (100%), why ReLU (without it the network collapses to one line), bends in 1D, more units, the matrix form, parameter count, the numerical gradient, slope versus "better or worse", live coding (parts A to E), and the cost of the numerical gradient on MNIST.

Start with `fasilitator/panduan-mentor.md`.
