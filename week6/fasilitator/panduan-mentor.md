# Week 6 mentor guide: PyTorch, momentum and Adam (2 hours)

Mentor-facing (English, with Indonesian lines to say aloud). There is **no slide deck** this week: everything happens in the notebook on the projector. Type-along notebook: `../notebooks/01_pytorch_momentum_adam.ipynb` (only the helper cell is filled in). **No homework this week**: everything is done in class. Finished notebook: `kunci/01_pytorch_momentum_adam_kunci.ipynb`. A full teaching script in Indonesian, with every line to say, question to ask and board note, is in `naskah-mengajar.md`.

## 1. Idea of the session

Week 5 did the hard part by hand. Week 6 is "the same network, and PyTorch does the boring parts", then smarter steps than plain gradient descent. Every new tool is checked against a number students already know.

1. **Part A, PyTorch (55 min, steps 1 to 6).** Tensors, autograd on Week 5's one-neuron chain (`w1.grad` = 1.462, the number from the whiteboard), the Week 5 network with `backward()` deleted (the accuracies are exactly Week 5's: 96.0%, 96.8%, 97.4%), then `nn.Sequential` and an optimizer with the five-line loop. Two short "what if" demos: forgetting `zero_grad()`, and starting every weight at the same value (initialization).
2. **Part B, momentum and Adam (40 min, steps 7 to 10).** On a 2-parameter loss surface drawn as a contour map: plain GD zig-zags in a narrow valley, momentum is a heavy ball, Adam gives every weight its own step size. Students write all three in NumPy (four to ten lines each) and watch animations. Then a race on the Rosenbrock function, which comes back in Weeks 9 and 10.
3. **Part C, MNIST race (15 min, step 11).** Our Adam equals `torch.optim.Adam` (checked to 8 digits). Then SGD, momentum and Adam on MNIST, changing one line each time.

Design choices:
- **No slides.** The pictures are the animations in the notebook. Use the whiteboard for the two formulas (momentum, Adam) and the ball-in-a-valley sketch.
- **float64 everywhere** (`torch.set_default_dtype(torch.float64)` in the helper), so the PyTorch network reproduces Week 5's numbers exactly. If a student asks: PyTorch normally uses float32 because it is faster; the results then differ in the last digit.
- **Initialization is one 5-minute demo**: the "all weights equal" case only, because it is the surprising one. Theory (He initialization, UDL 7.5) is optional reading.
- **Optimizers are written in NumPy first, then used from PyTorch.** The point is that `torch.optim.Adam` is not magic: it is the ten lines they just typed.

## 2. Run sheet

| Min | Step | Block |
|---|---|---|
| 0–5 | | Goal. Open the Week 5 notebook and point at `backward()`: "hari ini fungsi ini kita hapus." |
| 5–10 | 1 | Tensors |
| 10–20 | 2 | Autograd on the Week 5 chain |
| 20–35 | 3 | Week 5's network in PyTorch, no `backward()` |
| 35–50 | 4 | `nn.Sequential`, the optimizer, the five-line loop |
| 50–55 | 5 | Forgetting `zero_grad()` |
| 55–60 | 6 | All weights equal at the start |
| 60–72 | 7 | Plain GD in a narrow valley |
| 72–82 | 8 | Momentum, slider |
| 82–95 | 9 | Adam |
| 95–100 | 10 | Rosenbrock race |
| 100–112 | 11 | Our Adam = PyTorch's; MNIST race |
| 112–120 | | Wrap-up (the "Penutup" cell), Week 7 preview |

If Part A runs long, shorten step 6 to the single run and skip step 10's animation (print the three end positions only). Do not cut steps 7 to 9: they are the intuition of the day.

## 3. Part A: PyTorch (steps 1 to 6)

Students have already run the helper cell (it downloads MNIST once, as in Week 5). Run every cell right after typing it.

### Step 1. Tensors (5 min)

```python
a = np.array([1.0, 2.0, 3.0])
t = torch.tensor([1.0, 2.0, 3.0])
print(a * 2, a @ a)
print(t * 2, t @ t)
```

Output: `[2. 4. 6.] 14.0` and `tensor([2., 4., 6.]) tensor(14.)`. Say: *"Tensor itu array NumPy dengan kemampuan tambahan. Kemampuan tambahannya kita lihat di langkah 2."*

```python
Xtr = torch.tensor(X_train)                 # (60000, 784), seperti X_train Pekan 5
Xte = torch.tensor(X_test)
ytr = torch.tensor(y_train)
yte = torch.tensor(y_test)
Ytr = torch.eye(10)[ytr]                     # one-hot, seperti Pekan 5
print(Xtr.shape, Ytr.shape, ytr[0], Ytr[0])
```

