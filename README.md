# DataLab Mini
DataLab merupakan aplikasi berbasis Streamlit untuk melakukan analisis Machine Learning, khususnya Supervised Learning dan Unsupervised Learning. Metode yang tersedia pada Supervised Learning adalah Logistic Regression, Linear Regression, dan Random Forest, sedangkan untuk metode clustering yang tersedia pada Unsupervised Learning adalah K-Means, Gaussian Mixture Model (GMM), dan DBSCAN.

# Tujuan DataLab
1. Memudahkan pengguna dalam menerapkan metode Supervised Learning dan Unsupervised Learning.
2. Memudahkan analisis dengan algoritma dan paramtere yang sesuai.
3. Menampilkan hasil analissi dalam bentuk yang mudah dipahami berupa tabel, metrik, dan visualisasi.
4. Memungkinkan pengguna menggunakan dataset yang berbeda tanpa harus mengubah kode program atau melakukan pemrograman ulang.

# Fitur dan Algoritma DataLab
1. Upload data
Pengguna dapat mengupload dataset dalam format CSV. Setelah data terupload akan muncul:
a. Jumlah observasi dan variabel.
b. Jumlah keseluruhan missing values.
c. Preview 20 baris pertama dataset.
d. Tipe data dan jumlah missing values setiap variabel.
2. Supervised Learning
Fitur ini digunakan untuk memodelkan berdasarkan variabel target yang ditentukan. Pengguna dapat memilih jenis kasus, variabel target, variabel fitur, algoritma, serta parameter model. Selain itu, pengguna juga dapat mengatur parameter algoritma dan proporsi data training serta testing.
Pada Supervised Laerning tersedia algoritma:
a. Logistic Regression yang dapat digunakan untuk permasalahan klasifikasi.
b. Linear Regression dapat digunakan untuk permasalahan regresi.
c. Random Forest dapat digunakan untuk permasalahan klasifikasi maupun regresi.
3. Unsupervised Learning
Fitur ini untuk mengelompokkan data berdasarkan kemiripan karakteristik tanpa memerlukan variabel target. Algoritmanya:
a. K-Means 




## Cara menjalankan
    pip install -r requirements.txt
    streamlit run app.py

## Cara pakai
1. Upload Data: unggah CSV (maks. 5 MB, 5.000 baris). Contoh dataset yang digunakan: iris.csv
2. Supervised / Unsupervised: pilih fitur, algoritma, parameter, lalu jalankan.
3. Results: lihat metrik dan grafik, unduh CSV.

## Anggota dan pembagian tugas
1. Faya Syifa Nuraini (24031030010) - Tugas
2. Santang Sayidina Iqbar (24031030012) - Home, Upload Data, Preprocessing, Penyusunan Kode
3. Rizky Indra Setiawan (24031030013) - Tugas
4. Jovita Ananda Nariswari (24031030020) - Tugas
5. Yuyun Andini Susilowati (24031030022) - Tugas

## Sumber
Sebagian kode diadaptasi dari contoh resmi scikit-learn (BSD-3-Clause) dengan bantuan AI Claude dan ChatGPT.
Rincian referensi ada di komentar setiap bagian ml_project.py.