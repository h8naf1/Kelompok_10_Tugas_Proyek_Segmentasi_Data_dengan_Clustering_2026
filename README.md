# Segmentasi Pelanggan Grosir (Wholesale Customers) dengan Clustering

Proyek tugas mata kuliah **Fundamen Sains Data** mengenai pembangunan dan perbandingan model *unsupervised learning* (*clustering*) untuk segmentasi pelanggan distributor grosir berdasarkan pola belanja tahunan.

## 👥 Anggota Kelompok 10

| No | Nama | NIM | Peran & Pembagian Tugas | 
| ----- | ----- | ----- | ----- | 
| 1 | **Hanafi Raihan Firmansyah Putra (Ketua)** | `25523052` | Perumusan Masalah & Tujuan Bisnis, Profil & Penamaan *Cluster* (Satuan Asli), Interpretasi & Rekomendasi Strategi Bisnis, serta Keterbatasan, Saran Perbaikan & Kesimpulan | 
| 2 | **Purnama Annisa** | `25523279` | *Data Loading*, Pemeriksaan Kualitas Data (*Missing Values* & Duplikat), EDA Awal (Histogram, *Boxplot Outlier*, *Heatmap* Korelasi), dan *Preprocessing* (`log1p` & `StandardScaler`) | 
| 3 | **M. Naufal Allaam Najib** | `25523063` | Pemodelan **K-Means** (*Elbow* & *Silhouette*) dan **Hierarchical Clustering** (*Dendrogram* & *Ward Linkage*), Evaluasi Model (*Silhouette Score*, *Davies-Bouldin Index*, Tabel Perbandingan), serta Visualisasi PCA | 
| 4 | **Fathin Nishrina Nurul Auliya** | `25523256` | Pengisian Identitas Kelompok & Konfigurasi `NIM_KETUA`, Visualisasi EDA Lanjutan (*Heatmap* Korelasi `X_scaled`), serta Narasi Interpretasi Hubungan Antarfitur Pasca-Transformasi | 

## 🎯 Latar Belakang & Tujuan

Distributor grosir melayani ratusan pelanggan dengan pola dan volume belanja tahunan yang sangat beragam serta memiliki banyak *outlier* ekstrem. Pendekatan promosi dan pengelolaan stok yang seragam berisiko tidak tepat sasaran.

**Tujuan analisis ini adalah:**

1. Mengelompokkan pelanggan grosir ke dalam segmen-segmen yang homogen berdasarkan pola belanja tahunan pada 6 kategori produk numerik.

2. Membandingkan performa dua algoritma *clustering*: **K-Means** dan **Hierarchical Clustering (Ward Linkage)** menggunakan *Silhouette Score* dan *Davies-Bouldin Index* (DBI).

3. Menyusun profil tiap segmen dalam satuan asli (*monetary units* / m.u.) beserta rekomendasi tindakan bisnis bagi tim pemasaran, manajemen inventori, dan *account manager*.

## 📊 Dataset

* **Sumber:** [Wholesale Customers Dataset – UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/wholesale+customers)

* **Ukuran:** 440 baris × 8 kolom (0 *missing values*, 0 duplikat).

* **Fitur Clustering (6 fitur numerik dalam satuan moneter / m.u.):** `Fresh`, `Milk`, `Grocery`, `Frozen`, `Detergents_Paper`, dan `Delicassen`.

* **Variabel Non-Fitur:** `Channel` (`1`: Horeca, `2`: Retail) dan `Region` tidak digunakan dalam pelatihan *clustering* (`Channel` hanya digunakan untuk validasi eksternal).

## ⚙️ Alur Metodologi

1. **Data Quality Check & EDA:** Pemeriksaan kualitas data, distribusi (histogram), deteksi *outlier* (*boxplot*), dan korelasi antarfitur (*heatmap*).

2. **Preprocessing:** Transformasi logaritma (`np.log1p`) untuk meredam *right-skewness* ekstrem, dilanjutkan standardisasi (`StandardScaler`).

