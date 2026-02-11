# 🎬 Analisis Machine Learning Film Indonesia

## 📌 Gambaran Proyek
Proyek ini menerapkan teknik clustering dan classification untuk menganalisis pola film Indonesia menggunakan dataset IMDb Indonesian Movies dari Kaggle.

Tujuan utama proyek ini adalah:
- Mengidentifikasi pola dan karakteristik kelompok film menggunakan clustering
- Membandingkan performa beberapa model klasifikasi
- Mengevaluasi kekuatan dan kelemahan masing-masing model

---

## 📊 Dataset
- Sumber: IMDb Indonesian Movies Dataset (Kaggle)
- Fitur yang digunakan: genre, users_rating, year, dan atribut relevan lainnya
- Data telah melalui proses cleaning dan preprocessing sebelum modeling
# lINK DATASET = https://www.kaggle.com/datasets/dionisiusdh/imdb-indonesian-movies
---

# 🔍 Analisis Clustering

## 📉 Metode Elbow untuk Menentukan Jumlah Cluster
<img width="721" height="547" alt="image" src="https://github.com/user-attachments/assets/c8dc67f9-1a4f-4f95-891d-0e4c24913ae3" />

Berdasarkan metode elbow, jumlah cluster optimal yang digunakan adalah **3 cluster**.

---

## 📈 Visualisasi Hasil Clustering
<img width="762" height="635" alt="image" src="https://github.com/user-attachments/assets/3306507e-8d67-4e0b-8b55-7fa7fd71c21f" />

Hasil clustering menunjukkan karakteristik berikut:

- **Cluster 0**  
  Genre Dominan: Horror  
  Rata-rata Rating: 5.99  
  Insight: Film horror memiliki jumlah yang cukup banyak namun rata-rata rating relatif lebih rendah.

- **Cluster 1**  
  Genre Dominan: Action  
  Rata-rata Rating: 6.39  
  Insight: Film action memiliki performa rating yang cukup stabil namun belum mencapai kategori tinggi.

- **Cluster 2**  
  Genre Dominan: Drama  
  Rata-rata Rating: 7.09  
  Insight: Film drama menunjukkan tingkat penerimaan audiens paling tinggi.

---

# 🤖 Perbandingan Model Klasifikasi

Model yang digunakan dalam proyek ini:

- Random Forest
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier

## 📊 Ringkasan Performa Model

- **Random Forest**  
  F1-Score: 0.95 – 0.97  
  Performa stabil dengan akurasi tinggi, namun masih terdapat tantangan pada kelas minoritas.

- **KNN**  
  Performa lebih rendah pada kelas minoritas (F1 sekitar 0.76).  
  Sensitif terhadap skala data dan distribusi dataset.

- **Decision Tree**  
  Akurasi: 100%  
  Semua metrik evaluasi mencapai 1.00, namun terdapat potensi overfitting.

---

# ⚠ Keterbatasan Model

- Random Forest: Kurang interpretatif dan membutuhkan sumber daya komputasi lebih besar.
- KNN: Sensitif terhadap scaling dan kurang efisien untuk dataset besar.
- Decision Tree: Berisiko overfitting terutama pada dataset kecil.

---

# 🛠 Teknologi yang Digunakan
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

---

# 🎯 Kesimpulan

Proyek ini menggabungkan teknik unsupervised learning (clustering) dan supervised learning (classification) untuk menganalisis dataset film Indonesia.

Hasil analisis menunjukkan bahwa genre memiliki pengaruh terhadap pola rating pengguna, serta memperlihatkan perbandingan performa beberapa model machine learning.

Melalui proyek ini, pemahaman mengenai:
- Evaluasi model
- Deteksi overfitting
- Penanganan data imbalance
- Ekstraksi insight berbasis data

semakin diperkuat secara praktis.
