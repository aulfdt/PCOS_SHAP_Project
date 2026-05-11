# Prediksi Diagnosis PCOS dengan Explainable AI (SHAP)

## 📌 Deskripsi Proyek
Proyek ini merupakan **Tugas Akhir (Skripsi)** saya di **Informatika Universitas Siliwangi**. Fokus utama penelitian ini adalah mendeteksi **Polycystic Ovary Syndrome (PCOS)** berdasarkan data klinis dan gaya hidup. 

Keunggulan proyek ini adalah penggunaan **Explainable AI (XAI)** melalui metode **SHAP**, sehingga model tidak hanya memberikan prediksi akurat, tetapi juga bisa menjelaskan alasan medis di balik prediksi tersebut secara transparan.

## 🚀 Fitur Utama
- **Perbandingan Model:** Menggunakan algoritma **Random Forest** dan **XGBoost**.
- **Interpretasi Model (XAI):** Implementasi **SHAP (SHapley Additive exPlanations)** untuk visualisasi fitur yang paling berpengaruh terhadap risiko PCOS.
- **Analisis Medis:** Identifikasi indikator klinis utama seperti jumlah folikel, perubahan berat badan, dan gejala fisik lainnya.

## 🛠️ Tech Stack
- **Bahasa Pemrograman:** Python
- **Libraries:** Scikit-Learn, XGBoost, SHAP, Pandas, NumPy, Matplotlib, Seaborn.

## 📊 Ringkasan Hasil
- Model dievaluasi menggunakan metrik Akurasi, Presisi, Recall, dan F1-Score.
- Analisis **SHAP** menunjukkan bahwa fitur seperti `Follicle No. (L/R)`, `Skin darkening`, dan `Weight gain` menjadi prediktor paling signifikan dalam dataset ini.
- Hasil visualisasi SHAP membantu memahami kontribusi setiap variabel terhadap hasil diagnosis secara individu maupun keseluruhan.

## 📂 Struktur Repositori
- `data/` : Berisi dataset yang telah di-anonymize.
- `notebooks/` : Notebook utama (`rf_xg_pcos_shap.ipynb`) dengan komentar penjelasan dalam Bahasa Indonesia.
- `images/` : Hasil visualisasi (Confusion Matrix, SHAP Summary Plot).
- `requirements.txt` : Daftar library yang diperlukan untuk menjalankan proyek.

## 📧 Kontak
**Aulia Firdatunnisa** - linkedin.com/in/aulia-firdatunnisa/