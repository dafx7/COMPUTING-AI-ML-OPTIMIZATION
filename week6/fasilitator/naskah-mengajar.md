# Naskah Mengajar Pertemuan 6: PyTorch, Momentum, dan Adam

Naskah ini ditulis untuk dibacakan, bukan sekadar dibaca. Gayanya meniru dua guru yang sangat baik dalam membuat hal sulit terasa jelas:

- **Andrej Karpathy:** bangun sendiri dari nol, jalankan setiap baris, lihat angkanya, dan jangan percaya library sebelum kita bisa membuktikan hasilnya sama dengan kode kita sendiri.
- **3Blue1Brown:** mulai dari gambar dan intuisi, baru kemudian rumus. Setiap rumus harus terasa "tentu saja begitu" sebelum ditulis.

Notebook mahasiswa: `../notebooks/01_pytorch_momentum_adam.ipynb`. Notebook lengkap: `kunci/01_pytorch_momentum_adam_kunci.ipynb`. Semua kode dan angka di naskah ini sama persis dengan notebook lengkap, dan semua angka sudah diukur.

## Cara memakai naskah ini

| Tanda | Artinya |
|---|---|
| Teks biasa | Kalimat yang diucapkan. Tidak harus kata per kata, tetapi urutan idenya penting. |
| **[Lakukan]** | Tindakan: ketik, jalankan, gambar di papan, tunjuk layar. |
| **[Tanya]** | Pertanyaan ke kelas. Tunggu jawaban minimal 10 detik sebelum memberi petunjuk. Jawaban yang diharapkan ada di bawahnya. |
| **[Papan]** | Yang ditulis di papan tulis dan dibiarkan di sana. |
| ⏱ | Perkiraan menit sejak kelas dimulai. |

Aturan umum:

1. **Jalankan setiap sel segera setelah diketik.** Jangan mengetik tiga sel lalu menjalankannya sekaligus. Kebiasaan ini yang ingin kita tularkan.
2. **Selalu minta tebakan sebelum menjalankan sel yang hasilnya menarik.** Tebakan yang salah adalah saat belajar paling kuat.
3. **Tempo mengikuti sepertiga kelas yang paling lambat.** Mentor kedua berkeliling memperbaiki salah ketik.
4. Tidak ada slide dan tidak ada tugas rumah. Semua terjadi di notebook dan papan tulis.

**Sebelum kelas:** mahasiswa sudah membuka notebook di Colab dan menjalankan sel pertama (sel bantu). Sel itu mengunduh MNIST sekali saja, sama seperti pekan lalu.

---

## Pembukaan (⏱ 0 sampai 5)

**[Lakukan]** Buka notebook Pekan 5 di proyektor. Gulir ke fungsi `backward()`.

Pekan lalu kita melakukan sesuatu yang sebenarnya cukup berani. Kita membangun neural network yang membaca angka tulisan tangan, dari nol, hanya dengan NumPy. Kita menulis forward pass. Kita menulis loss. Dan yang paling sulit, kita menulis ini:

```python
def backward(X, Y):
    P, Z1, H = forward(X)
    n = len(X)
    dS = (P - Y) / n
    dW2 = dS.T @ H
    db2 = dS.sum(axis=0)
    dH = dS @ W2
    dZ1 = dH * (Z1 > 0)
    dW1 = dZ1.T @ X
    db1 = dZ1.sum(axis=0)
    return dW1, db1, dW2, db2
```

Delapan baris. Setiap baris kita turunkan dengan tangan, dari rantai geseran kecil. Lalu kita periksa dengan cara lambat, dan angkanya cocok sampai 8 digit.

Sekarang bayangkan network kita punya 50 layer, bukan 2. Atau ada layer konvolusi, attention, dan macam-macam lagi. Apakah kita mau menurunkan fungsi `backward()` dengan tangan untuk setiap network baru? Tentu tidak. Satu salah tanda saja, dan network-nya diam-diam tidak belajar.

Hari ini fungsi ini kita **hapus**. Kita serahkan ke PyTorch. Tapi kita tidak akan percaya begitu saja. Kita akan buktikan bahwa PyTorch memberi angka yang **persis sama** dengan kode kita sendiri.

Setelah itu, kita naik satu tingkat. Pekan lalu setiap langkah training adalah gradient descent Pekan 2: geser setiap bobot sedikit menuruni bukit. Hari ini kita lihat bahwa cara melangkah itu bisa jauh lebih pintar. Dua ide: **momentum** dan **Adam**. Dan kita akan melihatnya sebagai bola yang menggelinding.

**[Papan]** Tulis tiga baris dan biarkan sepanjang kelas:

```
A. PyTorch      : Pekan 5 tanpa backward()
B. Cara melangkah: GD → momentum → Adam
C. Balapan       : ganti satu baris
```

---

# Bagian A: PyTorch

## Langkah 1. Tensor (⏱ 5 sampai 10)

Kita mulai dari yang paling kecil. PyTorch punya satu jenis data utama: **tensor**. Kabar baiknya, kalian sudah kenal tensor. Tensor itu array NumPy.

**[Lakukan]** Ketik dan jalankan:

```python
a = np.array([1.0, 2.0, 3.0])
t = torch.tensor([1.0, 2.0, 3.0])
print(a * 2, a @ a)
print(t * 2, t @ t)
```

Hasil:

```
[2. 4. 6.] 14.0
tensor([2., 4., 6.]) tensor(14.)
```

Lihat. Kali dua, sama. Perkalian titik `@`, sama, 1 + 4 + 9 = 14. Bedanya hanya tulisan "tensor" di depannya.

Jadi tensor itu array NumPy dengan **satu kemampuan tambahan**. Kemampuan apa? Itu yang kita lihat di langkah 2, dan itu inti seluruh PyTorch.

Sekarang data MNIST kita pindahkan ke tensor:

```python
Xtr = torch.tensor(X_train)                 # (60000, 784), seperti X_train Pekan 5
Xte = torch.tensor(X_test)
ytr = torch.tensor(y_train)
yte = torch.tensor(y_test)
Ytr = torch.eye(10)[ytr]                     # one-hot, seperti Pekan 5
print(Xtr.shape, Ytr.shape, ytr[0], Ytr[0])
```

