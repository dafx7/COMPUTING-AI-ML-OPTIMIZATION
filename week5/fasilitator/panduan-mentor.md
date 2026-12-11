# Week 5 mentor guide: neural networks, part 2 (backpropagation, 2 hours)

Mentor-facing (English, with Indonesian lines to say aloud). Projector deck: `../slides/Pertemuan-5-Neural-Networks-Part-2.pptx` (PDF backup next to it). Type-along notebook: `../notebooks/01_mnist_backprop.ipynb` (only the helper cell is filled in). Finished notebook: `kunci/01_mnist_backprop_kunci.ipynb`.

## 1. Idea of the session

Two halves.

1. **Intuition, 45 minutes, slides 3 to 15.** Where the inputs come from (data → input features → model, and who makes the features), what a gradient means (how much the loss moves when one weight is nudged), the chain rule as a chain of nudges on a network with one neuron per layer, ReLU as a gate, many paths adding up, the four backward steps, and why going backwards is cheap. The style is 3Blue1Brown: pictures and one worked example, no matrix calculus.
2. **Live coding, 65 minutes, slides 16 to 18.** A 784-128-10 network that reads handwritten digits, written from scratch in NumPy while students type along: forward pass, loss, backward pass, a slope check, training with mini-batches, results. It reaches about 97% on the test set in a few seconds.

Design choices:
- **10 sigmoid outputs, not softmax.** Each output is Week 3's logistic regression ("is this a 3?"), the loss is Week 3's BCE summed over the 10 outputs, and the output error is still `p − y`. Nothing new to derive. Softmax can come up in Week 6.
- **Mini-batches of 64.** One sentence of explanation (slide 17); the details are for Week 6.
- **No bug hunt this week.** The one slope check in step 5 is the "is it right?" habit.
- Initialization is not discussed: the weights start as `normal(0, 0.05)`. Week 6 explains why the scale matters.

## 2. Run sheet

| Min | Slides | Block |
|---|---|---|
| 0–2 | 1–3 | Goal: the digits we will read |
| 2–10 | 4–6 | Data → input features → model: same model, more inputs; an image is 784 numbers; who makes the features |
| 10–17 | 7–8 | What Play does, 101,770 slopes per step; what a gradient means: slope × nudge |
| 17–32 | 9–11 | The chain of one neuron per layer, the same chain with numbers and a real nudge, ReLU as a gate |
| 32–40 | 12–14 | One hidden unit talks to 10 outputs, the four backward steps, the cost |
| 40–45 | 15 | The four steps in NumPy with shapes |
| 45–110 | 16, 17, 18 | Live coding steps 1 to 7 (slide 17 during step 6, slide 18 at the end) |
| 110–120 | 19–21 | Homework, Week 6 |

If the intuition half runs long, cut slide 14 (cost) to one sentence. Do not cut the live coding below 60 minutes.

## 3. Data → input features → model (slides 4 to 6)

The bridge from Weeks 1 to 4. One table and one sentence to repeat all session:

| Week | Data | Input features x | Model |
|---|---|---|---|
| 1 | hours of study | x: 1 number | w · x + a |
| 3 | hours of study and of sleep | x₁, x₂: 2 numbers | σ(w₁x₁ + w₂x₂ + a) |
| 4 | points on a ring | x₁, x₂, or hand-made x₁², x₂² | Playground: hidden layer |
| 5 | an image of a digit | 784 pixel values | hidden layer, then 10 × Week 3 |

> **Neural network = features it makes itself + Week 3's logistic regression on top.**

