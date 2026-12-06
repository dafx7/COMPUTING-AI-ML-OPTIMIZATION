---
title: "Lulus atau Tidak: Garis Lurus Tidak Cukup"
description: "Catatan Pertemuan 3 Advance Study Group track AI, ML, dan Optimasi: logistic regression dari sigmoid, decision boundary, binary cross-entropy, penurunan gradien p − y, sampai jebakan akurasi 95%."
date: 2026-11-28
---

# Lulus atau Tidak: Garis Lurus Tidak Cukup

Di Pertemuan 2 kami menutup dengan pertanyaan: bagaimana kalau jawabannya hanya 0 atau 1? Pertemuan 3 memakai data 20 mahasiswa. Untuk setiap mahasiswa kita tahu jam belajarnya (0,5 sampai 10 jam) dan apakah dia lulus (y = 1) atau tidak (y = 0). Tugasnya: dari jam belajar, tebak lulus atau tidak.

Hal pertama yang kami coba adalah alat yang sudah ada, garis least squares dari Pertemuan 1. Hasilnya ŷ = 0,1263x − 0,1632. Di 0 jam garis ini memberi −0,16, dan di 10,5 jam memberi 1,16. "Peluang lulus" sebesar −16% atau 116% tidak ada artinya.

![Garis lurus least squares keluar dari rentang 0 sampai 1, sedangkan kurva sigmoid tetap di antara 0 dan 1](img/garis-vs-sigmoid.png)

## Sigmoid: menjepit angka ke antara 0 dan 1

Garisnya tetap kita pakai, tetapi hasilnya dimasukkan ke sebuah fungsi yang menjepit semua angka ke antara 0 dan 1. Fungsi itu adalah **sigmoid**:

> **σ(z) = 1 / (1 + e^(−z))**

Modelnya menjadi dua langkah. Pertama hitung z = w·x + a seperti biasa, lalu ubah menjadi probabilitas:

> **p = σ(w·x + a)**

Supaya tidak abstrak, kami menghitung tiga nilai dengan tangan untuk w = 1 dan a = −5:

| x (jam) | z = x − 5 | e^(−z) | p = 1 / (1 + e^(−z)) |
|---|---|---|---|
| 3 | −2 | 7,389 | 0,119 |
| 5 | 0 | 1 | 0,5 |
| 7 | 2 | 0,135 | 0,881 |

Kalau z sangat negatif, e^(−z) sangat besar dan p mendekati 0. Kalau z sangat positif, e^(−z) mendekati 0 dan p mendekati 1. Tepat di z = 0, p = 0,5.

## Decision boundary

Probabilitas harus diubah menjadi keputusan. Aturannya: tebak lulus kalau p ≥ 0,5. Karena p = 0,5 tepat saat z = 0, batasnya ada di

| Persamaan | Alasan |
|---|---|
| w·x + a = 0 | p = 0,5 tepat saat z = 0 |
| **x = −a / w** | selesaikan untuk x |

Titik ini disebut **decision boundary**. Untuk w = 1 dan a = −5, batasnya di 5 jam: di bawah 5 jam tebak tidak lulus, di atasnya tebak lulus.

## Tiga model, akurasi sama

Lalu kami membandingkan tiga model yang batasnya sama-sama di 5 jam:

| Model | w | a | Akurasi | p di 7 jam |
|---|---|---|---|---|
| A | 1 | −5 | 85% | 0,881 |
| B | 0,3 | −1,5 | 85% | 0,646 |
| C | 3 | −15 | 85% | 0,998 |

![Tiga kurva sigmoid dengan decision boundary yang sama di 5 jam: B landai, A sedang, C hampir seperti anak tangga](img/tiga-model.png)