Hasil:

```
torch.Size([60000, 784]) torch.Size([60000, 10]) tensor(5) tensor([0., 0., 0., 0., 0., 1., 0., 0., 0., 0.])
```

60.000 gambar, masing-masing 784 piksel. Gambar pertama adalah angka 5, dan target one-hot-nya punya angka 1 di posisi 5. Sama persis dengan pekan lalu. Belum ada yang baru, dan itu disengaja.

## Langkah 2. Autograd: rantai Pekan 5 dihitung PyTorch (⏱ 10 sampai 20)

**[Papan]** Gambar rantai dari pekan lalu, besar-besar:

```
w₁ ──×x──▶ z₁ ──ReLU──▶ h₁ ──×w₂──▶ z₂ ──σ──▶ p ──BCE──▶ L
```

Ingat rantai ini? Satu neuron per layer. x = 2, w₁ = 0,5, w₂ = −1, dan targetnya y = 1.

**[Tanya]** Pekan lalu, berapa ∂L/∂w₁ yang kita dapat dengan tangan?

*Jawaban: 1,462. Kalau tidak ada yang ingat, tulis di papan: 2 × 1 × (−1) × (−0,731) = 1,462.*

Betul, 1,462. Kita dapat dengan mengalikan kemiringan setiap mata rantai. Geseran kecil pada w₁ berjalan sepanjang rantai, dan di setiap mata rantai dia dikalikan kemiringan mata rantai itu.

Sekarang kita minta PyTorch melakukan hal yang sama. Perhatikan satu hal baru: `requires_grad=True`.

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

Hasil: `p = 0.2689...  L = 1.3132...`. Sama dengan papan tulis pekan lalu: p = 0,269, L = 1,313.

`requires_grad=True` artinya kira-kira begini: "PyTorch, tolong **catat** semua yang terjadi pada angka ini. Nanti aku akan minta gradiennya."

Jadi selama baris-baris tadi berjalan, PyTorch diam-diam menulis buku catatan: "w₁ dikali x, hasilnya masuk ReLU, hasilnya dikali w₂, masuk sigmoid, masuk log." Buku catatan itu adalah rantai yang kita gambar di papan.

**[Tanya]** Kalau PyTorch punya catatan rantai ini, menurut kalian bagaimana dia menghitung ∂L/∂w₁?

*Jawaban yang diharapkan: berjalan mundur sepanjang catatan, mengalikan kemiringan setiap mata rantai. Persis yang kita lakukan dengan tangan.*

Tepat. Dan perintahnya satu kata:

```python
L.backward()                                 # jalan mundur sepanjang rantai
print("dL/dw1 =", w1.grad.item())
print("dL/dw2 =", w2.grad.item())
```

Hasil:

```
dL/dw1 = 1.4621171572600098
dL/dw2 = -0.7310585786300049
```

**[Lakukan]** Tunjuk 1,462 di papan, lalu 1,4621 di layar. Biarkan hening dua detik.

1,462. Angka yang kita hitung dengan tangan pekan lalu. Dan ∂L/∂w₂ = −0,731, sama dengan (p − y) · h₁.

Ini yang disebut **autograd**: automatic gradient. Tidak ada sihir. PyTorch mencatat rantainya saat maju, lalu berjalan mundur sambil mengalikan kemiringan. Itu backpropagation, dan kalian sudah mengerjakannya sendiri pekan lalu. Bedanya, sekarang komputer yang memegang pensil.

## Langkah 3. Network Pekan 5, tanpa `backward()` (⏱ 20 sampai 35)

Rantai kecil memang meyakinkan, tetapi network MNIST kita punya 101.770 parameter. Mari kita uji PyTorch dengan sungguh-sungguh.

Rencananya begini. Kita bangun network Pekan 5 **persis** seperti pekan lalu: bobot awal yang sama, dengan seed yang sama, urutan batch yang sama, learning rate yang sama. Satu-satunya perbedaan: tidak ada fungsi `backward()`.

**[Tanya]** Kalau PyTorch benar, akurasinya harus berapa?

*Jawaban: sama dengan Pekan 5, yaitu 96,0%, 96,8%, 97,4%. Tulis tiga angka itu di pojok papan.*

**[Papan]** `Target: 96,0% → 96,8% → 97,4%`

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

Sambil mengetik, tunjukkan bahwa `forward` hampir sama dengan Pekan 5. `np.maximum(0, z)` menjadi `torch.relu`, `1 / (1 + np.exp(-z))` menjadi `torch.sigmoid`. Loss-nya rumus BCE yang sama.

Satu hal baru: `torch.no_grad()`. Saat kita hanya mengukur akurasi, kita tidak butuh gradien. Jadi kita bilang ke PyTorch: "bagian ini tidak usah dicatat." Lebih hemat dan lebih cepat.

Hasil: `akurasi network acak: 0.1314`.

**[Tanya]** 13,14%. Pernah lihat angka ini?

*Jawaban: pekan lalu, akurasi network acak juga 0,1314. Bobot awalnya memang sama persis.*

Ini kebiasaan yang sangat baik, dan Karpathy selalu menekankannya: **periksa titik awal sebelum melatih.** Network acak harus menebak benar sekitar 10%, karena ada 10 kelas. Kalau di titik awal angkanya sudah aneh, misalnya 0% atau 60%, ada yang salah sebelum training dimulai.

Sekarang loop training-nya:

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

Tunjuk baris `loss.backward()`. Satu baris ini menggantikan delapan baris yang kita turunkan dengan susah payah pekan lalu.

Baris `w -= eta * w.grad` adalah gradient descent Pekan 2, tidak berubah sejak bulan lalu. Baris `w.grad.zero_()` kita simpan dulu. Di langkah 5 kita lihat apa yang terjadi kalau baris itu lupa.

**[Lakukan]** Sebelum menjalankan, tunjuk target di papan. Jalankan.

Hasil:

```
epoch 1: akurasi uji 96.0%
epoch 2: akurasi uji 96.8%
epoch 3: akurasi uji 97.4%
```

**[Lakukan]** Centang ketiga angka di papan satu per satu.

Sama persis. Tiga epoch, 2.814 langkah, 101.770 parameter, dan setiap angka sama dengan kode NumPy kita.

