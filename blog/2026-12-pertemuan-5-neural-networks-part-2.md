---
title: "Geser Sedikit, Hitung Mundur"
description: "Catatan Pertemuan 5 Advance Study Group track AI, ML, dan Optimasi: dari data ke input feature, gradien sebagai geseran kecil, chain rule sebagai rantai geseran, backpropagation, sampai network 784-128-10 dari nol dengan NumPy yang membaca angka tulisan tangan MNIST dengan akurasi 97,4%."
date: 2026-12-12
---

# Geser Sedikit, Hitung Mundur

Pertemuan 4 selesai dengan tombol Play. Kita melihat neural network di TensorFlow Playground menggambar garis, menggabungkannya menjadi bentuk tertutup, lalu mengikuti spiral. Semua itu terjadi begitu saja saat tombol ditekan. Pertemuan 5 membuka apa yang terjadi di balik tombol itu, lalu menulisnya sendiri.

Targetnya MNIST, 70.000 gambar angka tulisan tangan berukuran 28 × 28 piksel. Di akhir pertemuan kita punya network dengan 101.770 parameter, ditulis dari nol dengan NumPy tanpa library deep learning. Network itu membaca angka yang belum pernah dilihatnya dengan akurasi 97,4%.

Pertemuan ini dibagi dua. Selama sekitar 45 menit kami membahas intuisi backpropagation dengan gambar dan satu contoh angka, tanpa kalkulus matriks. Lalu sekitar satu jam dipakai untuk live coding: mahasiswa mengetik bersama mentor di notebook yang hanya berisi satu sel helper.

## Data → input feature → model

Sebelum masuk ke backprop, ada satu pertanyaan yang perlu dijawab dulu. Di Pertemuan 1 input-nya hanya jam belajar, satu angka. Sekarang input-nya gambar. Bagaimana gambar bisa masuk ke model yang sama?

Jawabannya ada di satu tabel:

| Pertemuan | Data | Input feature x | Model |
|---|---|---|---|
| 1 | jam belajar | x: 1 angka | w · x + a |
| 3 | jam belajar dan jam tidur | x₁, x₂: 2 angka | σ(w₁x₁ + w₂x₂ + a) |
| 4 | titik pada cincin | x₁, x₂, atau buatan tangan x₁², x₂² | Playground: hidden layer |
| 5 | gambar sebuah angka | 784 nilai piksel | hidden layer, lalu 10 × Pertemuan 3 |

**Feature** adalah angka yang kita berikan ke model tentang setiap contoh. Urutannya selalu sama: data, lalu input feature, lalu model. Modelnya juga selalu bobot dikali feature ditambah bias. Yang berubah hanya panjang x: 1, 2, lalu 784.

## Gambar hanyalah 784 angka

Setiap piksel MNIST punya kecerahan antara 0 (putih) dan 1 (hitam). Gambar 28 × 28 diratakan baris demi baris menjadi satu deretan 784 angka. Satu gambar menjadi satu baris matriks X, dan setiap piksel mendapat bobotnya sendiri.

![Angka 5 dari MNIST berukuran 28 kali 28 piksel, potongan 6 kali 6 piksel dengan nilai kecerahannya, dan gambar yang diratakan menjadi satu baris angka](img/piksel-angka.png)

> **feature xᵢ = kecerahan piksel ke-i**

Di notebook, potongan di atas cukup satu baris kode: `X_train[0].reshape(28, 28)[5:11, 12:18]`.

## Siapa yang membuat feature-nya?

Di Pertemuan 4 ada percobaan "coba sendiri": data cincin dengan input x₁² dan x₂². Kita sendiri yang memilih feature x₁² + x₂², yaitu kuadrat jarak ke pusat, dan dengan feature itu satu potongan lurus sudah cukup untuk memisahkan cincin.

