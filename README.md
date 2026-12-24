# Klasifikasi Risiko Gangguan Tidur

Proyek Sains Data: memprediksi tingkat risiko gangguan tidur (Healthy, Mild, Moderate, Severe) dari data kebiasaan tidur dan gaya hidup. Tiga skenario dataset (Full 30 fitur, Korelasi 23 fitur, PCA) diuji dengan tiga model (Random Forest, XGBoost, SVM), lalu pasangan terbaik dievaluasi lebih lanjut.

## Struktur folder

```
dataset/              dataset_GANGGUAN_TIDUR.csv, Data_Dummy_5_Baris_Gangguan_Tidur.xlsx
dataset/hasil_prep/   dibuat otomatis oleh notebook: Full, Korelasi, PCA (train dan test, 6 CSV), tidak ikut di-commit
src/                  notebook utama
hasil/                hasil grid 3x3 (dibuat otomatis, tidak ikut di-commit)
requirements.txt
```

## Cara menjalankan

Butuh Python 3.12.

```bash
git clone https://github.com/Sulthan-eng/sleep-disorder-risk.git
cd sleep-disorder-risk
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook src/Abbie_Sulthan_mencoba_lagi_perbandingan_dataset.ipynb
```

Jalankan notebook dari folder `src/` (path data memakai `../dataset/`). Pandas dikunci di versi 2.x karena kodenya ditulis untuk versi itu.

## Catatan menjalankan

- **Run all** menjalankan baseline dan modelling dulu, lalu grid 3×3. Grid 3×3 sendiri sekitar 1 sampai 1,5 jam, dan SVM adalah bagian terlama (sekitar 20 menit per kombinasi).
- Hasil tiap kombinasi grid disimpan ke `hasil/` (CSV dan `.npz`). Kalau proses terputus, jalankan ulang sel grid dan kombinasi yang selesai akan dilewati. Untuk mengulang dari awal, hapus isi `hasil/`.
- RAM yang disarankan minimal 8 GB. Jika RAM terbatas, kecilkan `SVM_N_JOBS` dan `SVM_CACHE_MB` di bagian atas sel grid.

## Ringkasan hasil

Pasangan terbaik: XGB ordinal tuned + dataset Korelasi.

| Metrik (test) | Nilai |
|---|---|
| F1-macro | 0,8040 (CI 95% 0,7950 sampai 0,8134) |
| Akurasi | 0,8834 |
| Recall Severe | 0,7245 |
| QWK | 0,9070 |

F1-macro uji per kombinasi:

| | RF ordinal | XGB ordinal tuned | SVM |
|---|---|---|---|
| Full | 0,7592 | 0,8046 | 0,6905 |
| Korelasi | 0,7568 | 0,8040 | 0,6957 |
| PCA | 0,6801 | 0,6977 | 0,6744 |

Analisis tambahan tanpa trio gejala (20 fitur): F1-macro uji 0,8035 (terimputasi) dan 0,8077 (tanpa imputasi), setara dengan pasangan terbaik.

Uji 5 data dummy: 4 dari 5 benar. Kriteria keberhasilan: F1-macro ≥ 0,75.