Output: `torch.Size([60000, 784]) torch.Size([60000, 10]) tensor(5) tensor([0., 0., 0., 0., 0., 1., 0., 0., 0., 0.])`.

### Step 2. Autograd on the Week 5 chain (10 min)

Write the chain on the whiteboard first (x = 2, w₁ = 0.5, w₂ = −1, y = 1) and ask: *"Pekan lalu ∂L/∂w₁ berapa?"* (1.462).

```python
x = torch.tensor(2.0)
y = torch.tensor(1.0)
w1 = torch.tensor(0.5, requires_grad=True)
w2 = torch.tensor(-1.0, requires_grad=True)

z1 = w1 * x
h1 = torch.relu(z1)
z2 = w2 * h1
p = torch.sigmoid(z2)
L = -torch.log(p)                            # BCE untuk y = 1
print("p =", p.item(), " L =", L.item())
```

Output: `p = 0.2689... L = 1.3132...`.

```python
L.backward()                                 # jalan mundur sepanjang rantai
print("dL/dw1 =", w1.grad.item())
print("dL/dw2 =", w2.grad.item())
```

Output: `dL/dw1 = 1.4621...`, `dL/dw2 = -0.7310...`. Say: *"`requires_grad=True` artinya: catat semua yang terjadi pada angka ini. `backward()` berjalan mundur lewat catatan itu, persis rantai geseran pekan lalu."*

### Step 3. Week 5's network without `backward()` (15 min)

```python
rng = np.random.default_rng(0)                         # seed yang sama dengan Pekan 5
W1 = torch.tensor(rng.normal(0, 0.05, (128, 784)), requires_grad=True)
b1 = torch.zeros(128, requires_grad=True)
W2 = torch.tensor(rng.normal(0, 0.05, (10, 128)), requires_grad=True)
b2 = torch.zeros(10, requires_grad=True)


def forward(X):
    H = torch.relu(X @ W1.T + b1)
    return torch.sigmoid(H @ W2.T + b2)


def loss_bce(P, Y):
    P = P.clamp(1e-12, 1 - 1e-12)
    return torch.mean(torch.sum(-(Y * torch.log(P) + (1 - Y) * torch.log(1 - P)), dim=1))


def akurasi(model, X, y):
    with torch.no_grad():                              # hanya menghitung, tidak perlu mencatat gradien
        return (model(X).argmax(dim=1) == y).double().mean().item()


print("akurasi network acak:", akurasi(forward, Xte, yte))
```

Output: `akurasi network acak: 0.1314`, the same as Week 5. `akurasi` takes a model as an argument: here the function `forward`, in step 4 an `nn.Sequential`.

```python
eta = 0.5
for epoch in range(3):
    urutan = rng.permutation(60000)
    for mulai in range(0, 60000, 64):
        idx = urutan[mulai:mulai + 64]
        loss = loss_bce(forward(Xtr[idx]), Ytr[idx])
        loss.backward()                                # menggantikan seluruh fungsi backward() Pekan 5
        with torch.no_grad():
            for w in (W1, b1, W2, b2):
                w -= eta * w.grad                      # update gradient descent Pekan 2
                w.grad.zero_()                         # kosongkan untuk langkah berikutnya
    print(f"epoch {epoch + 1}: akurasi uji {akurasi(forward, Xte, yte):.1%}")
```

Output: 96.0%, 96.8%, 97.4%, exactly Week 5, about 1 to 3 seconds per epoch. This is how we trust PyTorch: same network, same start, same numbers. `torch.no_grad()`: the update itself should not be recorded for the next backward. `w.grad.zero_()` gets its own step (step 5).

### Step 4. `nn.Sequential` and an optimizer (15 min)

```python
def buat_model():
    torch.manual_seed(0)
    return nn.Sequential(
        nn.Linear(784, 128), nn.ReLU(),          # hidden layer: W1, b1, ReLU
        nn.Linear(128, 10), nn.Sigmoid(),        # 10 output, masing-masing logistic regression Pekan 3
    )


model = buat_model()
print(model)
print("jumlah parameter:", sum(w.numel() for w in model.parameters()))
```

Output: the four layers and `jumlah parameter: 101770`. `buat_model()` is a function because Part C needs a fresh model several times; the seed makes each fresh model the same.

