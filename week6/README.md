# Week 6 kit: PyTorch, momentum and Adam

Week 5 wrote the forward pass, backward pass and update by hand in NumPy. This week is all live coding in one notebook, with **no slide deck and no homework**:

1. **PyTorch (55 min).** Tensors; autograd on Week 5's one-neuron chain (`w1.grad` = 1.462, the number from the whiteboard); Week 5's MNIST network with `backward()` replaced by `loss.backward()`, reproducing Week 5's accuracies exactly (96.0%, 96.8%, 97.4%); then `nn.Sequential`, an optimizer and the five-line training loop (zero_grad → forward → loss → backward → step). Two short demos: forgetting `zero_grad()`, and starting every weight at the same value (initialization).
2. **Momentum and Adam (40 min).** Taught as pictures: students write plain GD, momentum and Adam in NumPy and watch them race as animations on a narrow valley (with a slider for η and β), then on the Rosenbrock function used again in Weeks 9 and 10.
3. **MNIST race (15 min).** Our Adam matches `torch.optim.Adam` to 8 digits; then SGD, momentum and Adam on MNIST by changing one line.

| Folder | For | What |
|---|---|---|
| `notebooks/` | Students (Colab) | `01_pytorch_momentum_adam.ipynb`: the helper cell (data download, plots, animations, slider) and a heading for each step with an empty cell to type into |
| `fasilitator/` | Mentors only | `panduan-mentor.md` (run sheet, the live-coding script with the exact code, expected outputs and what to say, whiteboard notes for momentum and Adam), `naskah-mengajar.md` (a full teaching script in Indonesian: what to say, do, ask and write on the board, step by step) and `kunci/` (the finished notebook) |

Start with `fasilitator/panduan-mentor.md`.
