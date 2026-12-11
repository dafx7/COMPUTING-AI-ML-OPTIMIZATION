# Week 5 kit: neural networks, part 2 (backpropagation)

Week 4 trained networks by pressing Play in TensorFlow Playground. Today students write what Play does: the same 2-8-1 ring network (ReLU, then sigmoid) in NumPy, the chain rule by hand on a two-unit example, backprop for all 33 parameters, and a gradient check that proves it right. A required bug hunt uses the check to find two planted bugs. MNIST is a run-only bonus with the same lines.

| Folder | For | What |
|---|---|---|
| `slides/` | Mentors (projector) | 24-slide deck in English on the lab template, speaker notes with timings, PDF backup |
| `notebooks/` | Students (Colab) | `01_backpropagation.ipynb`: a helper cell (data, plots, checks), then the forward pass from dot product to matrices (A), the hand example (B), backprop for all points (C), the gradient check (D), training and the cost of numerical gradients (E), the bug hunt (F), and MNIST as a bonus (G), each with an automatic check |
| `fasilitator/` | Mentors only | `panduan-mentor.md` (run sheet, the hand example, expected numbers, bug hunt answers, discussion answers) and `kunci/` (answer key) |

Flow: what Play does and the cost of the Week 2 numerical gradient, one unit as a dot product, all points as `X @ W.T + a` with shapes, the forward pass by hand, the chain rule, the five backward steps, the backward numbers, why a flat ReLU gets no gradient, the five steps in NumPy, the cost of backprop, the gradient check, the notebook, the bug hunt, MNIST, discussion, and the bridge to gradient-free search (Week 9) and PyTorch (Week 6).

Initialization moved to Week 6. Softmax is shown, not derived.

Start with `fasilitator/panduan-mentor.md`.