Ketiganya salah pada mahasiswa yang sama: yang belajar 3,5 jam tetapi lulus, serta yang belajar 5,5 dan 7 jam tetapi tidak lulus. Akurasinya sama, jadi akurasi tidak bisa memilih model mana yang lebih baik. Padahal ketiganya jelas berbeda. Untuk mahasiswa 7 jam yang tidak lulus, model C berkata "99,8% lulus", sangat yakin dan salah. Model B hanya berkata 64,6%.

Kita butuh ukuran yang melihat **seberapa yakin** model, tidak hanya benar atau salah.

## Binary cross-entropy

Untuk mahasiswa yang lulus (y = 1), penaltinya −ln p. Untuk yang tidak lulus (y = 0), penaltinya −ln(1 − p). Keduanya digabung menjadi satu rumus:

> **ℓ = −[ y · ln p + (1 − y) · ln(1 − p) ]**

Kalau y = 1, suku kedua hilang. Kalau y = 0, suku pertama hilang. Loss untuk seluruh data adalah rata-ratanya, disebut **binary cross-entropy (BCE)**.

Mengapa logaritma? Bandingkan dengan error kuadrat (1 − p)² untuk mahasiswa yang lulus:

| p | −ln p (BCE) | (1 − p)² |
|---|---|---|
| 0,9 | 0,105 | 0,01 |
| 0,5 | 0,693 | 0,25 |
| 0,1 | 2,303 | 0,81 |
| 0,01 | 4,605 | 0,98 |

Error kuadrat tidak pernah lebih dari 1, seberapa pun yakinnya model salah. −ln p terus naik tanpa batas saat p mendekati 0.

![Penalti untuk mahasiswa yang lulus: −ln p naik tanpa batas di dekat p = 0, sedangkan (1 − p)² berhenti di 1](img/penalti.png)

Dengan BCE, ketiga model akhirnya bisa dibedakan:

| Model | BCE | Penalti mahasiswa 7 jam (−ln(1 − p)) |
|---|---|---|
| A | 0,365 | 2,13 |
| B | 0,468 | 1,04 |
| C | 0,661 | 6,00 |

Model C, yang akurasinya sama, mendapat loss paling besar karena satu kesalahan yang sangat yakin.

## Kenapa tidak MSE saja?

Selain penaltinya terbatas, ada alasan kedua yang muncul saat kami menghitung gradien. Ambil mahasiswa yang lulus (y = 1), tetapi model memberi p = 0,01. Gradien terhadap z:

- dengan BCE: p − y = **−0,99**
- dengan MSE: 2(p − y) · p(1 − p) = **−0,0196**

Model sedang salah besar, tetapi gradien MSE hampir nol karena faktor p(1 − p) mengecil saat sigmoid sudah jenuh. Langkahnya jadi sangat pendek tepat saat model paling butuh dikoreksi. Dengan BCE faktor itu hilang, seperti yang kami turunkan di bagian berikutnya.

## Menurunkan gradien

Kami menurunkan gradien BCE bersama di papan, dalam tiga potong.

**Turunan sigmoid**

| Persamaan | Alasan |
|---|---|
| σ(z) = (1 + e^(−z))^(−1) | tulis ulang sebagai pangkat −1 |
| σ′(z) = e^(−z) / (1 + e^(−z))² | aturan rantai |
| = [1 / (1 + e^(−z))] · [e^(−z) / (1 + e^(−z))] | pisahkan menjadi dua pecahan |
| **σ′(z) = σ(z) · (1 − σ(z))** | pecahan kedua sama dengan 1 − σ(z) |

**Turunan loss terhadap z**

| Persamaan | Alasan |
|---|---|
| ∂ℓ/∂p = −y/p + (1 − y)/(1 − p) | turunan dari −ln p dan −ln(1 − p) |
| = (p − y) / [p(1 − p)] | samakan penyebutnya |
| ∂ℓ/∂z = ∂ℓ/∂p · ∂p/∂z | aturan rantai |
| = (p − y) / [p(1 − p)] · p(1 − p) | ∂p/∂z = σ′(z) = p(1 − p) |
| **∂ℓ/∂z = p − y** | p(1 − p) saling meniadakan |