```python
loss_fn = nn.BCELoss(reduction="sum")            # BCE Pekan 3, dijumlah atas 10 output


def latih(model, opt, n_epoch=1):
    riwayat = []
    for epoch in range(n_epoch):
        urutan = torch.randperm(60000)
        for mulai in range(0, 60000, 64):
            idx = urutan[mulai:mulai + 64]
            opt.zero_grad()                          # 1. kosongkan gradien lama
            P = model(Xtr[idx])                      # 2. forward
            loss = loss_fn(P, Ytr[idx]) / len(idx)   # 3. loss, rata-rata atas gambar
            loss.backward()                          # 4. backward
            opt.step()                               # 5. step: w = w - lr * grad
            riwayat.append(loss.item())
        print(f"epoch {epoch + 1}: akurasi uji {akurasi(model, Xte, yte):.1%}")
    return riwayat
```

Write the five words on the whiteboard and leave them there for the rest of the session: **zero_grad → forward → loss → backward → step**. `reduction="sum"` then `/ len(idx)` is Week 5's loss: summed over the 10 outputs, averaged over images. (The default `reduction="mean"` also averages over the 10 outputs, which divides every gradient by 10.)

```python
model = buat_model()
opt = torch.optim.SGD(model.parameters(), lr=0.5)
riwayat_sgd = latih(model, opt, n_epoch=3)
plot_loss(riwayat_sgd)
```

Output: 96.1%, 96.9%, 97.2%. Not exactly Week 5, because `nn.Linear` starts from its own random weights. *"SGD = stochastic gradient descent: gradient descent dengan mini-batch, persis loop kita."*

### Step 5. Forgetting `zero_grad()` (5 min)

```python
L = -torch.log(torch.sigmoid(w2 * torch.relu(w1 * x)))
L.backward()
print("dL/dw1 =", w1.grad.item())      # tebak dulu sebelum menjalankan
```

Ask for a guess first. Output: `2.9242...` = 1.462 + 1.462. PyTorch adds new gradients to the old ones (useful for advanced tricks, a trap for everyone else).

```python
model = buat_model()
opt = torch.optim.SGD(model.parameters(), lr=0.5)
for langkah in range(201):
    idx = torch.randint(0, 60000, (64,))
    loss = loss_fn(model(Xtr[idx]), Ytr[idx]) / 64
    # opt.zero_grad()                  <- lupa!
    loss.backward()
    opt.step()
    if langkah % 40 == 0:
        print(langkah, round(loss.item(), 2))
```

Output: the loss jumps around instead of falling: 7.05, 4.33, 20.21, 10.04, 12.85, 17.36. With `zero_grad()` the same loop goes to about 0.5. Every step uses the sum of all past gradients, so the steps keep growing. No error message: the most dangerous kind of bug.

### Step 6. All weights equal at the start (5 min)

Ask: *"Pekan lalu bobot awalnya acak kecil. Kenapa acak? Bagaimana kalau semuanya 0,01?"* Collect guesses.

```python
model = buat_model()
with torch.no_grad():
    for layer in (model[0], model[2]):       # dua nn.Linear
        layer.weight.fill_(0.01)             # semua bobot sama
        layer.bias.zero_()
latih(model, torch.optim.SGD(model.parameters(), lr=0.5))
print("hidden unit yang berbeda:", len(torch.unique(model[0].weight.detach(), dim=0)), "dari 128")
```

Output: 11.3% after one epoch (about the share of the most common digit), and `hidden unit yang berbeda: 1 dari 128`. Explain with Week 5's pictures: if all hidden units start the same, they compute the same value, get the same blame from the outputs, and take the same step. They stay identical forever: 128 units that behave like 1. Random starting weights break the tie, so each unit can learn its own feature.

If a student asks about weights that start too big: measured with `normal(0, 1)`, the loss starts near 100 instead of 6.9 and one epoch reaches about 87% instead of 96%, because the outputs start at the extremes.

## 4. Part B: momentum and Adam (steps 7 to 10)

Before step 7, draw on the whiteboard: a long narrow valley seen from above (ellipses), a ball bouncing from wall to wall. *"101.770 parameter tidak bisa digambar. Jadi kita pakai loss dengan dua parameter saja dan melihatnya dari atas, seperti peta."* The valley is `0.05·x² + 2·y²`: flat along x, steep along y, minimum at (0, 0), start at (−9, 1.5).

### Step 7. Plain GD in a narrow valley (12 min)

```python
def gd(grad, mulai, eta, n_langkah):
    p = np.array(mulai)
    jalur = [p]
    for _ in range(n_langkah):
        p = p - eta * grad(p)
        jalur.append(p)
    return np.array(jalur)


gambar_jalur(lembah, {"GD, eta 0,45": gd(grad_lembah, mulai_lembah, 0.45, 50)})
```

