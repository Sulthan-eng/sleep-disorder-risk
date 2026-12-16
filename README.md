# Klasifikasi Risiko Gangguan Tidur

Proyek Sains Data: memprediksi tingkat risiko gangguan tidur (Healthy, Mild, Moderate, Severe) dari data kebiasaan tidur dan gaya hidup. Tiga skenario dataset (Full 30 fitur, Korelasi 23 fitur, PCA) diuji dengan tiga model (Random Forest, XGBoost, SVM), lalu pasangan terbaik dievaluasi lebih lanjut.

## Struktur folder

```
dataset/   dataset_GANGGUAN_TIDUR.csv (100.000 baris) dan Data_Dummy_5_Baris_Gangguan_Tidur.xlsx
src/       Abbie_Sulthan_mencoba_lagi_perbandingan_dataset.ipynb (notebook utama)
hasil/     dibuat otomatis saat notebook dijalankan (tidak ikut di-commit)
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

- **Run all** menjalankan baseline dan modelling dulu, lalu grid 3×3. Grid 3×3 sendiri sekitar 1 jam di CPU 8 inti, dan SVM adalah bagian terlama.
- Hasil tiap kombinasi grid disimpan ke `hasil/` (CSV dan `.npz`). Kalau proses terputus, jalankan ulang sel grid dan kombinasi yang selesai akan dilewati. Untuk mengulang dari awal, hapus isi `hasil/`.
- RAM yang disarankan minimal 8 GB. Jika RAM terbatas, kecilkan `SVM_N_JOBS` dan `SVM_CACHE_MB` di bagian atas sel grid.

## Ringkasan hasil

Pasangan terbaik: **XGB ordinal tuned + dataset Korelasi**.

| Metrik (test) | Nilai |
|---|---|
| F1-macro | 0,8040 (CI 95% 0,7950 sampai 0,8134) |
| Akurasi | 0,8833 |
| Recall Severe | 0,7245 |
| QWK | 0,9070 |

Fitur paling berpengaruh: `mental_health_condition`, `sleep_duration_hrs`, dan `bmi`. Kriteria keberhasilan: F1-macro ≥ 0,75.