Inilah cara kita percaya pada sebuah library. Bukan karena terkenal, bukan karena semua orang memakainya. Kita percaya karena kita sudah menulis versi kita sendiri, lalu membuktikan hasilnya sama.

## Langkah 4. Cara PyTorch: `nn.Sequential` dan optimizer (⏱ 35 sampai 50)

Kode di langkah 3 masih terasa seperti Pekan 5. Kita membuat W1, b1, W2, b2 sendiri, dan kita menulis update-nya sendiri. Untuk network dua layer itu masih masuk akal. Untuk network 50 layer, tidak.

PyTorch punya dua alat untuk dua pekerjaan itu.

**Pekerjaan pertama: membuat bobot.** Satu layer "bobot kali input ditambah bias" disebut `nn.Linear`.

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

Hasil: empat layer, lalu `jumlah parameter: 101770`.

Bacalah `nn.Sequential` dari atas ke bawah seperti resep. Masuk 784 piksel, `Linear` ke 128, ReLU, `Linear` ke 10, sigmoid. Itu network Pekan 5, ditulis dalam empat baris. Di dalam `nn.Linear(784, 128)` ada W1 dan b1, dan jumlah parameternya sama: 101.770.

Kenapa dibungkus fungsi `buat_model()`? Di Bagian C kita akan butuh model baru beberapa kali, dan `manual_seed(0)` membuat setiap model baru mulai dari bobot yang sama. Balapan yang adil butuh garis start yang sama.

**Pekerjaan kedua: update bobot.** Itu tugas **optimizer**. Sekarang kita tulis fungsi training yang akan kita pakai sampai akhir kelas.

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

**[Papan]** Tulis besar-besar, di tempat yang terlihat sampai akhir kelas:

```
zero_grad → forward → loss → backward → step
```

Lima kata ini adalah **setiap** loop training di PyTorch. Network untuk MNIST, network untuk mengenali wajah, model bahasa raksasa: di dalamnya ada lima langkah ini, dengan urutan ini. Kalau kalian hafal satu hal dari hari ini, hafalkan lima kata ini.

Satu detail kecil tentang loss. `reduction="sum"` lalu dibagi `len(idx)` artinya: jumlahkan atas 10 output, lalu rata-rata atas gambar. Itu loss Pekan 5. Default PyTorch, `reduction="mean"`, juga merata-rata atas 10 output, sehingga semua gradien jadi 10 kali lebih kecil. Kita pakai versi Pekan 5 supaya learning rate 0,5 tetap bermakna sama.

Sekarang latih:

```python
model = buat_model()
opt = torch.optim.SGD(model.parameters(), lr=0.5)
riwayat_sgd = latih(model, opt, n_epoch=3)
plot_loss(riwayat_sgd)
```

`SGD` singkatan dari *stochastic gradient descent*: gradient descent dengan mini-batch acak. Persis loop kita pekan lalu. `model.parameters()` adalah daftar semua bobot yang boleh diubah optimizer.

Hasil:

```
epoch 1: akurasi uji 96.1%
epoch 2: akurasi uji 96.9%
epoch 3: akurasi uji 97.2%
```

**[Tanya]** Kenapa tidak persis 96,0, 96,8, 97,4 seperti tadi?

*Jawaban: `nn.Linear` memakai bobot awal acaknya sendiri, bukan `normal(0, 0,05)` dari NumPy kita. Titik start berbeda, jadi jalannya sedikit berbeda, tetapi tujuannya sama: sekitar 97%.*

## Langkah 5. Kalau lupa `zero_grad()` (⏱ 50 sampai 55)

Sekarang kita sengaja merusak sesuatu. Cara terbaik memahami sebuah baris adalah melihat apa yang terjadi kalau baris itu hilang.

Kembali ke rantai kecil dari langkah 2. w₁ dan w₂ masih ada, dan `w1.grad` masih berisi 1,462. Kita hitung L sekali lagi, lalu `backward()` sekali lagi.

```python
L = -torch.log(torch.sigmoid(w2 * torch.relu(w1 * x)))
L.backward()
print("dL/dw1 =", w1.grad.item())      # tebak dulu sebelum menjalankan
```

**[Tanya]** Bobotnya tidak berubah. Rantainya sama. Berapa `w1.grad` sekarang?

*Kebanyakan akan menjawab 1,462. Kumpulkan tebakan, lalu jalankan.*

Hasil: `dL/dw1 = 2.9242...`

2,924. Itu 1,462 + 1,462. PyTorch **tidak mengganti** gradien lama. Dia **menambahkan** gradien baru ke yang sudah ada.

Kenapa PyTorch dibuat begitu? Ada trik lanjutan yang memerlukannya, misalnya menjumlahkan gradien dari beberapa batch kecil sebelum melangkah. Tapi bagi kita, ini jebakan. Kalau kita lupa mengosongkan, setiap langkah memakai jumlah **semua** gradien sejak awal training.

Mari kita lihat akibatnya di MNIST. Loop ini sama dengan `latih`, tetapi `zero_grad()` dijadikan komentar:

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

Hasil:

```
0 7.05
40 4.33
80 20.21
120 10.04
160 12.85
200 17.36
```

Loss-nya tidak turun. Dia melompat-lompat: 4, lalu 20, lalu 10, lalu 17. Dengan `zero_grad()`, loop yang sama turun ke sekitar 0,5.

Perhatikan satu hal yang sangat penting: **tidak ada pesan error.** Kode ini berjalan mulus, tanpa peringatan. Bug paling berbahaya dalam machine learning bukan yang membuat program crash. Bug paling berbahaya adalah yang membuat program berjalan lancar dan memberi hasil yang salah. Satu-satunya pertahanan kita: selalu lihat kurva loss-nya.

**[Lakukan]** Lingkari `zero_grad` di papan.

## Langkah 6. Bobot awal yang sama (⏱ 55 sampai 60)

Satu eksperimen kecil lagi sebelum kita pindah ke momentum.

Pekan lalu kita menulis `rng.normal(0, 0.05, ...)` tanpa banyak penjelasan. Bobot awalnya acak dan kecil.

