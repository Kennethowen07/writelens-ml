# WriteLens

WriteLens adalah tool berbasis web untuk menganalisis gaya penulisan bahasa Inggris menggunakan fitur stylometric dan model Gradient Boosting. Tujuannya membantu penulis memahami pola gaya tulisan mereka sendiri, bukan sebagai tool bypass AI detector.

**Live demo:** https://writelens.kivotos.top/

## Notebooks

1. **EDA.ipynb**
   Eksplorasi awal dataset, distribusi label, dan analisis fitur stylometric mentah.

2. **feature_engineering.ipynb**
   Ekstraksi 20 fitur stylometric, seleksi 12 fitur final menggunakan Mann-Whitney U test dan Cohen's d (≥ 0.15), serta correlation filtering.

3. **model_training.ipynb**
   Training dan evaluasi model Gradient Boosting menggunakan 12 fitur terpilih. Hasil akhir: F1 ≈ 0.93, AUC ≈ 0.99.

4. **magedataset.ipynb**
   Script untuk download dan persiapan dataset MAGE dari HuggingFace.

## Dataset

- **DAIGT v2** (~44.8K essay, dari Kaggle) — dataset utama untuk training model final.
- **MAGE** (~447K teks, dari HuggingFace) — digunakan untuk eksplorasi tambahan di tahap EDA dan feature engineering, namun tidak digunakan pada model final karena domain mismatch dengan dataset esai siswa.

### Cara download dataset

- DAIGT v2: download dari [Kaggle](https://www.kaggle.com/) (cari "DAIGT v2 Train Dataset").
- MAGE: jalankan `magedataset.ipynb` untuk download otomatis dari HuggingFace.

## Model

File `model.pkl` adalah model Gradient Boosting hasil training final, dapat digunakan langsung untuk inference.
