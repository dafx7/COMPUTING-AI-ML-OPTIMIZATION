# Pertemuan 4: Tantangan Spiral

Buka [playground.tensorflow.org](https://playground.tensorflow.org). Kerjakan dalam tim.

## Aturan

| Pengaturan | Nilai |
|---|---|
| Data | Spiral (ikon kanan bawah) |
| Input (features) | hanya x₁ dan x₂ |
| Activation | ReLU |
| Noise | 0 |
| Ratio of training to test data | 50% |
| Regularization | None |
| Problem type | Classification |

Bebas diatur: jumlah hidden layer, jumlah unit per layer, learning rate, batch size, dan lamanya training.

**Target:** test loss di bawah 0,1 dengan **jumlah hidden unit sesedikit mungkin**.

## Hasil tim

| | |
|---|---|
| Nama anggota | |
| Hidden layer dan unit (misalnya 6-6-4) | |
| Jumlah hidden unit total | |
| Jumlah parameter (bobot + bias) | |
| Learning rate | |
| Epoch | |
| Test loss | |
| Training loss | |

Lampirkan screenshot layar Playground saat test loss di bawah 0,1.

Cara menghitung parameter: setiap layer punya (jumlah input × jumlah unit) bobot ditambah satu bias per unit. Contoh 2-8-8-8-1: (2·8 + 8) + (8·8 + 8) + (8·8 + 8) + (8·1 + 1) = 177.

## Pertanyaan (dua sampai tiga kalimat per jawaban)

1. Apa yang digambar oleh satu hidden unit? Jelaskan dengan gambar dari Playground (arahkan mouse ke satu unit).
2. Mengapa dengan activation Linear boundary-nya tidak pernah bengkok, berapa pun jumlah unitnya?
3. Apa yang diberikan oleh layer tambahan pada network spiral kalian? Bandingkan dengan satu hidden layer.