**[Tanya]** Kenapa harus acak? Kenapa tidak semua bobot mulai dari 0,01 saja, rapi dan sama?

*Kumpulkan beberapa jawaban. Lalu minta tebakan akurasi setelah satu epoch.*

```python
model = buat_model()
with torch.no_grad():
    for layer in (model[0], model[2]):       # dua nn.Linear
        layer.weight.fill_(0.01)             # semua bobot sama
        layer.bias.zero_()
latih(model, torch.optim.SGD(model.parameters(), lr=0.5))
print("hidden unit yang berbeda:", len(torch.unique(model[0].weight.detach(), dim=0)), "dari 128")
```

Hasil:

```
epoch 1: akurasi uji 11.3%
hidden unit yang berbeda: 1 dari 128
```

11,3%, hampir sama dengan menebak. Dan baris kedua menjelaskan kenapa: dari 128 hidden unit, hanya **satu** yang berbeda. Semuanya kembar.

Mari kita pikirkan seperti 3Blue1Brown, satu langkah demi satu langkah.

**[Papan]** Gambar dua hidden unit kembar, h₁ dan h₂, dengan garis ke 10 output.

1. Semua hidden unit mulai dengan bobot yang sama. Jadi untuk gambar apa pun, semuanya menghitung **nilai yang sama**.
2. Ingat pekan lalu: setiap hidden unit "dimarahi" oleh 10 output, dan omelannya dijumlahkan. Bobot keluarnya juga sama, jadi setiap unit menerima **omelan yang sama**.
3. Omelan sama berarti gradien sama, dan gradien sama berarti **langkah yang sama**.
4. Setelah satu langkah, semuanya masih kembar. Setelah 938 langkah, tetap kembar.

128 hidden unit yang berperilaku seperti 1. Pekan lalu kita bilang setiap hidden unit mempelajari satu feature-nya sendiri, misalnya goresan atau lengkungan. Itu hanya bisa terjadi kalau mereka **mulai berbeda**. Bobot awal yang acak memecah kesamaan itu, sehingga setiap unit bisa pergi ke arahnya sendiri.

*Kalau ada yang bertanya tentang bobot yang terlalu besar: dengan `normal(0, 1)`, loss di awal sekitar 100, bukan 6,9, dan satu epoch hanya mencapai sekitar 87%. Output-nya mulai di nilai ekstrem dan perlu lama untuk pulih. Jadi bobot awal harus acak dan kecil.*

---

# Bagian B: Momentum dan Adam

## Jembatan: dari 101.770 dimensi ke 2 dimensi (⏱ 60)

Sejauh ini, setiap langkah training kita adalah gradient descent Pekan 2:

**[Papan]** `w ← w − η · gradien`

Sekarang kita mau bertanya: apakah ini cara terbaik untuk melangkah?

Masalahnya, loss network MNIST hidup di ruang 101.770 dimensi. Tidak ada yang bisa menggambar itu. Jadi kita lakukan trik yang selalu dipakai para matematikawan: **cari versi terkecil dari masalah yang masih memperlihatkan masalahnya.** Loss dengan dua parameter saja, x dan y. Dua parameter bisa kita lihat dari atas, seperti peta kontur gunung.

**[Papan]** Gambar beberapa elips yang sangat pipih, memanjang ke kiri dan kanan, dengan bintang di tengah. Tulis di atasnya:

```
lembah(x, y) = 0,05·x² + 2·y²
```

Ini sebuah lembah yang panjang dan sempit. Ke arah x sangat landai: koefisiennya 0,05. Ke arah y sangat curam: koefisiennya 2, empat puluh kali lebih curam. Dasar lembahnya, minimum loss-nya, ada di bintang (0, 0). Kita mulai jauh di kiri, di (−9, 1,5).

Kenapa lembah seperti ini? Karena loss network sungguhan penuh dengan lembah seperti ini: ada arah yang sangat curam dan ada arah yang sangat landai, sekaligus. Kalau sebuah optimizer bagus di lembah ini, dia punya peluang bagus di MNIST.

## Langkah 7. Gradient descent biasa di lembah sempit (⏱ 60 sampai 72)

Kita tulis gradient descent sendiri, dalam NumPy, dalam enam baris:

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

Isinya hanya satu baris yang penting: `p = p - eta * grad(p)`. Fungsi ini mengembalikan semua titik yang dilewati, supaya kita bisa menggambar jalurnya.

**[Lakukan]** Jalankan. Tunjuk jalurnya dengan pointer, dari kiri ke kanan.

Lihat jalurnya. Di awal dia memantul dari dinding ke dinding: atas, bawah, atas, bawah. Zig-zag. Lalu setelah zig-zag-nya reda, dia **merangkak** ke kanan dengan langkah-langkah kecil. Setelah 50 langkah dia baru sampai di x ≈ −0,9. Bintangnya masih jauh.

**[Tanya]** Langkahnya terlalu pelan ke arah x. Solusi paling jelas: besarkan eta. Coba 0,55, sedikit saja lebih besar. Apa yang akan terjadi?

*Kumpulkan tebakan. Kebanyakan akan bilang "lebih cepat sampai".*

```python
gambar_jalur(lembah, {"GD, eta 0,45": gd(grad_lembah, mulai_lembah, 0.45, 50),
                      "GD, eta 0,55": gd(grad_lembah, mulai_lembah, 0.55, 50)})
```

**[Lakukan]** Jalankan dan biarkan kelas bereaksi.

Meledak. Garis birunya memantul makin lebar sampai keluar gambar, dan loss akhirnya sekitar 370 juta. Hanya karena eta naik dari 0,45 ke 0,55.

Kenapa? Mari kita lihat langkah pertamanya dengan angka:

```python
g = grad_lembah(np.array(mulai_lembah))
print("gradien di titik awal:", g)
print("langkah GD (eta 0,45):", -0.45 * g)
```

Hasil:

```
gradien di titik awal: [-0.9  6. ]
langkah GD (eta 0,45): [ 0.405 -2.7  ]
```

Ke arah x, gradiennya −0,9, jadi langkahnya 0,4. Ke arah y, gradiennya 6, jadi langkahnya 2,7. Hampir **tujuh kali** lebih besar. Padahal yang kita butuhkan justru kebalikannya: perjalanan ke arah x masih 9 satuan, sedangkan ke arah y hanya 1,5.