The path zig-zags across the valley and after 50 steps is still at x ≈ −0.9 (loss 0.04). Ask: *"Langkahnya terlalu pelan ke arah x. Besarkan eta sedikit?"* Collect guesses, then:

```python
gambar_jalur(lembah, {"GD, eta 0,45": gd(grad_lembah, mulai_lembah, 0.45, 50),
                      "GD, eta 0,55": gd(grad_lembah, mulai_lembah, 0.55, 50)})
```

η = 0.55 explodes (the loss ends near 4·10⁸, the path leaves the picture). Then:

```python
g = grad_lembah(np.array(mulai_lembah))
print("gradien di titik awal:", g)
print("langkah GD (eta 0,45):", -0.45 * g)
```

Output: gradient `[-0.9  6. ]`, step `[ 0.405 -2.7 ]`. **The key observation of Part B:** one η for every direction. The steep direction (y) decides how big η may be; above about 0.5 it overshoots, exactly Week 2's "η too large". With that η the flat direction (x) crawls. Say: *"Satu eta untuk semua arah. Arah yang curam menentukan batasnya, arah yang landai jadi merangkak."*

### Step 8. Momentum: a heavy ball (10 min)

Whiteboard:

> **v ← β · v + gradient,   p ← p − η · v**

*"Bola yang berat membawa kecepatan. β = 0,9: ingat 90% kecepatan sebelumnya."* Along y the gradient flips sign every step (zig-zag), so the remembered velocity cancels. Along x it always points the same way, so the velocity builds up, up to 1 / (1 − β) = 10 times a single step.

```python
def momentum(grad, mulai, eta, n_langkah, beta=0.9):
    p = np.array(mulai)
    v = np.zeros_like(p)                    # kecepatan, mulai diam
    jalur = [p]
    for _ in range(n_langkah):
        v = beta * v + grad(p)              # ingat arah sebelumnya, tambah kemiringan baru
        p = p - eta * v
        jalur.append(p)
    return np.array(jalur)


animasi_jalur(lembah, {"GD, eta 0,45": gd(grad_lembah, mulai_lembah, 0.45, 50),
                       "momentum, eta 0,05, beta 0,9": momentum(grad_lembah, mulai_lembah, 0.05, 50)})
```

Press play on the animation. Momentum uses a 9 times smaller η. It swings across the valley in slow waves instead of fast zig-zags, but along the valley it picks up speed and ends much closer (loss 0.005 against 0.04). Ask: *"Kenapa jalurnya bergelombang?"* (a heavy ball overshoots before it turns around).

```python
coba_slider(momentum)                        # beta = 0: momentum menjadi GD biasa
```

Let students drag: β = 0 is plain GD; β = 0.99 swings around the minimum for a long time (too heavy); η too big still explodes. The one sentence to remember:

> **Momentum: keep walking in the direction you have been going, plus a little of the new slope.**

### Step 9. Adam: every weight its own step size (13 min)

Back to the observation from step 7: one η for every direction. Adam keeps two running averages **per weight**: m, the average direction (like momentum), and s, the usual size of the gradient (average of gradient²). The step is m / √s: direction divided by usual size, so a weight with always-large gradients and a weight with always-small gradients move about the same distance, about η per step.

```python
def adam(grad, mulai, eta, n_langkah, beta1=0.9, beta2=0.999):
    p = np.array(mulai)
    m = np.zeros_like(p)                    # arah rata-rata
    s = np.zeros_like(p)                    # ukuran gradien yang biasa, untuk setiap bobot
    jalur = [p]
    for t in range(1, n_langkah + 1):
        g = grad(p)
        m = beta1 * m + (1 - beta1) * g
        s = beta2 * s + (1 - beta2) * g ** 2
        m_hat = m / (1 - beta1 ** t)        # koreksi awal: m dan s mulai dari 0
        s_hat = s / (1 - beta2 ** t)
        p = p - eta * m_hat / (np.sqrt(s_hat) + 1e-8)
        jalur.append(p)
    return np.array(jalur)


J = adam(grad_lembah, mulai_lembah, 0.5, 50)
print("langkah pertama GD  :", -0.45 * grad_lembah(np.array(mulai_lembah)))
print("langkah pertama Adam:", J[1] - J[0])
```

