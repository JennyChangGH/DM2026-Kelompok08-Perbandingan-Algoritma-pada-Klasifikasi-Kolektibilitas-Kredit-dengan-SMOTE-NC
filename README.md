# Perbandingan Algoritma Random Forest, Regresi Logistik, dan Gradient Boosting pada Klasifikasi Kolektibilitas Kredit dengan SMOTE-NC

## Anggota

| Nama | NIM |
|---|---|
| Jenny Chang | 2024133011 |
| Ikke Putriani | 2024133007 |

## Abstrak

Klasifikasi kolektibilitas kredit membantu mengidentifikasi kredit bermasalah, tetapi data kredit umumnya didominasi debitur yang lancar. Penelitian ini membandingkan Random Forest, Regresi Logistik, dan Gradient Boosting untuk memprediksi tiga kelas kolektibilitas (Direkomendasikan, Perlu diwaspadai, Berisiko) dari 963 fasilitas kredit sebuah BPR di Batam. SMOTE-NC (Synthetic Minority Over-sampling Technique for Nominal and Continuous features) hanya diterapkan pada data latih untuk mencegah kebocoran data. Model dievaluasi dengan validasi silang stratifikasi lima fold yang diulang lima kali, uji hold-out 80:20, macro F1, balanced accuracy, recall per kelas, dan uji Wilcoxon dengan koreksi Holm. SMOTE-NC menaikkan recall kelas perlu diwaspadai dari 0,113–0,194 menjadi 0,482–0,608, dengan macro F1 validasi silang 0,619–0,649. Regresi Logistik memiliki selisih skor latih dan validasi terkecil (0,039) serta macro F1 (0,660) dan balanced accuracy (0,683) hold-out tertinggi. Regresi Logistik layak menjadi model dasar untuk penyaringan kolektibilitas kredit, meskipun macro F1-nya tidak berbeda signifikan dengan Random Forest.

**Kata kunci:** Gradient Boosting, Kolektibilitas Kredit, Regresi Logistik, Random Forest, SMOTE-NC

## Sumber dan lisensi dataset

- **Sumber :** data kredit aktif salah satu Bank Perekonomian Rakyat (BPR) di Kota Batam, posisi data per 28 Oktober 2026, berisi 963 fasilitas kredit tanpa baris duplikat. Identitas debitur sudah dihapus sebelum data digunakan.
- **Berkas :** `dataset/raw/Data_Kredit.xlsx`.

## Metode

Alur lengkap ada pada `figures/Gambar1_Alur_Penelitian.png`.

1. **Pra-pemrosesan :** membuang kolom tanpa variasi, memperbaiki nilai tidak konsisten (misalnya status pasangan) dan nilai pokok/bunga nol, serta menyimpan kolom kode sebagai teks.
2. **Rekayasa fitur dan pembagian data :** pembentukan fitur turunan (misalnya DSR, LTV, pendapatan per tanggungan). Kolektibilitas 1–5 dipetakan ke tiga kelas: 3–5 menjadi Berisiko, 2 menjadi Perlu diwaspadai, 1 menjadi Direkomendasikan.
3. **Penanganan ketidakseimbangan :** SMOTE-NC, hanya pada data latih di dalam setiap fold validasi silang.
4. **Pemodelan :** Random Forest, Regresi Logistik, dan Gradient Boosting dengan tuning hyperparameter.
5. **Evaluasi :** validasi silang stratifikasi 5 fold diulang 5 kali (25 fold, seed 42), uji akhir 80:20, macro F1, balanced accuracy, recall per kelas, dan uji Wilcoxon berpasangan dengan koreksi Holm.

## Ringkasan hasil