Sekarang bagian yang paling indah. Kita bisa menghitung persis apa yang terjadi di setiap arah.

**[Papan]** Tulis pelan-pelan:

```
Arah y: gradien = 4y
        y_baru = y − η·4y = (1 − 4η)·y

        η = 0,45:  y_baru = −0,8 · y    → tanda berbalik, mengecil 20%: zig-zag yang reda
        η = 0,55:  y_baru = −1,2 · y    → tanda berbalik, MEMBESAR 20%: meledak

Arah x: gradien = 0,1x
        x_baru = (1 − 0,1η)·x

        η = 0,45:  x_baru = 0,955 · x   → hanya maju 4,5% per langkah: merangkak
```

Lihat apa yang terjadi. Setiap langkah, y dikalikan (1 − 4η). Kalau angka itu negatif, y berganti tanda: dari atas lembah ke bawah lembah. Itulah zig-zag. Kalau nilai mutlaknya lebih dari 1, y membesar terus: meledak. Batasnya tepat di η = 0,5.

Sementara itu, x hanya dikalikan 0,955 setiap langkah. Setelah 50 langkah: 9 × 0,955⁵⁰ ≈ 0,9. Persis yang kita lihat di gambar.

Jadi inilah masalahnya dalam satu kalimat.

**[Papan]** Garis bawahi:

> **Satu η untuk semua arah. Arah yang curam menentukan batasnya, arah yang landai jadi merangkak.**

Gradient descent tidak bodoh. Dia hanya punya satu ukuran langkah untuk semua arah, dan ukuran itu harus mengikuti arah yang paling curam. Ingat Pekan 2: η yang terlalu besar membuat loss meledak. Sekarang kita tahu siapa yang meledak duluan: arah yang paling curam.

Dua ide hari ini adalah dua cara keluar dari masalah ini.

## Langkah 8. Momentum: bola yang berat (⏱ 72 sampai 82)

**[Papan]** Gambar lembah dari atas lagi. Gambar sebuah kelereng kecil yang memantul zig-zag, lalu di sebelahnya bola bowling yang menggelinding lurus.

Bayangkan dua benda dilepas di lembah ini. Sebuah kelereng ringan dan sebuah bola bowling.

Kelereng yang ringan berbelok setiap kali kemiringan di bawahnya berubah. Lembahnya curam ke samping, jadi dia memantul dari dinding ke dinding. Itu gradient descent: setiap langkah hanya melihat kemiringan **saat ini**.

Bola bowling berbeda. Dia berat. Dia membawa **kecepatan**, dan kecepatan itu tidak mudah berubah. Kalau kemiringan mendorongnya ke kiri, lalu ke kanan, lalu ke kiri lagi, dorongan-dorongan itu **saling meniadakan**. Tapi kalau kemiringan terus mendorongnya ke arah yang sama, ke depan, ke depan, ke depan, dorongan itu **terus bertambah**. Bola bowling makin lama makin cepat.

Lembah kita persis seperti itu. Ke arah y, gradiennya berganti tanda setiap langkah: zig-zag. Ke arah x, gradiennya selalu ke arah yang sama: maju.

Bagaimana menulis "kecepatan" dalam kode? Sangat sederhana.

**[Papan]**

```
v ← β · v + gradien
p ← p − η · v
```

v adalah kecepatan. Setiap langkah, kita **ingat** sebagian besar kecepatan sebelumnya, β · v, lalu **tambahkan** kemiringan yang baru. β = 0,9 artinya "ingat 90% kecepatan sebelumnya". Lalu kita melangkah sesuai kecepatan itu, bukan sesuai gradiennya langsung.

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

Bandingkan dengan `gd`. Hanya dua baris yang berbeda: ada v, dan p melangkah dengan v.

**[Lakukan]** Tekan tombol play pada animasi. Biarkan berjalan sekali tanpa bicara. Lalu putar ulang dan beri komentar.

Lihat bola birunya. Dia memakai eta 0,05, sembilan kali lebih kecil dari GD. Dia tidak zig-zag cepat. Dia bergelombang pelan, karena bola yang berat butuh waktu untuk berbelok. Tapi ke arah x, dia terus mendapat dorongan searah, jadi dia makin cepat. Di akhir, loss-nya 0,005, delapan kali lebih kecil dari GD yang 0,04.

**[Tanya]** Kenapa jalurnya bergelombang, tidak lurus?

*Jawaban: bola yang berat melewati dasar lembah sebelum sempat berbalik. Dia melampaui, lalu kembali. Itu harga dari membawa kecepatan.*

Seberapa cepat bola ini bisa melaju? Kalau gradiennya tetap g, kecepatannya bertambah: g, lalu 1,9g, lalu 2,71g, dan seterusnya, sampai mendekati g / (1 − β). Dengan β = 0,9, itu **10 kali** satu langkah biasa. Itulah kenapa eta 0,05 dengan momentum bisa mengalahkan eta 0,45 tanpa momentum: di arah yang konsisten, langkahnya efektif seperti 0,5.

Sekarang giliran kalian bermain:

```python
coba_slider(momentum)                        # beta = 0: momentum menjadi GD biasa
```

**[Lakukan]** Beri waktu 3 menit untuk menggeser slider. Sarankan percobaan ini:

- **β = 0.** Rumusnya menjadi v = gradien. Itu gradient descent biasa. Momentum adalah generalisasi GD.
- **β = 0,5.** Bola agak berat. Lebih cepat, tetapi masih jauh dari bintang.
- **β = 0,9.** Bola bowling. Sampai di dekat bintang.
- **β = 0,99.** Terlalu berat. Dia meluncur jauh melewati bintang dan terus berayun, seperti bola di mangkuk tanpa gesekan.

**[Papan]** Kalimat untuk diingat:

> **Momentum: terus berjalan ke arah sebelumnya, ditambah sedikit kemiringan baru.**

## Langkah 9. Adam: setiap bobot punya ukuran langkahnya sendiri (⏱ 82 sampai 95)

