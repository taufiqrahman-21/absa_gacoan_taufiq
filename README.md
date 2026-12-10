# Analisis Sentimen Berbasis Aspek: Ulasan Mie Gacoan Suhat Malang

Analisis sentimen pelanggan terhadap **service quality (SQ)** dan **store atmosphere (SA)** pada ulasan Mie Gacoan Suhat Malang, melalui klasifikasi sentimen IndoBERT dan analisis jaringan teks.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/taufiqrahman-21/absa_gacoan_taufiq/blob/main/absa_gacoan_taufiq.ipynb)

## Cara menjalankan

1. Klik tombol **Open in Colab** di atas.
2. Jalankan sel **Reload** lebih dulu. Sel ini mengunduh repositori secara otomatis, sehingga tidak perlu Google Drive.
3. Jalankan sel berikutnya secara berurutan. Ulangi sel **Reload** setiap kali runtime terputus.

Untuk memakai versi paket yang sama, jalankan sel ini setelah **Reload**, lalu restart runtime dan jalankan **Reload** lagi:

```python
!pip install -r "{ROOT}/requirements.txt"
```

Catatan:

- Penyimpanan Colab bersifat sementara. Unduh hasil sebelum sesi ditutup.
- Tahap POS tagging dan klasifikasi sentimen mengunduh model, sehingga butuh internet. GPU disarankan.
- Kamus normalisasi diambil dari [nasalsabila/kamus-alay](https://github.com/nasalsabila/kamus-alay).

## Alur analisis

| Tahap | Isi |
|---|---|
| Pre-processing | Cleaning, case folding, normalisasi |
| Ekstraksi aspek | POS tagging (Stanza), ekstraksi kata benda, klasifikasi aspek dengan kamus |
| Klasifikasi sentimen | [`mdhugol/indonesia-bert-sentiment-classification`](https://huggingface.co/mdhugol/indonesia-bert-sentiment-classification) |
| Evaluasi | Confusion matrix terhadap 250 label manual |
| Co-occurrence | Stopword removal, stemming (Sastrawi), sliding window 3, PMI |
| Visualisasi | Tren dan distribusi sentimen, jaringan kata |

## Struktur folder

| Lokasi | Isi |
|---|---|
| `absa_gacoan_taufiq.ipynb` | Seluruh kode analisis |
| `1. dataset/` | Data mentah, hasil tiap tahap, dan label manual |
| `2. network_raw/` | Node dan edge hasil notebook |
| `3. network_gephi/` | Node dan edge untuk Gephi |
| `4. visualization/` | Gambar distribusi sentimen dan jaringan |

### File di `1. dataset/`

| File | Isi |
|---|---|
| `dataset_full_2026-09-09.csv` | Data mentah: 2.052 ulasan (Oktober 2024 sampai September 2026) |
| `1.dataset_cleaned.csv` | 1.222 ulasan setelah cleaning |
| `2.dataset_preprocessed.csv` | Setelah case folding dan normalisasi |
| `3.pos_tagging.csv` | Hasil POS tagging |
| `4.noun_freq.csv` | Frekuensi kata benda |
| `5.label_manual.csv` | 250 ulasan berlabel manual (masukan) |
| `6.aspect_terms.csv` | Kamus aspek (masukan) |
| `7.data_uji.csv` | Data uji yang sudah diformat |
| `8.aspect_classification.csv` | Hasil klasifikasi aspek |
| `9.sentiment_classification.csv` | Hasil klasifikasi sentimen |

## Hasil evaluasi

Diukur pada 250 ulasan berlabel manual.

| Klasifikasi | Accuracy | Macro F1 |
|---|---|---|
| Aspek | 0,81 | 0,80 |
| Sentimen | 0,87 | 0,65 |

Macro F1 sentimen lebih rendah terutama karena kelas netral sangat sedikit (6 ulasan, F1 0,21).
