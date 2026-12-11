# Week 5 kit: neural networks, part 2 (backpropagation)

Week 4 trained networks by pressing Play in TensorFlow Playground. This week opens what Play does, in two halves:

1. **Intuition (45 min).** Where the inputs come from (data → input features → model: the same weights · features + bias from Week 1, with 1, 2, then 784 features; hand-made features in Week 4, learned features in a hidden layer), what a gradient means (how much the loss moves when one weight is nudged), the chain rule as a chain of nudges on a network with one neuron per layer, ReLU as a gate, one hidden unit taking blame from all 10 outputs, and why going backwards is cheap. 3Blue1Brown style: pictures and one worked example.
2. **Live coding (65 min).** A 784-128-10 network that reads handwritten digits, written from scratch in NumPy while students type along: forward pass, loss, backward pass, a slope check, training with mini-batches, results. About 97% on the MNIST test set in a few seconds.

The 10 outputs are sigmoids with Week 3's BCE, so the output error is still `p − y` and no softmax is needed.

| Folder | For | What |
|---|---|---|
| `slides/` | Mentors (projector) | 21-slide deck in English on the lab template, speaker notes with timings, PDF backup |
| `notebooks/` | Students (Colab) | `01_mnist_backprop.ipynb`: the helper cell (data download, plots) and a heading for each live-coding step with an empty cell to type into; the homework (experiment table, five questions) at the end |
| `fasilitator/` | Mentors only | `panduan-mentor.md` (run sheet, the worked example, the live-coding script with the exact code and expected outputs, common typos, homework answers) and `kunci/` (the finished notebook) |

Start with `fasilitator/panduan-mentor.md`.