Momentum menyelesaikan masalah dengan cara yang cerdik: zig-zag saling meniadakan, langkah searah saling menguatkan. Tapi kembali ke kalimat yang kita garis bawahi tadi: **satu η untuk semua arah.** Momentum masih memakai satu η.

Sekarang bayangkan solusi yang lebih langsung.

**[Tanya]** Kalau masalahnya adalah satu η untuk semua arah, solusi paling jelas apa?

*Jawaban: beri setiap arah, setiap bobot, η-nya sendiri. Arah yang curam dapat langkah kecil, arah yang landai dapat langkah besar.*

Persis. Tapi network kita punya 101.770 bobot. Kita tidak mungkin menyetel 101.770 learning rate dengan tangan. Jadi kita biarkan setiap bobot **mengukur dirinya sendiri**.

Idenya begini. Setiap bobot mencatat: "gradienku biasanya sebesar apa?" Lalu langkahnya dibagi dengan ukuran itu.

- Bobot yang gradiennya **selalu besar**, misalnya arah y di lembah kita: dibagi angka besar, jadi langkahnya mengecil.
- Bobot yang gradiennya **selalu kecil**, misalnya arah x: dibagi angka kecil, jadi langkahnya membesar.

Hasilnya, semua bobot melangkah kira-kira **sama jauh**, sekitar η per langkah, tidak peduli seberapa curam arahnya.

**[Papan]**

```
m ← rata-rata gradien          (arah: seperti momentum)
s ← rata-rata gradien²         (ukuran yang biasa, untuk setiap bobot)

langkah = η · m / √s
```

m adalah arah rata-rata, mirip kecepatan di momentum. s adalah rata-rata gradien kuadrat, jadi √s adalah ukuran gradien yang biasa. m / √s artinya "arah, dibagi ukuran biasanya". Kalau gradiennya konsisten, m / √s kira-kira +1 atau −1. Jadi langkahnya kira-kira η, berapa pun besar gradien aslinya.

Itulah **Adam**. Namanya dari *adaptive moment estimation*, tapi yang perlu diingat hanya intuisi di atas.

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

Dua baris `m_hat` dan `s_hat` hanya koreksi kecil. m dan s mulai dari nol, jadi di langkah-langkah awal rata-ratanya terlalu kecil, dan dua baris itu memperbaikinya. Jangan habiskan waktu di sini. `1e-8` hanya untuk mencegah pembagian dengan nol.

Hasil:

```
langkah pertama GD  : [ 0.405 -2.7  ]
langkah pertama Adam: [ 0.49999999 -0.5       ]
```

**[Lakukan]** Tulis kedua baris ini di papan, satu di atas yang lain.

Ini seluruh ide Adam dalam dua baris. Langkah GD: 0,4 ke arah x, 2,7 ke arah y, tujuh kali lebih besar di arah yang curam. Langkah Adam: 0,5 ke arah x, 0,5 ke arah y. **Sama besar.** Adam tidak peduli bahwa arah y empat puluh kali lebih curam. Setiap arah melangkah sejauh η.

Sekarang balapan tiga peserta:

```python
animasi_jalur(lembah, {"GD, eta 0,45": gd(grad_lembah, mulai_lembah, 0.45, 50),
                       "momentum, eta 0,05": momentum(grad_lembah, mulai_lembah, 0.05, 50),
                       "Adam, eta 0,5": adam(grad_lembah, mulai_lembah, 0.5, 50)})
```

**[Lakukan]** Putar animasinya. Tunjuk bola oranye.

Lihat Adam. Dia menyeberangi lembah dengan langkah-langkah besar yang rata, tidak zig-zag. Dia sampai di dekat bintang paling dulu. Lalu dia sedikit melewatinya dan kembali, karena di dalam Adam ada momentum juga, yaitu m. Loss akhirnya 0,0005: delapan puluh kali lebih kecil dari GD.

Hubungkan ke MNIST. Ingat gambar bobot hidden unit pekan lalu? Piksel di pinggir gambar hampir selalu 0, jadi bobotnya hampir tidak pernah mendapat gradien. Piksel di tengah gambar sering terang, jadi bobotnya mendapat gradien besar. Di MNIST ada 101.770 "arah", dan ukurannya sangat berbeda-beda. Adam memberi setiap bobot ukuran langkahnya sendiri, otomatis.

**[Papan]**

> **Adam: setiap bobot melangkah sesuai ukuran gradiennya sendiri, ditambah momentum.**

## Langkah 10. Balapan di Rosenbrock (⏱ 95 sampai 100)

Lembah kita tadi lurus. Sekarang lembah yang lebih licik: fungsi **Rosenbrock**, lembah berbentuk pisang.

**[Papan]** Gambar sebuah lengkungan seperti pisang, dengan bintang di ujung kanan, di (1, 1).

Masuk ke dalam lembah pisang ini mudah, karena dindingnya sangat curam. Yang sulit adalah berjalan **di dasar lembah** yang melengkung, sampai ke ujungnya di (1, 1). Fungsi ini terkenal sebagai ujian untuk optimizer. Kita akan bertemu dia lagi di Pekan 9 dan 10, saat metaheuristik berlomba di fungsi yang sama **tanpa** gradien sama sekali.

**[Tanya]** Tebak: setelah 1.000 langkah, siapa yang paling dekat ke bintang?

*Kumpulkan tebakan dengan mengangkat tangan: GD, momentum, atau Adam.*

```python
balapan = {"GD, eta 0,001": gd(grad_rosenbrock, mulai_rosenbrock, 0.001, 1000),
           "momentum, eta 0,001": momentum(grad_rosenbrock, mulai_rosenbrock, 0.001, 1000),
           "Adam, eta 0,1": adam(grad_rosenbrock, mulai_rosenbrock, 0.1, 1000)}
for nama, J in balapan.items():
    print(f"{nama:22s} posisi akhir {J[-1].round(3)}   loss {rosenbrock(J[-1]):.2g}")
animasi_jalur(rosenbrock, balapan)
```

Hasil:

```
GD, eta 0,001          posisi akhir [-0.66   0.444]   loss 2.8
momentum, eta 0,001    posisi akhir [0.992 0.985]   loss 5.7e-05
Adam, eta 0,1          posisi akhir [0.999 0.998]   loss 6.6e-07
```

**[Lakukan]** Putar animasinya.