Hasil yang sangat sederhana: **gradien terhadap z adalah prediksi dikurangi jawaban.**

**Turunan terhadap w dan a**

Karena z = w·x + a, ∂z/∂w = x dan ∂z/∂a = 1. Rata-ratakan untuk semua n data:

> **∂BCE/∂w = (1/n) Σ (pᵢ − yᵢ) · xᵢ**
> **∂BCE/∂a = (1/n) Σ (pᵢ − yᵢ)**

Bandingkan dengan gradien MSE dari Pertemuan 2, −(2/n) Σ xᵢ eᵢ dengan eᵢ = yᵢ − ŷᵢ. Bentuknya hampir sama: selisih antara prediksi dan jawaban, dikali x. Yang berbeda hanya isi prediksinya, sekarang pᵢ = σ(w·xᵢ + a).

## Tidak ada rumus, jadi gradient descent

Untuk least squares kami bisa menyamakan gradien dengan nol lalu menyelesaikannya. Di sini pᵢ ada di dalam sigmoid, dan persamaan Σ (pᵢ − yᵢ) · xᵢ = 0 tidak bisa diselesaikan dengan aljabar. Ini persis situasi yang disiapkan Pertemuan 2: gradien bisa dihitung di titik mana pun, jadi kita ikuti saja.

Satu langkah dari w = 0, a = 0 dengan η = 0,3: semua p = 0,5, jadi ∂BCE/∂w = (1/20) Σ (0,5 − yᵢ)xᵢ = −1,05 dan ∂BCE/∂a = 0 (10 lulus, 10 tidak). Hasilnya w = 0 − 0,3 · (−1,05) = **0,315** dan a tetap **0**.

## Live coding

Seperti pekan lalu, fungsi data dan grafik sudah disiapkan. Yang kami tulis bersama hanya model, loss, gradien, dan loop-nya. Loop `gradient_descent` hampir sama dengan pekan lalu.

```python
import numpy as np

x = np.arange(1, 21) * 0.5                       # jam belajar: 0,5 sampai 10
y = np.array([0,0,0,0,0,0,1,0,0,1,
              0,1,1,0,1,1,1,1,1,1], dtype=float) # 1 = lulus

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

def prediksi(w, a, x=x):
    return sigmoid(w * x + a)

def bce(w, a, x=x, y=y):
    p = prediksi(w, a, x)
    return -np.mean(y * np.log(p) + (1 - y) * np.log(1 - p))

def gradien(w, a, x=x, y=y):
    p = prediksi(w, a, x)
    gw = np.mean((p - y) * x)
    ga = np.mean(p - y)
    return gw, ga

def gradient_descent(w, a, eta, langkah, x=x, y=y):
    riwayat = [(w, a, bce(w, a, x, y))]
    for t in range(langkah):
        gw, ga = gradien(w, a, x, y)
        w, a = w - eta * gw, a - eta * ga
        riwayat.append((w, a, bce(w, a, x, y)))
    return riwayat

w, a, loss = gradient_descent(0, 0, eta=0.3, langkah=3000)[-1]
print(w, a, loss)   # 0.8708  -4.5718  0.3592
print(-a / w)       # 5.25 jam
```

Hasilnya w = 0,8708, a = −4,5718, BCE 0,3592, dengan decision boundary di **5,25 jam**. Ini kurva oranye di grafik pertama.

Ada satu hal yang menarik. Model hasil gradient descent ini akurasinya **80%**, lebih rendah dari model A (85%), padahal BCE-nya lebih kecil (0,359 dibanding 0,365). Yang diminimalkan gradient descent adalah loss, dan akurasi tidak ikut dihitung di dalamnya. Loss adalah yang kita optimalkan karena bisa diturunkan. Akurasi adalah yang kita laporkan. Keduanya tidak selalu bergerak bersama.