Untuk gambar, tidak ada orang yang bisa memilih feature seperti itu dengan tangan. Satu piksel saja tidak banyak bercerita: apakah piksel 400 terang? Banyak angka melewati piksel itu. Yang penting adalah bentuk, misalnya goresan, lengkungan, dan sudut. Di sinilah hidden layer bekerja: setiap hidden unit mempelajari satu feature.

![Kiri: data cincin, lalu titik yang sama pada sumbu x₁² + x₂² yang terpisah oleh satu garis lurus. Kanan: bobot 12 hidden unit dari network MNIST, digambar sebagai gambar 28 kali 28 berisi goresan dan gumpalan](img/fitur-tangan-vs-dipelajari.png)

Gambar kanan adalah bobot asli dari network yang kami latih di kelas. Setiap kotak adalah 784 bobot satu hidden unit, disusun kembali menjadi 28 × 28. Merah berarti bobot positif dan biru berarti bobot negatif. Polanya berupa goresan dan gumpalan yang dicari unit itu.

> **Neural network = feature yang dibuatnya sendiri + logistic regression Pertemuan 3 di atasnya.**

Perbedaannya terlihat di angka. Sepuluh logistic regression yang membaca 784 piksel secara langsung, tanpa hidden layer, mencapai sekitar 91% pada data uji. Sepuluh logistic regression yang sama, tetapi membaca 128 feature yang dipelajari hidden layer, mencapai 97,4%.

## Apa yang terjadi saat menekan Play?

Jawabannya gradient descent, sama seperti Pertemuan 2. Setiap parameter θ mengambil satu langkah kecil menuruni loss:

> **θ ← θ − η · ∂L/∂θ**

Untuk itu kita butuh kemiringan ∂L/∂θ untuk setiap parameter, 101.770 angka, di setiap langkah. Apa arti satu kemiringan itu?

Bayangkan kita menggeser satu bobot sedikit saja, sebuah **nudge**. Loss ikut bergeser, kira-kira sebesar kemiringan dikali geseran itu. Kemiringan yang besar berarti bobot ini sedang penting dan layak diubah. Tandanya memberi tahu arah geseran yang menurunkan loss.

![Kurva loss terhadap satu bobot w dengan garis singgung di satu titik: menggeser w sedikit ke kanan mengubah loss kira-kira sebesar kemiringan kali geseran](img/nudge.png)

Jadi gradien bukan vektor abstrak. Gradien adalah daftar kepekaan: untuk setiap bobot, seberapa besar loss bergerak kalau bobot itu digeser sedikit.

## Rantai geseran

Untuk melihat bagaimana kemiringan dihitung, kami memakai network paling kecil: satu neuron per layer, tanpa bias. Input x masuk, dikali w₁, lewat ReLU, dikali w₂, lewat sigmoid, lalu masuk ke loss BCE dari Pertemuan 3.

Geseran pada w₁ berjalan sepanjang rantai itu. w₁ menggeser z₁, z₁ menggeser h₁, h₁ menggeser z₂, dan z₂ menggeser L. Di setiap mata rantai geserannya dikalikan dengan kemiringan mata rantai itu. Itulah **chain rule**.

Kami mengerjakannya dengan angka x = 2, w₁ = 0,5, w₂ = −1, dan target y = 1:

| Langkah | Nilai | Kemiringan lokal |
|---|---|---|
| z₁ = w₁ · x | 1 | ∂z₁/∂w₁ = x = 2 |
| h₁ = ReLU(z₁) | 1 | ∂h₁/∂z₁ = 1 (karena z₁ > 0) |
| z₂ = w₂ · h₁ | −1 | ∂z₂/∂h₁ = w₂ = −1 |
| p = σ(z₂) | 0,269 | |
| L = −ln p | 1,313 | ∂L/∂z₂ = p − y = −0,731 (Pertemuan 3) |

Kemiringan terakhir sudah kita turunkan di Pertemuan 3: sigmoid dan BCE bersama-sama punya turunan p − y. Tidak ada kalkulus baru. Setiap mata rantai adalah kemiringan yang sudah kita kenal.

