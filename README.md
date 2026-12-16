# Analisis Komparatif Algoritma Random Forest dan Support Vector Machine dalam Prediksi Risiko *Drug-Induced Autoimmune Disease*

## Dataset
- **Sumber:** *Drug Induced Autoimmunity Prediction* — UCI Machine Learning Repository (ID: 1104, lisensi CC BY 4.0)
- **Komposisi:** 477 molekul data latih (118 DIA-positif, 359 DIA-negatif) dan 120 molekul data uji (30 DIA-positif, 90 DIA-negatif), masing-masing direpresentasikan dengan 196 deskriptor molekuler 2D RDKit serta kolom pengenal `SMILES` dan target biner `Label`.

## Struktur Folder
```text
.
├── RandomForest_Kelompok5.ipynb     # Pipeline pelatihan, tuning (GridSearchCV), dan evaluasi Random Forest
├── SVM_Kelompok5.ipynb              # Pipeline pelatihan, tuning (GridSearchCV), dan evaluasi SVM (RBF)
├── Perbandingan_Kelompok5.ipynb     # Evaluasi komparatif, 5x5 CV, uji statistik, bootstrap, sensitivitas, scaffold split, dan stabilitas fitur
├── requirements.txt                 # Daftar dependensi Python
├── data/                            # Dataset latih, dataset uji, dan kamus deskriptor RDKit
└── results/                         # Metrik (.csv/.json) dan visualisasi (.png)
    └── figures/
```

## Cara Menjalankan
1. Instal dependensi:
   ```bash
   pip install -r requirements.txt
   ```
2. Jalankan notebook **secara berurutan** dari folder utama proyek:
   1. `RandomForest_Kelompok5.ipynb` (menyimpan `rf_metadata.json` dan hasil RF ke `results/`)
   2. `SVM_Kelompok5.ipynb` (menyimpan `svm_metadata.json` dan hasil SVM ke `results/`)
   3. `Perbandingan_Kelompok5.ipynb` (membaca metadata RF & SVM serta menghasilkan tabel statistik, bootstrap 95% CI, audit kemiripan Tanimoto, *scaffold-grouped CV*, stabilitas peringkat fitur, dan seluruh grafik perbandingan)

## Ringkasan Hasil Utama
- **Data Uji Independen ($N = 120$):** Random Forest unggul pada F1-score (`0,667` vs `0,545`), Recall (`0,567` vs `0,400`), ROC-AUC (`0,918` vs `0,851`), dan PR-AUC (`0,782` vs `0,663`); SVM unggul pada Precision (`0,857` vs `0,810`) dan kecepatan inferensi (8,4 kali lebih cepat).
- **Validasi Silang Berulang ($5 \times 5$ Fold):** Kedua model setara pada F1-score biner ($p = 0{,}724$), namun Random Forest unggul signifikan pada pemeringkatan probabilistik ROC-AUC ($0{,}830$ vs $0{,}809$; $p = 0{,}002$).
- **Generalisasi Kimiawi (*Unseen Scaffolds*):** Saat 28 molekul uji yang berbagi kerangka Bemis-Murcko dengan data latih dikeluarkan ($N = 92$), Recall SVM turun ke `0,150` (F1 `0,250`) sedangkan Random Forest mempertahankan ROC-AUC `0,894` (Recall `0,450`; F1 `0,562`).