3. **Pemodelan & Penentuan** $k$**:**

   * **K-Means** (`n_clusters=2`, `n_init=10`, `random_state=25523052`) dengan evaluasi *Elbow Method* dan *Silhouette Score* ($k = 2..10$).

   * **Hierarchical Clustering** (`AgglomerativeClustering`, `n_clusters=2`, `linkage='ward'`) dengan validasi visual *Dendrogram* (garis potong $y = 28$).

4. **Evaluasi & Visualisasi:** Perbandingan *Silhouette Score*, *Davies-Bouldin Index*, serta proyeksi 2D menggunakan PCA (`71,3%` total varians dijelaskan).

5. **Interpretasi Bisnis:** Pengembalian profil *cluster* ke satuan asli (*mean* & *median*), tabulasi silang dengan `Channel`, dan penyusunan strategi bisnis.

## 📈 Ringkasan Hasil Evaluasi ($k = 2$)

| Model | Jumlah Cluster | Anggota per Cluster | Silhouette Score (↑ lebih baik) | Davies-Bouldin Index (↓ lebih baik) | 
| ----- | ----- | ----- | ----- | ----- | 
| **K-Means (`k=2`)** *(Terpilih)* | 2 | `C0: 188, C1: 252` | **0.2903** | **1.3515** | 
| **Hierarchical Ward (`k=2`)** | 2 | `C0: 178, C1: 262` | 0.2585 | 1.6004 | 

**Model Terbaik:** **K-Means (`k = 2`)** karena unggul secara konsisten pada kedua metrik evaluasi, menghasilkan pemisahan visual PCA yang lebih bersih, serta memiliki *centroid* yang jelas untuk pengelompokan pelanggan baru.

## 🧩 Profil Segmen & Rekomendasi Bisnis

| Nama Segmen | Jumlah Pelanggan | Ciri Utama Belanja (Satuan Asli) | Kesesuaian *Channel* | Rekomendasi Strategi Bisnis | 
| ----- | ----- | ----- | ----- | ----- | 
| **Segmen Horeca / Produk Segar** | 252 | Dominan pada **`Fresh`** (rata-rata `13.973 m.u.`) dan **`Frozen`** (`3.706 m.u.`); rendah pada `Grocery`, `Milk`, dan `Detergents_Paper`. | Mayoritas **Channel 1** (244 dari 252 pelanggan) | Prioritaskan ketepatan pengiriman harian, jaminan rantai dingin (*cold chain*), serta kontrak pasokan bahan segar berkala. | 
| **Segmen Retail / Kebutuhan Harian** | 188 | Sangat tinggi pada **`Grocery`** (`14.697 m.u.`), **`Milk`** (`10.346 m.u.`), dan **`Detergents_Paper`** (`6.085 m.u.`). | Mayoritas **Channel 2** (134 dari 188 pelanggan) | Terapkan paket *bundling* (`Grocery` + `Milk` + `Detergents_Paper`), diskon volume (*tier pricing*), dan program loyalitas. | 

## 📁 Struktur Repository

```
.
├── Kelompok_10_Tugas_Proyek_Segmentasi_Data_dengan_Clustering_2026.ipynb
└── README.md

```

## 🚀 Cara Menjalankan Notebook

### Opsi 1: Google Colab (Disarankan)

1. Buka file `Kelompok_10_Tugas_Proyek_Segmentasi_Data_dengan_Clustering_2026.ipynb` di [Google Colab](https://colab.research.google.com/).

2. Klik **Runtime → Restart session and run all**.

3. Dataset akan diunduh otomatis dari repositori UCI tanpa perlu unggah file manual.

### Opsi 2: Lokal (Jupyter Notebook / VS Code)

1. Pastikan Python 3 dan library berikut sudah terpasang:

   ```
   pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
   
   ```

2. Jalankan Jupyter Notebook:

   ```
   jupyter notebook Kelompok_10_Tugas_Proyek_Segmentasi_Data_dengan_Clustering_2026.ipynb
   
   ```

3. Seluruh proses acak dikunci dengan `NIM_KETUA = 25523052` untuk menjamin reproduksibilitas hasil.
