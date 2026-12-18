# Deteksi dan Klasifikasi 5 Jenis Malware Android dari Perilaku Aplikasi

Proyek UAS mata kuliah Machine Learning, Program Studi Kecerdasan Artifisial, Universitas Negeri Surabaya (2026).

Proyek ini membangun model *supervised learning* untuk mengelompokkan aplikasi Android ke dalam lima kategori (Benign, Adware, Banking Malware, SMS Malware, dan Riskware) berdasarkan perilaku dinamisnya saat dijalankan, yaitu frekuensi *system call* dan *binder call*. Pendekatan ini tidak bergantung pada tanda tangan (*signature*) berkas, sehingga lebih adaptif terhadap varian malware baru.

## Hasil Utama

Model akhir: **LightGBM** hasil penyetelan hyperparameter, dilatih pada 470 fitur penuh tanpa scaling dan tanpa SMOTE.

| Evaluasi | Accuracy | Macro F1 |
|---|---|---|
| 5-Fold CV pada data latih (9.220 sampel) | 0,9500 | 0,9404 |
| Data uji, satu kali (2.306 sampel) | **0,9623** | **0,9536** |

F1-score per kelas pada data uji:

| Kelas | F1-score |
|---|---|
| Adware | 0,9180 |
| Banking | 0,9592 |
| SMS | 0,9917 |
| Riskware | 0,9539 |
| Benign | 0,9451 |

Perkembangan macro F1 (CV 5-fold) dari baseline hingga model akhir:

| Tahap | Macro F1 |
|---|---|
| KNN, data mentah | 0,7941 |
| Logistic Regression, data mentah | 0,5958 |
| KNN + log1p + RobustScaler | 0,8956 |
| Logistic Regression + log1p + RobustScaler | 0,9015 |
| LightGBM, konfigurasi awal | 0,9365 |
| LightGBM, setelah penyetelan | 0,9404 |

Temuan utama:
- Skala fitur yang ekstrem adalah masalah terbesar bagi model sensitif skala (KNN dan Logistic Regression). Log1p dengan scaling memperbaikinya secara signifikan.
- Model berbasis pohon tidak memerlukan scaling dan memberi hasil terbaik.
- SMOTE dan penyetelan hyperparameter hanya memberi perbaikan kecil.
- Kesalahan terbesar adalah sampel Riskware yang diprediksi sebagai Adware.

## Dataset

[CICMalDroid 2020](https://cicresearch.ca/CICDataset/MalDroid-2020/) dari Canadian Institute for Cybersecurity. Proyek ini memakai berkas `feature_vectors_syscallsbinders_frequency_5_Cat.csv`.

- 11.598 sampel, 470 fitur frekuensi *system call* dan *binder call*, 1 kolom label (`Class`)
- 72 baris duplikat dihapus, sehingga tersisa 11.526 sampel
- 78,23% elemen bernilai nol, rentang nilai 0 sampai 3.697.410
- Kelas tidak seimbang: SMS 33,66%, Riskware 21,95%, Banking 18,11%, Benign 15,48%, Adware 10,80%

Dataset tidak disertakan di repositori ini. Unduh dari situs resmi di atas.

## Alur Penelitian

1. Muat dan eksplorasi data (EDA)
2. Hapus duplikat sebelum pembagian data
3. Bagi data 80:20 secara *stratified* (`random_state=42`): 9.220 latih, 2.306 uji; label 1–5 diubah menjadi 0–4
4. Eksperimen di data latih dengan Stratified 5-Fold Cross Validation: praproses (log1p, scaler, SMOTE) pada KNN dan Logistic Regression, lalu benchmark dan penyetelan model pohon
5. Pilih model akhir berdasarkan macro F1 pada validasi silang
6. Uji akhir satu kali pada data uji

### Pencegahan *data leakage*

- Duplikat dihapus sebelum pembagian data
- Data uji dikunci dan baru dipakai pada evaluasi akhir
- Log1p, scaler, dan SMOTE ditempatkan di dalam `Pipeline`, sehingga hanya dipelajari dari data latih pada tiap lipatan
- Seluruh eksperimen memakai lipatan CV yang sama (`random_state=42`)

## Model yang Diuji

- Baseline: Gaussian Naive Bayes, Logistic Regression, KNN
- Model pohon: Random Forest, ExtraTrees, XGBoost, LightGBM (`n_estimators=100`)
- Penyetelan: `RandomizedSearchCV` (`n_iter=6`, 5-fold, `scoring='f1_macro'`) pada LightGBM dan XGBoost

## Fitur Terpenting

Berdasarkan *gain importance* model LightGBM akhir, lima fitur teratas adalah `getInstallerPackageName`, `access`, `pread64`, `flock`, dan `getDisplayInfo`. Fitur `getInstallerPackageName` hampir tidak muncul pada keempat kelas malware tetapi muncul pada aplikasi Benign. Penafsiran fitur ke perilaku malware bersifat dugaan, bukan bukti sebab-akibat.

## Struktur Repositori

```
.
├── README.md
├── <nama-notebook>.ipynb      # kode eksperimen (Google Colab)
└── laporan/
    └── UAS_Machine_Learning.pdf
```

## Cara Menjalankan

1. Unduh dataset dari tautan di atas dan simpan di Google Drive.
2. Buka notebook di Google Colab, lalu sesuaikan jalur berkas CSV pada sel pemuatan data.
3. Pasang pustaka yang dibutuhkan (kebanyakan sudah tersedia di Colab):

   ```bash
   pip install pandas numpy scikit-learn imbalanced-learn xgboost lightgbm matplotlib seaborn
   ```

4. Jalankan sel secara berurutan. XGBoost pada notebook memakai `device='cuda'`. Pilih runtime GPU di Colab, atau hapus argumen tersebut untuk berjalan di CPU.

## Keterbatasan

- Hanya satu dataset (CICMalDroid 2020), sehingga generalisasi ke dataset lain belum diuji
- Hanya fitur frekuensi dinamis; fitur statis dan urutan pemanggilan tidak dipakai
- Hasil akhir berasal dari satu pembagian data dan satu *seed*
- Penyetelan hyperparameter dibatasi (6 kombinasi, 100 pohon)
- Seleksi fitur tidak dieksplorasi; seluruh 470 fitur dipertahankan
- Ketahanan terhadap malware baru (*zero-day*) dan serangan *adversarial* belum diuji

## Penelitian Terkait

- S. A. Amalina, F. A. Rafrastara, dan M. Ibadullah, "Android Malware Detection using Fast Correlation Based Filter and Random Forest Algorithm," *2024 iSemantic*, doi: 10.1109/iSemantic63362.2024.10762386
- D. B. Ansori dkk., "Android Malware Classification Using Gain Ratio and Ensembled Machine Learning," *Int. J. Saf. Secur. Eng.*, vol. 14, no. 1, 2024, doi: 10.18280/ijsse.140126
- M. O. Faradisa dkk., "Enhanced Android Malware Detection Using LightGBM with Optimized Hyperparameters, RobustScaler Normalization, and SMOTE on CICMalDroid2020 Dataset," *2026 iSemantic*, doi: 10.1109/ISEMANTIC71495.2026.11742787

Hasil proyek ini sebanding dengan penelitian acuan (96,23% vs 96,36% pada hold-out 80:20), dengan protokol evaluasi yang berbeda sehingga tidak dibaca sebagai peningkatan.

## Penyusun

- Abdullah Daffa Ad Dien Robbaanii
- Dimas Prabowo Adi Nugroho

Dosen pengampu: Riskyana Dewi Intan Puspitasari, M.Kom.