Ketiganya jatuh ke dalam lembah dengan cepat. Lalu GD merangkak di dasar lembah dan berhenti di tengah jalan, di (−0,66, 0,44). Momentum dan Adam sampai ke bintang.

**[Tanya]** Kenapa tidak besarkan saja eta untuk GD?

*Jawaban: sama seperti lembah sempit. Dinding lembah pisang sangat curam, jadi η yang lebih besar membuat GD memantul liar. Dengan η = 0,002 saja, dua kali lipat, jalurnya sudah melompat-lompat tidak karuan. Dinding yang curam menentukan batasnya.*

---

# Bagian C: Balapan optimizer di MNIST

## Langkah 11. Ganti satu baris (⏱ 100 sampai 112)

Kita menulis `momentum` dan `adam` sendiri. PyTorch punya versinya juga: `torch.optim.SGD(momentum=0.9)` dan `torch.optim.Adam`. Pertanyaan Karpathy, sekali lagi: apakah sama?

Jangan percaya. Uji.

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

**[Lakukan]** Sebelum menjalankan, tunjuk lima kata di papan: zero_grad, forward (rumus lembahnya), loss, backward, step. Loop yang sama, untuk masalah yang sama sekali berbeda.

Hasil:

```
PyTorch: [0.03124217 0.01439599]
kita   : [0.03124217 0.01439599]
```

Sama sampai 8 digit. `torch.optim.Adam` bukan sihir. Dia adalah sepuluh baris yang barusan kalian ketik.

Sekarang balapan sungguhan, di MNIST. Setiap peserta mulai dari model yang sama (`buat_model()`), dilatih satu epoch. Yang berubah hanya **satu baris**: `opt = ...`.

**[Lakukan]** Isi kolom tebakan di tabel notebook bersama-sama. Minta tebakan untuk setiap baris sebelum menjalankan apa pun.

```python
hasil = {}
model = buat_model()
opt = torch.optim.SGD(model.parameters(), lr=0.05)
hasil["SGD, lr 0,05"] = latih(model, opt)
```

```python
model = buat_model()
opt = torch.optim.SGD(model.parameters(), lr=0.05, momentum=0.9)
hasil["SGD + momentum, lr 0,05"] = latih(model, opt)
```

```python
model = buat_model()
opt = torch.optim.Adam(model.parameters(), lr=0.01)
hasil["Adam, lr 0,01"] = latih(model, opt)
```

```python
model = buat_model()
opt = torch.optim.Adam(model.parameters(), lr=0.1)
hasil["Adam, lr 0,1"] = latih(model, opt)
```

```python
plot_loss(hasil)
```

Hasil:

| Optimizer | Akurasi uji, 1 epoch |
|---|---|
| SGD, lr 0,05 | 91,4% |
| SGD + momentum 0,9, lr 0,05 | 95,8% |
| Adam, lr 0,01 | 96,2% |
| Adam, lr 0,1 | 37,7% |

Tiga pelajaran dari tabel ini.

**Pertama: momentum.** Learning rate sama, 0,05, hanya ditambah `momentum=0.9`, dan akurasinya naik dari 91% ke 96%. Ingat perhitungan bola bowling: dengan β = 0,9, langkah di arah yang konsisten bisa 10 kali lipat. Jadi lr 0,05 dengan momentum berperilaku seperti lr 0,5 tanpa momentum. Dan di langkah 4, SGD dengan lr 0,5 memang mendapat sekitar 96%.

**Kedua: Adam.** Lihat kurva hijau di grafik. Dari batch-batch pertama dia sudah turun paling cepat. Itulah kenapa Adam menjadi pilihan default di banyak proyek: dia jarang perlu disetel banyak.

**Ketiga, dan ini yang paling penting: Adam dengan lr 0,1 gagal.** 37,7%. Kurva merahnya terjebak di loss sekitar 90 untuk waktu yang lama.

**[Tanya]** Kenapa Adam, optimizer yang "pintar", bisa gagal separah ini?

*Jawaban: ingat langkah pertama Adam di lembah: setiap arah melangkah sekitar η. Di MNIST, itu berarti 101.770 bobot masing-masing bergeser sekitar 0,1 dalam satu langkah, semuanya sekaligus. Itu terlalu banyak. Network-nya terlempar jauh dan output-nya jenuh.*

Jadi optimizer yang lebih pintar tidak membebaskan kita dari learning rate. Dia hanya mengubah artinya. Untuk SGD, lr adalah "kalikan gradien dengan ini". Untuk Adam, lr adalah "kira-kira sejauh ini setiap bobot bergeser per langkah". Default PyTorch untuk Adam adalah 0,001, dan sekarang kalian tahu kenapa angkanya kecil.

---

## Penutup (⏱ 112 sampai 120)

**[Lakukan]** Gulir ke sel "Penutup" di notebook. Baca bersama, sambil menunjuk papan.

Mari kita lihat apa yang terjadi hari ini.

Kita mulai dengan fungsi `backward()` delapan baris yang kita turunkan dengan tangan. Kita hapus, kita ganti dengan `loss.backward()`, dan kita buktikan hasilnya sama: 1,462 di rantai kecil, lalu 96,0, 96,8, 97,4 di MNIST. PyTorch tidak melakukan sesuatu yang ajaib. Dia mencatat rantainya saat maju, lalu mengalikan kemiringan saat mundur. Persis yang kita lakukan pekan lalu.

Kita belajar lima kata yang ada di setiap loop training di dunia: **zero_grad, forward, loss, backward, step.** Dan kita melihat apa yang terjadi kalau satu kata hilang: tidak ada error, hanya loss yang melompat-lompat.

Lalu kita melihat masalah gradient descent dengan mata kita sendiri: satu η untuk semua arah, arah yang curam menentukan batasnya, arah yang landai merangkak.

- **Momentum** menjawabnya dengan menjadi bola yang berat: zig-zag saling meniadakan, langkah searah saling menguatkan.
- **Adam** menjawabnya dengan memberi setiap bobot ukuran langkahnya sendiri.
- Dan optimizer apa pun yang dipakai, **learning rate tetap penting.**