![Rantai w₁, z₁, h₁, z₂, p, L dengan nilai masing-masing dan kemiringan setiap mata rantai: kali 2, kali 1, kali −1, kali −0,731, hasilnya 1,462](img/rantai-nudge.png)

Kalikan keempatnya:

> **∂L/∂w₁ = 2 × 1 × (−1) × (−0,731) = 1,462**

Lalu kami memeriksanya dengan geseran sungguhan. Kalau w₁ digeser dari 0,50 ke 0,51, perkiraannya loss naik 1,462 × 0,01 = 0,0146. Saat dihitung ulang, loss berubah dari 1,3133 menjadi 1,3279, naik 0,0147. **Chain rule hanyalah pembukuan untuk geseran.**

Pertanyaan untuk kelas: berapa gradien w₂? Rantainya lebih pendek, (p − y) · h₁ = −0,731. Tandanya negatif, jadi menaikkan w₂ menurunkan loss. Masuk akal, karena targetnya y = 1 dan p masih 0,269.

## ReLU adalah gerbang

Turunan ReLU hanya dua kemungkinan. Kalau z positif, kemiringannya 1 dan geseran lewat tanpa berubah. Kalau z negatif, kemiringannya 0 dan geseran berhenti.

![Grafik ReLU: bagian z negatif datar dengan kemiringan 0, geseran berhenti; bagian z positif naik dengan kemiringan 1, geseran lewat](img/relu-gerbang.png)

Seandainya z₁ di contoh tadi negatif, ∂L/∂w₁ = 0: menggeser w₁ sedikit tetap memberi h₁ = 0. Ini sama dengan tampilan hover di Playground pekan lalu. Hanya titik di sisi biru garis sebuah unit yang mengirim kesalahan kembali lewat unit itu. Di kode, gerbang ini cukup ditulis sebagai perkalian dengan (Z > 0).

## Banyak jalur, dijumlahkan

Network MNIST tidak punya satu neuron per layer. Satu hidden unit hⱼ terhubung ke 10 output, jadi geseran pada hⱼ mencapai loss lewat 10 jalur. Kontribusi semua jalur dijumlahkan.

![Satu hidden unit terhubung ke sepuluh output angka 0 sampai 9. Untuk gambar angka 7, output 7 ingin naik dan output lain ingin turun](img/banyak-jalur.png)

> **∂L/∂hⱼ = Σₖ (pₖ − yₖ) · W₂[k, j]**

Setiap output menyumbang dua hal: seberapa salah dia (pₖ − yₖ) dan seberapa besar dia mendengarkan unit ini (W₂[k, j]). Untuk gambar angka 7, output 7 ingin naik karena p₇ − 1 < 0, sedangkan sembilan output lain ingin turun. Hidden unit menerima semua permintaan itu sekaligus, dijumlahkan.

## Empat langkah mundur

Semuanya digabung menjadi empat langkah, berjalan dari output ke input:

| Langkah | Isi | Catatan |
|---|---|---|
| 1 | kesalahan output: p − y | satu angka untuk setiap output, seperti Pertemuan 3 |
| 2 | bobot output: kesalahan × nilai hidden | aturan yang sama dengan logistic regression |
| 3 | kesalahan hidden: jumlah (kesalahan × bobot), lalu gerbang ReLU | banyak jalur, lalu gerbang |
| 4 | bobot hidden: kesalahan hidden × piksel | aturan langkah 2, satu layer di bawahnya |

Urutannya yang penting. Langkah 3 memakai hasil langkah 1, dan langkah 4 memakai hasil langkah 3. Tidak ada yang dihitung dua kali. Langkah 2 dan 4 juga aturan yang sama: kemiringan di output sebuah layer dikali input layer itu.

## Kenapa harus mundur?

Ada cara lain untuk mendapatkan gradien, cara Pertemuan 2: geser setiap bobot sedikit ke atas dan ke bawah, lalu hitung loss-nya. Itu butuh 2 forward pass untuk setiap bobot. Untuk MNIST, berarti 203.540 forward pass untuk satu langkah gradient descent.