| Temuan | Nilai |
|---|---|
| Recall kelas perlu diwaspadai, tanpa balancing | 0,113–0,194 |
| Recall kelas perlu diwaspadai, dengan SMOTE-NC | 0,482–0,608 |
| Macro F1 validasi silang dengan SMOTE-NC | 0,619–0,649 |
| Akurasi, tanpa balancing → SMOTE-NC | 0,855–0,867 → 0,803–0,813 |
| Regresi Logistik: selisih macro F1 latih dan validasi | 0,039 (terkecil) |
| Regresi Logistik : macro F1 / balanced accuracy uji akhir | 0,660 / 0,683 (tertinggi) |

Regresi Logistik dipilih sebagai model rujukan. Peningkatan macro F1 akibat SMOTE-NC signifikan pada Random Forest dan Regresi Logistik, tetapi tidak pada Gradient Boosting.

## Struktur repositori

```
DM2026-Kelompok08-KlasifikasiKredit/
|-- README.md
|-- manuscript/          # naskah .docx (dan .pdf)
|-- code/                # notebook .ipynb + requirements.txt
|-- dataset/
|   |-- raw/             # Data_Kredit.xlsx
|   `-- processed/       # hasil preprocessing, SMOTE-NC, hasil CV, uji antar model
|-- figures/             # Gambar1 sampai Gambar6 (.png)
`-- submission/          # screenshot bukti submit
```

| Notebook (`code/`) | Isi |
|---|---|
| `01_preprocessing.ipynb` | Pembersihan data, pembentukan fitur, pembagian data latih/uji |
| `02_penanganan_imbalance.ipynb` | Distribusi kelas dan penyeimbangan dengan SMOTE-NC |
| `03_modeling.ipynb` | Pemodelan Random Forest |
| `04_regresi_logistik.ipynb` | Pemodelan Regresi Logistik |
| `05_gradient_boosting.ipynb` | Pemodelan Gradient Boosting |
| `06_uji_antar_model.ipynb` | Uji statistik antar model |
| `07_grafik_distribusi_kelas.ipynb` | Gambar 2: distribusi kelas |
| `08_grafik_confusion_matrix.ipynb` | Gambar 3: confusion matrix |
| `11_grafik_macro_f1.ipynb` | Gambar 4: macro F1 |
| `09_grafik_recall_minoritas.ipynb` | Gambar 5: recall kelas minoritas |
| `10_grafik_importance_rl.ipynb` | Gambar 6: permutation importance Regresi Logistik |

## Cara menjalankan notebook

Hasil setiap notebook sudah tersimpan di dalamnya, sehingga dapat dibaca tanpa dijalankan ulang. Untuk menjalankan ulang (Python 3.14.6 dipakai saat notebook terakhir disimpan):

```bash
cd code
pip install -r requirements.txt
jupyter notebook
```

Jalankan notebook dari folder `code/` secara berurutan, 01 sampai 11. Semua jalur berkas bersifat relatif terhadap `code/` (`../dataset/...` dan `../figures/...`), jangan memindahkan notebook keluar dari folder tersebut.

Ketergantungan antar notebook :

- 01 membaca `dataset/raw/Data_Kredit.xlsx` dan menghasilkan `dataset/processed/Data_Kredit_preprocessed.xlsx`.
- 02 menghasilkan `dataset/processed/Data_Kredit_setelah_SMOTENC.xlsx`.
- 03, 04, dan 05 menghasilkan `hasil_cv_rf.csv`, `hasil_cv_rl.csv`, dan `hasil_cv_gb.csv` di `dataset/processed/`.
- 06 menghasilkan `uji_antar_model.csv` dari tiga berkas hasil CV.
- 08 melatih ulang model dengan menjalankan kode dari 03, 04, dan 05; 10 memakai kode dari 04.
- 07–11 menyimpan gambar ke `figures/`.

Tahap pemodelan (03–05) dan notebook 08 membutuhkan waktu cukup lama.

## Jurnal tujuan

**Journal of Digital Ecosystem for Natural Sustainability (JoDENS)**, Universitas Universal, e-ISSN 2798-6179. https://journal.uvers.ac.id/index.php/jodens