## Learning rate lagi

Sapuan learning rate dari pekan lalu kami ulang, kali ini dengan anggaran 300 langkah:

| η | BCE setelah 300 langkah |
|---|---|
| 0,01 | 0,5706 |
| 0,03 | 0,4927 |
| 0,1 | 0,3993 |
| 0,3 | 0,3636 |
| 0,4 | 0,3608 |
| **0,5** | **0,3596** |
| 0,6 | 0,3765 |
| 0,7 | 0,4535 |
| 0,8 | 0,4348 |
| 1 | 0,6891 |
| 3 | 1,0237 |

![BCE setelah 300 langkah terhadap learning rate (skala log): turun sampai η = 0,5, lalu naik lagi](img/sweep-bce.png)

Polanya mirip pekan lalu: makin besar makin baik, sampai titik tertentu. Bedanya, di sini tidak ada tebing yang meledak ke tak hingga. Dengan η = 1, loss di 50 langkah pertama sempat melonjak sampai 4,66, dan sampai langkah ke-300 masih naik turun antara 0,49 dan 0,70. Bahkan η = 0,5 yang terbaik sempat melonjak ke 1,61 di awal sebelum turun. Untuk lembah yang bukan parabola, batas aman η tidak bisa dihitung dengan rumus (1 − 2ηc) dari pekan lalu. Kita harus mencarinya.

## Dua fitur

Lalu kami menambah satu fitur: jam tidur. Data baru berisi 40 mahasiswa (18 lulus, 22 tidak), dan modelnya menjadi

> **p = σ(w₁·x₁ + w₂·x₂ + a)**

Gradiennya sama, hanya ada satu baris tambahan untuk w₂: (1/n) Σ (pᵢ − yᵢ) · x₂ᵢ. Dengan η = 0,3 dan 3000 langkah: w₁ = 0,8925, w₂ = 0,9588, a = −11,0977, BCE 0,2836, akurasi 90%. Loss sempat melonjak sampai sekitar 3,08 di awal sebelum turun. Dengan η = 0,1 hasil akhirnya sedikit lebih buruk (BCE 0,2963).

![Decision boundary dua fitur: garis lurus memisahkan mahasiswa yang lulus (kanan atas) dari yang tidak (kiri bawah)](img/boundary-dua-fitur.png)

Decision boundary-nya sekarang adalah garis w₁·x₁ + w₂·x₂ + a = 0. Dengan satu fitur batasnya titik, dengan dua fitur garis, dengan tiga fitur bidang datar. Yang penting: **logistic regression selalu memberi batas yang lurus.**

## Jebakan akurasi 95%

Penutup pertemuan ini adalah contoh dari deteksi penipuan. Ada 1.000 transaksi: 950 normal dan 50 penipuan. Sebuah "model" yang selalu menjawab "normal" mendapat akurasi **95%** dan menangkap **0 dari 50** penipuan.

Akurasi tinggi bisa berarti tidak ada apa-apa kalau satu kelas jauh lebih banyak dari yang lain. Sebelum memercayai angka akurasi, selalu tanyakan: berapa akurasi model yang selalu menebak kelas terbanyak? Ukuran yang lebih jujur untuk kasus seperti ini akan kami bahas di pertemuan tentang evaluasi.

## Pekan depan

Logistic regression selalu memberi batas yang lurus. Bagaimana kalau datanya berbentuk cincin, dengan satu kelas di tengah dan kelas lain mengelilinginya? Tidak ada garis lurus yang bisa memisahkannya. Pekan depan kami membuka **neural network**, yang dibangun dari banyak unit seperti yang kita buat hari ini, dan mencobanya langsung di TensorFlow Playground, tanpa kode.

Bacaan untuk Pertemuan 4: UDL (Understanding Deep Learning, Simon J. D. Prince) bagian 3.1 sampai 3.4, halaman 25 sampai 35.
