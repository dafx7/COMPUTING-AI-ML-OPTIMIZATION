---
title: "Satu Hidden Unit, Satu Garis"
description: "Catatan Pertemuan 4 Advance Study Group track AI, ML, dan Optimasi: neural network di TensorFlow Playground, dari data yang tidak linearly separable, ReLU, satu hidden unit sama dengan satu garis, sampai tantangan spiral."
date: 2026-12-05
---

# Satu Hidden Unit, Satu Garis

Pertemuan 3 ditutup dengan satu kalimat: **logistic regression selalu memberi decision boundary yang lurus.** Model kita menebak kelas 1 kalau p ≥ 0,5, yaitu saat w₁·x₁ + w₂·x₂ + a ≥ 0. Batasnya w₁·x₁ + w₂·x₂ + a = 0, dan itu persamaan garis lurus.

Garis lurus cukup kalau datanya **linearly separable**: ada satu garis lurus yang menaruh semua titik kelas 1 di satu sisi dan semua titik kelas 0 di sisi lain. Banyak data tidak seperti itu. Contoh paling sederhana adalah cincin: satu kelas berkumpul di tengah, kelas lain mengelilinginya. Garis mana pun yang kita tarik selalu memotong cincin luarnya. Pada data cincin kami, logistic regression hanya mencapai akurasi 61%, sama dengan model yang selalu menjawab "kelas luar".

Tujuan akhir kita adalah MNIST: 70.000 gambar angka tulisan tangan berukuran 28 × 28 piksel. Untuk membedakan angka 3 dan 8, batasnya jauh dari lurus. Jadi pertanyaan hari ini: **bagaimana membuat decision boundary yang bisa bengkok?**