![Diagram batang: cara menggeser tiap bobot butuh 203.540 forward pass per langkah, backprop hanya 2 pass](img/biaya-backprop.png)

Backpropagation mendapatkan 101.770 kemiringan itu dari satu forward pass dan satu backward pass. Semua library deep learning melakukan hal ini. Di PyTorch, perintahnya `loss.backward()`, dan itu materi pekan depan.

## Live coding: MNIST dari nol

Sisa pertemuan dipakai untuk mengetik network 784-128-10 bersama-sama:

- 784 piksel masuk ke 128 hidden unit dengan ReLU.
- 128 hidden unit masuk ke 10 output sigmoid, satu untuk setiap angka.
- Setiap output adalah logistic regression Pertemuan 3 yang menjawab satu pertanyaan, misalnya "apakah ini angka 3?". Output terbesar menjadi tebakannya.
- Loss-nya BCE Pertemuan 3, dijumlah atas 10 output lalu dirata-rata atas gambar.

Label diubah menjadi 10 angka (one-hot): untuk angka 5, hanya output 5 yang seharusnya menjawab ya. Bobot awalnya acak kecil, dan forward pass-nya tiga baris:

```python
def forward(X):
    Z1 = X @ W1.T + b1          # (n, 128)
    H = relu(Z1)                # (n, 128)
    P = sigmoid(H @ W2.T + b2)  # (n, 10): satu probabilitas untuk setiap angka
    return P, Z1, H
```

Network acak menebak benar sekitar 13% gambar, tidak jauh dari tebakan asal di antara 10 kelas. Loss-nya sekitar 6,9: setiap output menjawab sekitar 0,5, jadi setiap output menyumbang ln 2 ≈ 0,69, dikali 10.

Lalu backward pass. Setiap baris adalah satu langkah dari tabel empat langkah di atas:

```python
def backward(X, Y):
    P, Z1, H = forward(X)
    n = len(X)
    dS = (P - Y) / n            # langkah 1: kesalahan di setiap output, p - y
    dW2 = dS.T @ H              # langkah 2: kesalahan x nilai hidden
    db2 = dS.sum(axis=0)
    dH = dS @ W2                # langkah 3: jumlah atas 10 output
    dZ1 = dH * (Z1 > 0)         #           lalu gerbang ReLU
    dW1 = dZ1.T @ X             # langkah 4: kesalahan hidden x piksel
    db1 = dZ1.sum(axis=0)
    return dW1, db1, dW2, db2
```

`/ n` muncul karena loss-nya rata-rata atas n gambar. Penjumlahan atas 10 jalur dari bagian sebelumnya cukup satu perkalian matriks, `dS @ W2`. Setiap gradien berbentuk sama dengan bobotnya, misalnya (128, 784) untuk W1.

Sebelum melatih, kami memeriksa beberapa kemiringan dengan cara lambat. Satu bobot digeser naik dan turun sebesar 0,00001, lalu selisih loss-nya dibandingkan dengan hasil backprop. Ini contoh geseran w₁ tadi, tetapi sekarang dalam kode. Untuk keempat bobot yang kami periksa, kedua angka sama sampai 8 digit, misalnya 0,10511297 dan 0,10511297.

## Mini-batch: 64 gambar sekali jalan

Kemiringan dari 60.000 gambar sekaligus memang tepat, tetapi lambat. Kemiringan dari 64 gambar acak hanyalah perkiraan, tetapi murah dan cukup baik untuk melangkah turun. 938 langkah seperti itu sama dengan satu kali melewati seluruh data, yang disebut satu **epoch**.