Satu hal lagi. Hari ini kita selalu mengukur akurasi di 10.000 gambar uji. Kita memilih lr, memilih optimizer, membandingkan hasil, semuanya dengan melihat angka akurasi uji itu.

**[Tanya]** Apakah ada masalah dengan cara kita memilih itu?

*Biarkan menggantung. Kalau ada yang menjawab "kita jadi menyetel ke data uji", puji dan katakan bahwa itu persis topik pekan depan.*

Pekan depan kita bertanya: apakah network kita benar-benar bagus, atau hanya hafal? Dan bagaimana kita bisa jujur tentang itu? Train, validation, dan test.

Terima kasih untuk hari ini.

---

## Lampiran A. Kalau waktu kurang

Urutan yang dipotong lebih dulu:

1. Langkah 10: jalankan print-nya saja, lewati animasinya (hemat 2 menit).
2. Langkah 6: jalankan sekali dan jelaskan singkat, tanpa gambar dua unit kembar di papan (hemat 2 menit).
3. Langkah 8: waktu slider dipotong menjadi 1 menit, mentor sendiri yang menggeser β = 0 dan β = 0,99 (hemat 2 menit).
4. Langkah 11: jalankan SGD + momentum dan Adam lr 0,1 saja (hemat 3 menit).

**Jangan potong** langkah 3 (bukti bahwa PyTorch sama dengan Pekan 5), langkah 7 (masalah satu η), dan dua baris langkah pertama GD dan Adam di langkah 9. Tiga bagian itu adalah tulang punggung kelas hari ini.

## Lampiran B. Pertanyaan yang sering muncul

**"Kenapa notebook-nya pakai float64? Bukannya PyTorch biasanya float32?"**
Betul, PyTorch biasanya memakai float32 karena lebih cepat, terutama di GPU. Kita memakai float64 hari ini (diatur di sel bantu) supaya angkanya sama persis dengan NumPy Pekan 5. Dengan float32, hasilnya berbeda di digit terakhir: 96,0, 96,9, 97,5.

**"Apa bedanya `torch.no_grad()` dengan `.detach()`?"**
`torch.no_grad()` adalah blok: semua yang terjadi di dalamnya tidak dicatat. `.detach()` adalah untuk satu tensor: "beri aku angkanya saja, tanpa catatan rantainya." Kita memakai `.detach()` saat mengubah tensor ke NumPy atau membandingkan bobot.

**"Kenapa `w -= eta * w.grad` harus di dalam `torch.no_grad()`?"**
Karena update bobot bukan bagian dari rantai yang ingin kita turunkan. Kalau dicatat, langkah backward berikutnya akan ikut berjalan mundur lewat update itu, dan PyTorch akan menolak karena W adalah tensor yang sedang dicatat.

**"Kalau Adam sebagus itu, kenapa orang masih pakai SGD dengan momentum?"**
Pertanyaan bagus, dan para peneliti masih memperdebatkannya. Untuk beberapa jenis masalah, terutama pengenalan gambar dengan network besar, SGD dengan momentum yang disetel dengan baik kadang memberi hasil akhir yang sedikit lebih baik di data uji. Adam lebih cepat dan lebih mudah disetel. Di praktik: mulai dengan Adam, coba SGD dengan momentum kalau ada waktu.

**"Apa arti β₂ = 0,999 di Adam?"**
Seberapa panjang ingatan untuk ukuran gradien. 0,999 berarti s adalah rata-rata dari sekitar 1.000 gradien kuadrat terakhir. Ukuran "biasa" sebuah bobot harus stabil, jadi ingatannya panjang. Arahnya (β₁ = 0,9, sekitar 10 langkah terakhir) boleh berubah lebih cepat.

**"Apakah momentum bisa membuat loss naik?"**
Bisa, untuk sementara. Bola yang berat bisa meluncur melewati dasar lembah dan naik sedikit di sisi lain sebelum kembali. Itu yang terlihat sebagai gelombang di animasi. Dengan β yang terlalu besar, misalnya 0,99, ayunannya bisa lama sekali.

**"Kenapa bobot awal yang terlalu besar buruk?"**
Dengan bobot `normal(0, 1)`, z₁ menjumlahkan 784 piksel dikali bobot yang besar, jadi nilainya sangat besar. Sigmoid di output langsung jenuh, mendekati 0 atau 1, dan loss awalnya sekitar 100 alih-alih 6,9. Network-nya masih belajar, tetapi lambat: sekitar 87% setelah satu epoch, bukan 96%. Teori lengkapnya ada di UDL bagian 7.5.

**"Bagaimana PyTorch tahu turunan `torch.relu` atau `torch.sigmoid`?"**
Setiap operasi di PyTorch datang bersama turunannya, ditulis oleh pengembang PyTorch. Saat berjalan mundur, PyTorch memanggil turunan setiap operasi di catatan rantai, lalu mengalikannya. Itu chain rule, dijalankan otomatis.

## Lampiran C. Isi papan tulis di akhir kelas

```
A. PyTorch       : Pekan 5 tanpa backward()        Target: 96,0 ✓ 96,8 ✓ 97,4 ✓
B. Cara melangkah: GD → momentum → Adam
C. Balapan       : ganti satu baris

zero_grad → forward → loss → backward → step       (zero_grad dilingkari)

lembah(x, y) = 0,05·x² + 2·y²
  y_baru = (1 − 4η)·y     η = 0,45 → −0,8 (zig-zag)    η = 0,55 → −1,2 (meledak)
  x_baru = (1 − 0,1η)·x   η = 0,45 → 0,955 (merangkak)

> Satu η untuk semua arah. Arah yang curam menentukan batasnya, arah yang landai jadi merangkak.

Momentum:  v ← β·v + gradien,   p ← p − η·v
> Terus berjalan ke arah sebelumnya, ditambah sedikit kemiringan baru.

Adam:      langkah = η · m / √s
  langkah pertama GD  : [0,405  −2,7]
  langkah pertama Adam: [0,5    −0,5]
> Setiap bobot melangkah sesuai ukuran gradiennya sendiri, ditambah momentum.
```

Bacaan: UDL bagian 6.3 sampai 6.5, halaman 86 sampai 92 (SGD, momentum, Adam). Pilihan: bagian 7.5 (inisialisasi).
