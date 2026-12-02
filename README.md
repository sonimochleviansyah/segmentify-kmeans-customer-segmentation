<div align="center">

# 🛍️ Segmentify

### Segmentasi Pelanggan Ritel dengan K-Means Clustering + PCA

_Dari 2.000+ pelanggan "anonim" menjadi 4 segmen yang siap ditindaklanjuti tim pemasaran._

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-K--Means%20%7C%20PCA-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/status-selesai-brightgreen)

[📓 Buka di Google Colab](LINK_COLAB_KAMU) · [📊 Dataset Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)

</div>

---

## 📌 Ringkasan

Pemasaran massal memperlakukan semua pelanggan sama, padahal perilaku mereka sangat berbeda. Proyek ini memakai **K-Means Clustering** pada dataset _Customer Personality Analysis_ untuk mengelompokkan pelanggan berdasarkan profil, nilai belanja, saluran belanja, dan respons terhadap promosi, lalu menerjemahkan tiap kelompok menjadi **strategi bisnis yang konkret**.

Proyek ini merupakan **Tugas Akhir 09 (TA-09)** mata praktikum **Pembelajaran Mesin**, Teknik Informatika, Universitas Bale Bandung.

## 🎯 Temuan Utama

| Segmen                       | Porsi | Ciri utama                                                                        | Strategi                                       |
| ---------------------------- | ----- | --------------------------------------------------------------------------------- | ---------------------------------------------- |
| 👑 **VIP Champions**         | 9,5%  | Income dan belanja tertinggi, favorit katalog, **69%** menerima kampanye terakhir | Program loyalitas eksklusif                    |
| 🏬 **Loyal Store Shoppers**  | 25,7% | Belanja besar di toko fisik, jarang pakai diskon, respons kampanye rendah (6%)    | Cross-selling dan bundling, tanpa diskon besar |
| 👨‍👩‍👧 **Deal-Hunting Families** | 20,6% | Paling sering pakai diskon, banyak anak, aktif online                             | Promo keluarga dan flash sale                  |
| 🔎 **Budget Browsers**       | 44,1% | Income rendah, sering buka web tetapi jarang membeli                              | Voucher pembelian pertama dan retargeting      |

> 💡 **Insight menarik:** segmen terbesar (Budget Browsers) bukan yang paling bernilai, dan sering mengunjungi web **tidak** berarti sering membeli.

## 🖼️ Visualisasi

### Penentuan jumlah cluster (Elbow + Silhouette)

![Elbow dan Silhouette](images/elbow_silhouette.png)

Penurunan WCSS melandai di sekitar **k = 4**, dan Silhouette Score jatuh tajam setelah k = 4 (0,210 menjadi 0,141 di k = 5). Maka dipilih **k = 4**.

### Hasil clustering pada ruang PCA 2D

![PCA Clusters](images/pca_clusters.png)

Warna: 🟦 0 = Loyal Store Shoppers · 🟧 1 = Deal-Hunting Families · 🟩 2 = VIP Champions · 🟥 3 = Budget Browsers.
PC1 + PC2 menjelaskan ±50% varians. PC1 menggambarkan "kekuatan belanja", PC2 menggambarkan "orientasi diskon dan online".

### Profil tiap segmen

![Heatmap Profil](images/profile_heatmap.png)
![Snake Plot](images/snake_plot.png)

## 🔄 Alur Proyek

1. **Load dan EDA:** dataset 2.240 pelanggan, 29 kolom (file dipisah tab)
2. **Cleaning:** hapus 182 duplikat dan 4 outlier, isi `Income` yang kosong dengan median, buang kolom noise (`ID`, `Z_CostContact`, `Z_Revenue`)
3. **Feature engineering:** `Age`, `Tenure_Days`, `Total_Spent`, `Total_Children`, `Total_Purchases`, `Total_AcceptedCmp`
4. **Feature scaling:** `StandardScaler`, karena K-Means berbasis jarak Euclidean
5. **Penentuan K:** Elbow Method + Silhouette Score (k = 1 sampai 10)
6. **K-Means final** (k = 4) dan **visualisasi PCA**
7. **Cluster profiling:** tabel rata-rata, heatmap, snake plot, bar chart
8. **Interpretasi bisnis dan rekomendasi strategi** per segmen

## 🚀 Cara Menjalankan

**Opsi 1: Google Colab (paling mudah)**

1. Buka notebook lewat tombol Colab di atas.
2. Download `marketing_campaign.csv` dari [Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis).
3. Jalankan sel pertama sampai bagian load data, upload file CSV saat diminta, lalu _Run all_.

**Opsi 2: Lokal**

```bash
git clone https://github.com/USERNAME_KAMU/NAMA_REPO.git
cd NAMA_REPO
pip install -r requirements.txt
# taruh marketing_campaign.csv di folder yang sama dengan notebook
jupyter notebook TA09_KMeans_Customer_Segmentation.ipynb
```

## 📁 Struktur Repositori

```
.
├── TA09_KMeans_Customer_Segmentation.ipynb   # notebook utama (lengkap dengan output)
├── images/                                   # grafik hasil analisis
├── requirements.txt
└── README.md
```

## ⚠️ Keterbatasan

- Silhouette Score model final hanya sekitar **0,21**, artinya batas antar segmen tidak tegas dan sebagian cluster saling tumpang tindih.
- Hanya 12 fitur numerik yang dipakai; fitur kategorikal (`Education`, `Marital_Status`) tidak diikutkan karena K-Means berbasis jarak Euclidean.
- Hasil dapat sedikit berubah jika `random_state` atau jumlah cluster diubah.

## 🛠️ Teknologi

Python · pandas · NumPy · scikit-learn (KMeans, PCA, StandardScaler, silhouette_score) · Matplotlib · Seaborn

## 📚 Sumber Data

Customer Personality Analysis, Kaggle (imakash3011):
https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis

## 👤 Penulis

**[Soni Moch Leviansyah]** · NIM [301240030]
Teknik Informatika, Universitas Bale Bandung
Dosen pengampu: Mohammad Bayu Anggara, S.Kom., M.Kom.

---

<div align="center">⭐ Kalau bermanfaat, kasih bintang ya!</div>