Output: GD `[ 0.405 -2.7 ]`, Adam `[ 0.5 -0.5 ]`. This is the whole idea in two lines: GD's step is 7 times bigger in the steep direction; Adam's step is the same size in both. The `m_hat`, `s_hat` lines are a start-up correction (m and s start at 0, so the first averages are too small); do not spend time on them.

```python
animasi_jalur(lembah, {"GD, eta 0,45": gd(grad_lembah, mulai_lembah, 0.45, 50),
                       "momentum, eta 0,05": momentum(grad_lembah, mulai_lembah, 0.05, 50),
                       "Adam, eta 0,5": adam(grad_lembah, mulai_lembah, 0.5, 50)})
```

Adam crosses the valley in a few big, even steps, overshoots the minimum a little (its momentum part) and comes back: loss 0.0005, the best of the three. Connect to MNIST: pixels near the border are almost always 0, so their weights get tiny gradients; pixels in the middle get big ones. Adam gives each its own step size.

> **Adam: every weight takes steps scaled to how big its own slopes usually are, plus momentum.**

### Step 10. Rosenbrock race (5 min)

Ask for guesses first: after 1,000 steps, who is closest to the star at (1, 1)?

```python
balapan = {"GD, eta 0,001": gd(grad_rosenbrock, mulai_rosenbrock, 0.001, 1000),
           "momentum, eta 0,001": momentum(grad_rosenbrock, mulai_rosenbrock, 0.001, 1000),
           "Adam, eta 0,1": adam(grad_rosenbrock, mulai_rosenbrock, 0.1, 1000)}
for nama, J in balapan.items():
    print(f"{nama:22s} posisi akhir {J[-1].round(3)}   loss {rosenbrock(J[-1]):.2g}")
animasi_jalur(rosenbrock, balapan)
```

Output: GD ends at (−0.66, 0.444), loss 2.8; momentum at (0.992, 0.985), loss 6·10⁻⁵; Adam at (0.999, 0.998), loss 7·10⁻⁷. All three drop into the curved valley quickly; plain GD then crawls along its floor. GD cannot simply use a bigger η: at 0.002 it already jumps around wildly. Rosenbrock comes back in Weeks 9 and 10, where the metaheuristics race on it without any gradient.

## 5. Part C: MNIST race (step 11)

```python
p = torch.tensor(mulai_lembah, requires_grad=True)
opt = torch.optim.Adam([p], lr=0.5)
for _ in range(50):
    opt.zero_grad()
    loss = 0.05 * p[0] ** 2 + 2 * p[1] ** 2          # lembah
    loss.backward()
    opt.step()
print("PyTorch:", p.detach().numpy())
print("kita   :", adam(grad_lembah, mulai_lembah, 0.5, 50)[-1])
```

Output: both `[0.03124217 0.01439599]`. *"torch.optim.Adam bukan sihir: sepuluh baris yang barusan kita ketik."* The same loop as MNIST: zero_grad, forward, loss, backward, step.

Fill in the guess column of the table in the notebook together, then run the four cells (one epoch each, a few seconds):

| Optimizer | Test accuracy, 1 epoch |
|---|---|
| SGD, lr 0.05 | 91.4% |
| SGD + momentum 0.9, lr 0.05 | 95.8% |
| Adam, lr 0.01 | 96.2% |
| Adam, lr 0.1 | 37.7% |

```python
plot_loss(hasil)
```

Points to make:
- Same lr, add momentum: 91% → 96%. Momentum's velocity is up to 1 / (1 − 0.9) = 10 times a single step, so lr 0.05 with momentum behaves like lr 0.5 without it, and step 4 got 96.1% with SGD at lr 0.5.
- Adam is fast from the first batches, which is why it is the usual default.
- **Adam with lr 0.1 fails.** Adam's step is about lr for *every* weight at once; 0.1 per step for 101,770 weights is far too much. The learning rate still matters with every optimizer. PyTorch's default for Adam is 0.001.

## 6. Before class

- Open the notebook in Colab from the repo, run the helper cell (MNIST from storage.googleapis.com, 11 MB; PyTorch is preinstalled on Colab, nothing to install), and run the finished notebook once to time it. On a CPU runtime the whole key runs in well under a minute of training.
- Check that the animations play (`animasi_jalur` embeds a player with a play button) and that the slider in step 8 moves (Colab supports `ipywidgets` out of the box).
- The lead mentor has the finished notebook on a second screen, not the projector.
- **Reading:** UDL 6.3 to 6.5 (printed pages 86 to 92) for today: stochastic gradient descent, momentum, Adam. Optional: UDL 7.5 (initialization). For Week 7: UDL 8.1 to 8.3 and 8.5.