Pertemuan ini sengaja tanpa kode dan tanpa notebook. Semuanya kami kerjakan di [TensorFlow Playground](https://playground.tensorflow.org), situs gratis yang melatih neural network kecil langsung di browser.

## Mengenal Playground

Yang perlu diatur sebelum mulai:

| Bagian | Pengaturan |
|---|---|
| Activation | ReLU (default-nya Tanh) |
| Problem type | Classification |
| Input (features) | hanya x₁ dan x₂ |
| Hidden layers | tombol + dan − untuk layer dan jumlah unit |
| Tombol Play | mulai atau hentikan training |

Gambar besar di kanan adalah output. Biru berarti kelas +1, oranye berarti kelas −1, dan putih berarti di tengah-tengah. Di atasnya ada **test loss**, loss pada titik-titik yang tidak dipakai untuk training.

Langkah pertama kami pakai data dua kelompok (ikon kiri bawah) tanpa hidden layer sama sekali. x₁ dan x₂ langsung masuk ke output, jadi modelnya persis logistic regression dari pekan lalu. Hasilnya satu garis lurus yang memisahkan kedua kelompok, dan test loss turun ke 0,000 dalam beberapa ratus epoch.

## Cincin: satu hidden unit, satu garis

Lalu datanya diganti ke cincin (ikon kiri atas), masih tanpa hidden layer. Boundary-nya tetap lurus dan pucat, dan test loss berhenti di sekitar 0,53. Model ini tidak bisa berbuat lebih baik.

Sebelum menambah unit, kami perlu dua fungsi:

> **ReLU(z) = max(0, z)**
> **σ(z) = 1 / (1 + e^(−z))**

Sigmoid sudah kita kenal dari pekan lalu. ReLU lebih sederhana lagi: angka negatif menjadi 0, angka positif dibiarkan.

![Grafik ReLU, nol untuk z negatif lalu naik lurus, di samping grafik sigmoid yang naik dari 0 ke 1](img/relu-sigmoid.png)

Satu **hidden unit** menghitung

> **h = ReLU(w₁·x₁ + w₂·x₂ + a)**

Di dalam ReLU ada garis lurus yang sama dengan pekan lalu. Di satu sisi garis, w₁·x₁ + w₂·x₂ + a negatif, jadi h = 0. Di sisi lain, h makin besar semakin jauh titiknya dari garis. Di Playground ini bisa dilihat langsung: arahkan mouse ke kotak kecil sebuah unit, dan gambar output berganti menjadi output unit itu. Sisi putih adalah h = 0, sisi biru adalah h yang tumbuh.

![Tiga panel: cincin tanpa hidden layer dengan boundary lurus, output satu hidden unit yang putih di satu sisi garis, dan output network dengan satu unit yang juga hanya satu garis](img/ring-satu-unit.png)

Jadi **satu hidden unit menggambar satu garis.** Dengan satu unit test loss turun sedikit ke sekitar 0,42, tetapi boundary-nya masih satu garis.

## Setiap unit menambah satu garis

Kami menambah unit satu per satu, dan setiap kali mahasiswa menebak dulu bentuknya sebelum menekan Play:

| Hidden unit | Bentuk boundary | Test loss (sekitar) |
|---|---|---|
| 0 | satu garis | 0,53 |
| 1 | satu garis | 0,42 |
| 2 | baji (dua garis) | 0,25 |
| 3 | bentuk tertutup | 0,007 |

![Output network pada data cincin dengan 1, 2, 3, dan 4 hidden unit: satu garis, baji, segi banyak tertutup, segi banyak yang lebih bulat](img/tambah-unit.png)

Tiga garis sudah cukup untuk mengurung titik-titik di tengah. Angka test loss di atas berasal dari percobaan kami saat menyiapkan kelas. Bobot awalnya acak, jadi hasil setiap orang sedikit berbeda.

Bagaimana tiga garis itu digabung? Output menjumlahkan ketiga nilai hidden dengan bobotnya sendiri:

> **output = v₁·h₁ + v₂·h₂ + v₃·h₃ + c**

Titik yang berada di sisi putih ketiga garis punya h₁ = h₂ = h₃ = 0, jadi output-nya hanya c. Itulah daerah tertutup di tengah. Titik di luar daerah itu berada di sisi biru paling tidak satu garis, dan nilai h itu mendorong output ke kelas lain.

![Output tiga hidden unit masing-masing, setiap unit satu garis dengan arah berbeda, dan output network yang menggabungkannya menjadi bentuk tertutup](img/tiga-unit.png)

## Tanpa ReLU, tidak ada lengkungan

Apa yang dikerjakan ReLU sebenarnya? Kami mengganti activation ke **Linear**, artinya h = w₁·x₁ + w₂·x₂ + a tanpa dijepit apa pun, lalu memakai 6 unit. Hasilnya satu garis lurus lagi, test loss sekitar 0,52. Dengan ReLU, 6 unit yang sama memberi bentuk tertutup.

![Data cincin dengan 6 hidden unit: activation Linear tetap memberi satu garis lurus, activation ReLU memberi bentuk tertutup](img/linear-vs-relu.png)

Alasannya bisa ditulis dalam satu baris aljabar. Dengan activation Linear dan 6 unit, setiap hⱼ = wⱼ·x + aⱼ, sehingga

| Persamaan | Alasan |
|---|---|
| output = v₁h₁ + … + v₆h₆ + c | output menjumlahkan semua unit |
| = v₁(w₁·x + a₁) + … + v₆(w₆·x + a₆) + c | masukkan hⱼ = wⱼ·x + aⱼ |
| **= (v₁w₁ + … + v₆w₆)·x + (v₁a₁ + … + v₆a₆ + c)** | kelompokkan suku x dan suku konstanta |

Hasilnya satu bobot dikali x ditambah satu konstanta: garis lurus lagi, berapa pun jumlah unit atau layer-nya. **Garis ditambah garis tetap garis. Semua lengkungan datang dari activation.**

## Spiral: satu layer tidak cukup

Berikutnya data spiral (ikon kanan bawah): dua lengan yang saling melilit. Kami memakai satu hidden layer dengan 8 unit, jumlah maksimum di Playground. Setelah sekitar 1.700 epoch test loss masih sekitar 0,51. Delapan garis tidak bisa mengikuti dua lengan yang berputar.

Lalu kami menambah layer. Dengan tiga hidden layer masing-masing 8 unit (8-8-8), test loss turun ke sekitar 0,045 setelah 1.500 sampai 1.700 epoch.

![Spiral dengan 1 hidden layer 8 unit gagal mengikuti lengannya, sedangkan 3 hidden layer 8-8-8 mengikuti kedua lengan](img/spiral.png)

Kotak-kotak kecil di setiap layer menunjukkan apa yang terjadi. Layer pertama masih menggambar garis. Layer kedua menerima garis-garis itu sebagai input, jadi yang digambarnya sudah berupa bentuk dari garis. Layer ketiga menggabungkan bentuk-bentuk itu menjadi bentuk yang lebih rumit lagi.

![Tampilan Playground untuk network 8-8-8 pada spiral: kotak di layer pertama berupa garis, di layer berikutnya berupa bentuk yang makin rumit, test loss 0,045](img/spiral-8-8-8-network.png)

## Tantangan spiral

Sisa waktu dipakai untuk tantangan dalam tim. Aturannya:

| Aturan | Nilai |
|---|---|
| Data | spiral |
| Input | hanya x₁ dan x₂ |
| Activation | ReLU |
| Noise, ratio, regularization | 0, 50%, None |
| Bebas diatur | jumlah layer, unit per layer, learning rate, batch size, lama training |

Pemenangnya adalah tim yang mencapai **test loss di bawah 0,1 dengan jumlah hidden unit paling sedikit.** Sebagai pembanding, percobaan kami sebelum kelas: 8-8-8 (24 unit) mencapai 0,042, dan 6-6-4 (16 unit) mencapai 0,016 setelah sekitar 2.300 epoch.

Beberapa hal yang sering terjadi selama tantangan, dan semuanya sudah kita kenal:

- **Loss naik turun:** learning rate terlalu besar, seperti η yang terlalu besar di Pertemuan 2. Coba 0,01.
- **Loss turun sangat pelan:** learning rate terlalu kecil, atau memang perlu ditunggu. Spiral butuh 1.000 epoch lebih.
- **Training loss rendah, test loss tinggi:** boundary-nya hanya cocok untuk titik training. Topik ini kita bahas di Pertemuan 7.
- **Terjebak di boundary yang jelek:** tombol Reset (↺) memberi bobot awal acak yang baru.

## Berapa angka yang dipelajari?

Setiap layer punya (jumlah input × jumlah unit) bobot, ditambah satu bias untuk setiap unit:

| Network | Hitungan | Jumlah parameter |
|---|---|---|
| 2-3-1 (cincin) | (2·3 + 3) + (3·1 + 1) | 13 |
| 2-8-8-8-1 (spiral) | (2·8 + 8) + (8·8 + 8) + (8·8 + 8) + (8·1 + 1) | 177 |
| 784-128-10 (MNIST) | (784·128 + 128) + (128·10 + 10) | 101.770 |

Logistic regression pekan lalu punya 3 parameter untuk dua fitur. Network spiral kecil saja sudah punya 177, dan network sederhana untuk MNIST punya lebih dari seratus ribu. Setiap kali kita menekan Play, Playground mencari semua angka itu sekaligus.

## Coba sendiri di rumah

Kalau masih penasaran, ada beberapa percobaan lain di Playground:

- **XOR** (ikon kanan atas): tanpa hidden layer pasti gagal. Berapa hidden unit paling sedikit yang bisa memisahkannya?
- **Noise 50:** apakah network spiral kalian masih bekerja kalau kedua kelas bercampur?
- **Learning rate 3 atau 10:** apa yang terjadi pada loss?
- **Cincin dengan input x₁² dan x₂², tanpa hidden layer:** cincinnya langsung terpisah dengan boundary yang "lurus", karena x₁² + x₂² adalah kuadrat jarak ke pusat.

![XOR tanpa hidden layer gagal dengan boundary lurus, sedangkan cincin dengan input x₁² dan x₂² terpisah tanpa hidden layer](img/coba-sendiri.png)

Percobaan terakhir itu penting. Di sana kita sendiri yang memilih input yang bagus. Untuk cincin itu mudah, tetapi untuk gambar 28 × 28 piksel tidak ada orang yang bisa memilih input seperti itu dengan tangan. Hidden layer mempelajari input yang berguna itu sendiri.

## Ringkasan

1. Satu hidden unit menggambar satu garis: nol di satu sisi, tumbuh di sisi lain.
2. Output menggabungkan garis-garis itu, sehingga beberapa unit sudah bisa membuat bentuk tertutup.
3. Garis ditambah garis tetap garis. Lengkungan datang dari activation seperti ReLU.
4. Layer tambahan menggabungkan bentuk dari layer sebelumnya menjadi bentuk yang lebih rumit.

## Pekan depan

Hari ini training cukup dengan menekan Play. Pekan depan kita membuka apa yang terjadi di baliknya. Jawabannya gradient descent, sama seperti Pertemuan 2: setiap parameter, 177 angka untuk network spiral, bergerak menuruni loss. Untuk itu kita butuh turunan loss terhadap setiap parameter, dan **backpropagation** menghitung semuanya dalam satu kali jalan mundur. Network dan backprop-nya akan kita tulis sendiri dengan NumPy.

Bacaan untuk Pertemuan 5: UDL (Understanding Deep Learning, Simon J. D. Prince) bagian 3.1 sampai 3.4, halaman 25 sampai 35, sebagai pengulangan pertemuan ini, dan bagian 7.1 sampai 7.5, halaman 96 sampai 110.