```python
eta = 0.5
ukuran_batch = 64

for epoch in range(3):
    urutan = rng.permutation(len(X_train))
    for mulai in range(0, len(X_train), ukuran_batch):
        idx = urutan[mulai:mulai + ukuran_batch]
        dW1, db1, dW2, db2 = backward(X_train[idx], Y_train[idx])
        W1 -= eta * dW1
        b1 -= eta * db1
        W2 -= eta * dW2
        b2 -= eta * db2
```

Empat baris update itu adalah loop gradient descent Pertemuan 2. Loss per batch naik turun, tetapi arahnya turun:

![Loss setiap batch 64 gambar selama 3 epoch: naik turun tetapi menurun cepat, dengan rata-rata 50 batch yang turun mulus](img/loss-mini-batch.png)

Di Colab, setiap epoch hanya butuh beberapa detik. Akurasi pada 10.000 gambar uji yang tidak pernah dipakai untuk training:

| Epoch | Akurasi uji |
|---|---|
| 1 | 96,0% |
| 2 | 96,8% |
| 3 | **97,4%** |

Dari 10.000 gambar uji, 259 ditebak salah. Saat kami melihatnya bersama, banyak di antaranya angka yang manusia pun ragu membacanya.

![Atas: sepuluh gambar uji pertama dengan tebakan network, semuanya benar. Bawah: delapan gambar yang ditebak salah, misalnya 9 yang ditebak 8 dan 4 yang ditebak 2](img/prediksi-mnist.png)

Terakhir kami menggambar bobot W1 setiap hidden unit sebagai gambar 28 × 28. Hasilnya gambar goresan dan gumpalan di bagian "Siapa yang membuat feature-nya?" di atas. Itulah feature yang dibuat network sendiri dengan backprop.

## Coba sendiri

Bagian terakhir notebook adalah eksperimen: ubah jumlah hidden unit atau learning rate, tebak dulu hasilnya, lalu jalankan. Hasil kami (3 epoch, seed yang sama):

| n_hidden | eta | Akurasi uji | Catatan |
|---|---|---|---|
| 128 | 0,5 | 97,4% | pengaturan di kelas |
| 128 | 0,05 | 94,2% | langkah terlalu kecil, masih terus membaik |
| 128 | 3 | 11,3% | langkah terlalu besar, seperti η yang terlalu besar di Pertemuan 2 |
| 16 | 0,5 | 93,7% | feature lebih sedikit |
| 512 | 0,5 | 97,8% | sedikit lebih baik, waktunya lebih dari dua kali |

## Ringkasan

1. Data menjadi input feature, lalu masuk ke model. Untuk gambar, feature-nya adalah 784 nilai piksel.
2. Hidden layer membuat feature-nya sendiri. Output layer-nya adalah sepuluh logistic regression Pertemuan 3 yang membaca feature itu.
3. Gradien adalah daftar kepekaan: loss berubah kira-kira sebesar kemiringan × geseran.
4. Chain rule adalah rantai geseran. Di setiap mata rantai, geserannya dikali kemiringan mata rantai itu. ReLU meneruskan geseran (kemiringan 1) atau menghentikannya (kemiringan 0).
5. Backpropagation berjalan mundur dan memakai ulang setiap langkah, sehingga semua 101.770 kemiringan didapat dari satu forward pass dan satu backward pass.

## Pekan depan

Hari ini setiap baris backward pass kita tulis sendiri. Pekan depan kita pindah ke PyTorch: tensor dan autograd, yaitu `loss.backward()` yang menjalankan backward pass hari ini untuk kita. Network MNIST yang sama kita bangun ulang di PyTorch, dan pemeriksaan kemiringan hari ini menjadi cara kita memastikan angkanya sama. Setelah itu kita melihat cara melangkah yang lebih pintar dari gradient descent biasa: momentum dan Adam.

Bacaan untuk Pertemuan 6: UDL (Understanding Deep Learning, Simon J. D. Prince) bagian 7.1 sampai 7.4, halaman 96 sampai 107, sebagai pengulangan pertemuan ini, dan bagian 6.3 sampai 6.5, halaman 86 sampai 92.