- Slide 4: the model is always weights · features + bias; only the length of x changes (1, 2, 784). Before slide 5, ask *"Kalau datanya gambar, fiturnya apa?"*
- Slide 5: flatten 28 × 28 row by row into 784 numbers; one image = one row of X. The 6 × 6 patch on the slide is `X_train[0].reshape(28, 28)[5:11, 12:18]`, the same cell students run in step 1.
- Slide 6: in Week 4 we chose x₁² + x₂² by hand and a straight cut was enough. For images nobody can choose features by hand; each hidden unit learns one (the pictures are the real hidden-unit weights from today's run, shown again in step 7). The output layer is ten Week 3 models reading 128 learned features instead of 784 pixels.

Measured here: the same ten sigmoid outputs trained straight on the pixels (no hidden layer, 3 epochs) reach about 91% on the test set; with the 128 learned features, 97.4%. Use this if a student asks why we need the hidden layer at all.

Lines to say:
- Slide 4: *"Modelnya selalu bobot kali fitur ditambah bias. Yang berubah hanya berapa banyak fiturnya."*
- Slide 6: *"Pekan lalu kita yang memilih fiturnya. Untuk gambar, network yang memilih sendiri."*

## 4. The worked example (slides 9 and 10)

One neuron per layer, no biases: x = 2, w₁ = 0.5, w₂ = −1, y = 1.

| | value | local slope |
|---|---|---|
| z₁ = w₁x | 1 | ∂z₁/∂w₁ = x = 2 |
| h₁ = ReLU(z₁) | 1 | ∂h₁/∂z₁ = 1 (z₁ > 0) |
| z₂ = w₂h₁ | −1 | ∂z₂/∂h₁ = w₂ = −1 |
| p = σ(z₂) | 0.269 | |
| L = −ln p | 1.313 | ∂L/∂z₂ = p − y = −0.731 (Week 3) |

∂L/∂w₁ = (−0.731) · (−1) · 1 · 2 = **1.462**. Check with a real nudge: w₁ = 0.51 gives L = 1.3279, a change of 0.0147, against the predicted 1.462 × 0.01 = 0.0146.

∂L/∂w₂ = (p − y) · h₁ = **−0.731**: increasing w₂ (towards 0) lowers the loss. Ask students to work this one out themselves after the w₁ chain.

Lines to say:
- Slide 8: *"Kalau bobot ini saya geser sedikit, loss-nya berubah berapa? Itulah gradien: satu angka untuk setiap bobot."*
- Slide 9: *"Nudge-nya berjalan sepanjang rantai. Di setiap mata rantai, dikalikan dengan kemiringan mata rantai itu."*
- Slide 11: *"ReLU itu gerbang: kalau z positif, nudge lewat; kalau negatif, nudge berhenti."*
- Slide 12: *"Satu hidden unit dimarahi oleh sepuluh output sekaligus. Semua omelannya dijumlahkan."*

## 5. Live coding script (slides 16 to 18)

The lead mentor types in the empty notebook on the projector; a second mentor walks around and fixes typos. Run every cell right after typing it. Pace for the slowest third of the room. Students have already run the helper cell (it downloads MNIST once).

### Step 1. Look at the data (5 min)

```python
print(X_train.shape, y_train.shape, X_test.shape)
tampilkan_digit(X_train[:10], y_train[:10])
```

Output: `(60000, 784) (60000,) (10000, 784)` and ten digits. Say: *"Satu gambar = 784 angka antara 0 dan 1."*

```python
gambar = X_train[0].reshape(28, 28)
print(gambar[5:11, 12:18].round(1))   # potongan 6 x 6 dari angka 5, sama seperti di slide
```

Output: the 6 × 6 patch from slide 5 (top row `0. 0.1 0.1 0.1 0.5 0.5`). Say: *"Ini input feature kita: seperti jam belajar di Pekan 1, hanya ada 784."*

```python
Y_train = np.eye(10)[y_train]   # one-hot: (60000, 10)
print(y_train[0], Y_train[0])
```

Output: `5 [0. 0. 0. 0. 0. 1. 0. 0. 0. 0.]`. Say: ten outputs, ten targets; for a 5 only output 5 should say yes.

### Step 2. Weights and the forward pass (12 min)

```python
n_hidden = 128
rng = np.random.default_rng(0)
W1 = rng.normal(0, 0.05, (n_hidden, 784)); b1 = np.zeros(n_hidden)
W2 = rng.normal(0, 0.05, (10, n_hidden));  b2 = np.zeros(10)
print("jumlah parameter:", W1.size + b1.size + W2.size + b2.size)
```

Output: `jumlah parameter: 101770`. One row of W1 per hidden unit, as in Week 4 (`W` had one row per unit).

```python
def relu(z):
    return np.maximum(0, z)


def sigmoid(z):
    return 1 / (1 + np.exp(-z))


def forward(X):
    Z1 = X @ W1.T + b1          # (n, 128)
    H = relu(Z1)                # (n, 128)
    P = sigmoid(H @ W2.T + b2)  # (n, 10): satu probabilitas untuk setiap angka
    return P, Z1, H
```

Write the shape comments while typing: (n, 784) @ (784, 128) gives (n, 128). We return Z1 and H because the backward pass needs them.

```python
P, Z1, H = forward(X_train[:3])
print(P.shape)
print(P.round(2))
```

Output: shape `(3, 10)`, all values near 0.5. *"Network acak: semua output bilang 'mungkin'."*

```python
def akurasi(X, y):
    tebakan = forward(X)[0].argmax(axis=1)   # output yang paling besar
    return np.mean(tebakan == y)


print("akurasi network acak:", akurasi(X_test, y_test))
```

Output: about 0.13. Ask why about 10% (10 classes, guessing).

### Step 3. The loss (5 min)

```python
def loss(P, Y):
    P = np.clip(P, 1e-12, 1 - 1e-12)
    return np.mean(np.sum(-(Y * np.log(P) + (1 - Y) * np.log(1 - P)), axis=1))


print(loss(forward(X_train[:1000])[0], Y_train[:1000]))   # network acak: sekitar 10 x ln 2 = 6,9
```

Output: 6.88. Week 3's BCE for each output, summed over 10 outputs (`axis=1`), averaged over images. With every p ≈ 0.5 each output costs ln 2 ≈ 0.69, times 10.

### Step 4. The backward pass (15 min)

Put slide 15 on the projector and type line by line, saying which step of slide 13 each line is.

```python
def backward(X, Y):
    P, Z1, H = forward(X)
    n = len(X)
    dS = (P - Y) / n            # (n, 10)    kesalahan di setiap output: p - y, seperti Pekan 3
    dW2 = dS.T @ H              # (10, 128)
    db2 = dS.sum(axis=0)        # (10,)
    dH = dS @ W2                # (n, 128)   blame untuk setiap hidden unit, dijumlah atas 10 output
    dZ1 = dH * (Z1 > 0)         # (n, 128)   ReLU: nudge lewat (1) atau diblok (0)
    dW1 = dZ1.T @ X             # (128, 784)
    db1 = dZ1.sum(axis=0)       # (128,)
    return dW1, db1, dW2, db2
```

- `dS`: step 1. `/ n` because the loss is an average.
- `dW2`, `db2`: step 2, error × hidden value; the `@` adds up the images.
- `dH`: step 3, slide 12's sum over the 10 outputs is this one product.
- `dZ1`: step 3, the ReLU gate.
- `dW1`, `db1`: step 4, blame × pixel.

```python
Xb, Yb = X_train[:64], Y_train[:64]
dW1, db1, dW2, db2 = backward(Xb, Yb)
print(dW1.shape, db1.shape, dW2.shape, db2.shape)   # bentuknya sama dengan W1, b1, W2, b2
```

Output: `(128, 784) (128,) (10, 128) (10,)`. *"Setiap gradien berbentuk sama dengan bobotnya."*

### Step 5. Check a few slopes the slow way (5 min)

```python
def cek_satu_bobot(M, G, i, j, h=1e-5):
    asli = M[i, j]
    M[i, j] = asli + h
    L_plus = loss(forward(Xb)[0], Yb)
    M[i, j] = asli - h
    L_min = loss(forward(Xb)[0], Yb)
    M[i, j] = asli
    print(f"backprop {G[i, j]: .8f}    numerik {(L_plus - L_min) / (2 * h): .8f}")


cek_satu_bobot(W2, dW2, 3, 7)
cek_satu_bobot(W2, dW2, 9, 10)
cek_satu_bobot(W1, dW1, 5, 400)    # piksel 400 ada di tengah gambar
cek_satu_bobot(W1, dW1, 12, 350)
```

Output: four lines, the two numbers agree to 8 digits (0.10511297, 0.02941214, 0.00976891, −0.00212215). This is slide 10's real nudge, in code. If a student picks a pixel near the border (for example column 0), both numbers are 0: border pixels are always black, so their weights never matter.

### Step 6. Training with mini-batches (10 min)

Show slide 17 first.

```python
eta = 0.5
ukuran_batch = 64
riwayat = []

for epoch in range(3):
    urutan = rng.permutation(len(X_train))
    for mulai in range(0, len(X_train), ukuran_batch):
        idx = urutan[mulai:mulai + ukuran_batch]
        dW1, db1, dW2, db2 = backward(X_train[idx], Y_train[idx])
        W1 -= eta * dW1
        b1 -= eta * db1
        W2 -= eta * dW2
        b2 -= eta * db2
        riwayat.append(loss(forward(X_train[idx])[0], Y_train[idx]))
    print(f"epoch {epoch + 1}: akurasi pada 10.000 gambar uji {akurasi(X_test, y_test):.1%}")

plot_loss(riwayat)
```

Output: 96.0%, 96.8%, 97.4%, a few seconds per epoch on Colab. The four update lines are Week 2's loop. While it runs: *"Setiap langkah hanya melihat 64 gambar."*

### Step 7. Results (13 min)

```python
tebakan = forward(X_test)[0].argmax(axis=1)
tampilkan_digit(X_test[:10], y_test[:10], tebakan[:10])
```

```python
tampilkan_salah(X_test, y_test, tebakan)
```

Output: 259 wrong out of 10,000. Look at the mistakes together: many are digits a person would also hesitate on.

```python
tampilkan_bobot(W1)
```

Each hidden unit's 784 weights drawn as a 28 × 28 picture: blobs and strokes. Go back to slide 6: these are the features the network made for itself, and the output layer is ten Week 3 models reading them. A few stay noisy: units that are rarely active keep most of their random start (the ReLU gate blocks their gradient), and the speckle at the border never changes because border pixels are always 0.

Then slide 18: ask for guesses, run one or two if time (change `n_hidden` or `eta`, then Runtime → Run after from the step 2 cell). The rest is homework.

### Common typos

| Symptom | Cause |
|---|---|
| `shapes (n,784) and (128,784) not aligned` | `X @ W1` instead of `X @ W1.T` |
| the slope check differs by a factor of 64 | `/ n` missing in `dS` |
| `dW1` has shape (784, 128) | `X.T @ dZ1` instead of `dZ1.T @ X` |
| accuracy is stuck after rerunning cells out of order | the weights kept training; rerun from the step 2 cell |
| step 7 shows the untrained network | the step 2 cell was run again after training |

## 6. Homework: expected results

Measured with the notebook as written (seed 0, 3 epochs):

| n_hidden | eta | test accuracy | note |
|---|---|---|---|
| 128 | 0.5 | 97.4% | today |
| 128 | 0.05 | 94.2% | steps too small, still improving |
| 128 | 3 | 11.3% | steps overshoot (Week 2's η too large), outputs saturate |
| 16 | 0.5 | 93.7% | fewer features |
| 512 | 0.5 | 97.8% | small gain, more than twice the time |

Expected answers to the five questions:
1. A nudge to w₁ changes h₁, and h₁ reaches the loss only through w₂ (z₂ = w₂h₁). How much the loss feels that nudge depends on how strongly w₂ passes it on.
2. Zero. ReLU's slope is 0 for z < 0, so a small nudge to that unit's weights leaves h = 0 and the loss unchanged. Images where the unit is active still give it a gradient.
3. The numerical gradient needs 2 forward passes per parameter: 203,540 per step. Backprop gets all 101,770 slopes from one forward and one backward pass, because each backward step reuses the one before it.
4. The loss jumps and the accuracy falls to about 10%. As in Week 2, with η too large each step overshoots the valley.
5. The 784 pixel brightness values, one number per pixel. x₁² + x₂² was a feature we chose by hand for the ring; the hidden layer's 128 features are learned from the data by backprop, because nobody can choose good features for images by hand.

## 7. Before class

- Check that Colab opens the notebook from the repo, and that the MNIST download (storage.googleapis.com, 11 MB) works on the lab network. Ask students to run the helper cell at the start, before the lecture.
- The lead mentor has the finished notebook on a second screen, not the projector.
- **Reading:** UDL 7.1 to 7.4 (printed pages 96 to 107) for today's topic, and 6.3 to 6.5 (pages 86 to 92) for Week 6. Optional video: 3Blue1Brown, Neural Networks chapters 2 to 4.
