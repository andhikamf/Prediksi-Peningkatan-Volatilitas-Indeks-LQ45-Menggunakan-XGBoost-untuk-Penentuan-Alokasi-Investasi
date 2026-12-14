# Prediksi Peningkatan Volatilitas Indeks LQ45 Menggunakan XGBoost untuk Penentuan Alokasi Investasi

Repositori ini berisi kode dan hasil eksperimen Tugas Akhir.

- Penulis: Muhamad Andhika Mefiandi (NIM 103012300016)
- Program Studi S1 Informatika, Fakultas Informatika, Telkom University, 2026

## Ringkasan

Penelitian ini memprediksi apakah indeks LQ45 akan memasuki kondisi Volatilitas Tinggi dalam 10 hari bursa ke depan (label biner: Vol. Rendah dan Vol. Tinggi). Hasil prediksi dipakai untuk menentukan porsi saham pada simulasi alokasi investasi berbasis *risk budgeting* CVaR.

- Data: harga penutupan harian LQ45 (Yahoo Finance), 3 Maret 1997 sampai 28 Agustus 2026, 7.160 baris, 7.023 baris berlabel.
- Fitur: 13 fitur teknikal (volatilitas 1, 3, 6 bulan, rata-rata bergerak, dan lainnya).
- Label: Vol. Tinggi jika volatilitas maksimum 10 hari ke depan melebihi persentil ke-70 (P70 = 0,3072) dari data sebelum periode uji.
- Model: XGBoost, Random Forest, dan Logistic Regression, dengan hyperparameter bawaan. Hanya pembobotan kelas yang disesuaikan.
- Lima variasi panjang data pelatihan (berakhir 2002, 2007, 2011, 2014, 2016). Data uji tetap: 3 Januari 2017 sampai 12 Agustus 2026 (2.314 hari).
- Analisis lanjutan: SHAP, pengurangan jumlah fitur (k = 13 sampai 1), dan simulasi portofolio untuk tiga profil risiko.

## Struktur isi notebook

| Bagian | Isi |
|---|---|
| S1 | Konfigurasi dan pengambilan data |
| S2 | Eksplorasi data |
| S3 | Rekayasa fitur |
| S4, S4.5 | Pelabelan dan pembagian data (periode uji tetap) |
| S5 | Pelatihan model pada lima variasi |
| S6, S6.B | Evaluasi model dan sensitivitas persentil |
| S7 | Metrik risiko per kondisi volatilitas |
| S8, S8.B | Simulasi portofolio, analisis FP/FN, dan *bootstrap* MDD |
| S9 sampai S9.8 | SHAP dan pelatihan ulang dengan k fitur teratas |
| S10 | Ringkasan |

## Cara menjalankan

1. Pasang Python 3.10 atau lebih baru.
2. Pasang pustaka:

   ```bash
   pip install -r requirements.txt
   ```

3. Buka `ta_beneran.ipynb` dengan Jupyter atau VS Code, lalu jalankan semua sel dari atas ke bawah (*Run All*).

Catatan:
- Secara bawaan (`FRESH_RUN = True`), notebook mengunduh data lewat `yfinance` sehingga perlu koneksi internet. Karena Yahoo Finance dapat merevisi data historis, data mentah yang dipakai pada penelitian ini disertakan di `checkpoints/cp_s1_raw.parquet`. Untuk mereproduksi angka laporan secara persis, ubah `FRESH_RUN = False` pada sel konfigurasi (S1) sebelum menjalankan notebook.
- Saat dijalankan, notebook menyimpan *checkpoint* (`cp_*.parquet`, `cp_*.pkl`) ke folder `checkpoints/` dan gambar (`fig_*.png`) ke folder kerja.
- Pelatihan seluruh model (5 variasi x 3 model) hanya memerlukan beberapa detik, sehingga model terlatih tidak disimpan di repositori.
- Seluruh output pada notebook di repositori ini sudah dijalankan penuh, sehingga hasilnya dapat dilihat tanpa menjalankan ulang.

## Struktur repositori

```
.
├── ta_beneran.ipynb      notebook utama (kode dan output)
├── requirements.txt      daftar pustaka
├── checkpoints/
│   └── cp_s1_raw.parquet data harga mentah hasil unduhan
└── README.md
```

## Catatan reproduksi

- Nilai P70 yang dipakai model dihitung dari data sebelum periode uji (30,72%). Nilai 28,24% pada tahap EDA dihitung dari seluruh data dan tidak dipakai untuk pelatihan.
- Hasil dapat berbeda sedikit bila data diunduh ulang dari Yahoo Finance pada tanggal berbeda.
