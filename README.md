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
b. Random Forest dapat digunakan untuk permasalahan klasifikasi maupun regresi.
3. Unsupervised Learning
Fitur ini untuk mengelompokkan data berdasarkan kemiripan karakteristik tanpa memerlukan variabel target. Algoritmanya:
a. K-Means yang dapat mengelompokkan data berdasarkan kedekatan terhadap pusat cluster.
b. Gaussian Mixture Model (GMM) dapat melakukan clustering dengan pendekatan distribusi probabilitas Gaussian.
c. DBSCAN yang dapat membentuk cluster berdasarkan kepadatan data dan dapat mengidentifikasi noise.
4. Result 
Fitur ini digunakan untuk menampilkan hasil analisis yang telah dijalankan, berupa
a. Metrik evaluasi model.
b. Tabel hasil prediksi untuk Supervised Learning.
c. Tabel hasil pengelompokan untuk Unsupervised Learning.
d. Visualisasi hasil analisis.
e. Fitur unduh hasil dalam format CSV.

# Syarat Penggunaan DataLab
1. Memiliki Python, Library atau package yang tercantum pada file requirements.txt, dan browser untuk mengakses aplikasi sebelum dijalankan.
2. Dataset yang digunakan berformat CSV dengan ukuran maksimal 5 MB, memiliki jumlah baris antara 1 sampai 5.000 bariis, dan memiliki maksimal 30 variabel fitur yang dipilih dalam satu analisis.

# Struktur Folder Proyek DataLab
1. app.py sebagai file utama yang menjalankan aplikasi Streamlit dan mengatur tampilan serta interaksi pengguna.
2. ml_project.py yang berisi fungsi pemrosesan data, pemodelan Machine Learning, evaluasi, dan visualisasi.
3. requirements.txt yang berisi daftar library yang diperlukan untuk menjalankan aplikasi.
4. README.md yang berisi deskripsi aplikasi dan petunjuk penggunaan.
5. iris.csv yang merupakan contoh dataset yang dapat digunakan untuk mencoba aplikasi.

# Instalasi dan Cara Menjalankan DataLab
1. Unduh atau clone repository DataLab dari Github.
2. Buka folder proyek menggunakan Visual Studio Code.
3. Pastikan Python sudah terinstal pada perangkat.
4. Instal seluruh library yang diperlukan dengan menjalankan perintah berikut: 
python -m pip install -r requirements.txt
5. Setelah instalasi selesai, jalankan aplikasi dengan menjalankan perintah berikut di terminal:
python -m streamlit run app.py
6. Aplikasi akan terbuka dan siap untuk digunakan.

# Cara Menggunakan DataLab
1. Home
Halaman ini menampilkan nama dan deskripsi singkat aplikasi serta informasi anggota kelompok. Pengguna dapat memilih menu yang tersedia melalui navigasi di bagian samping.
2. Upload Data
a. Pilih menu Upload Data.
b. Klik tombol browse files.
c. Pilih dataset berformat CSV yang ingin diupload dari perangkat.
d. Pastikan dataset memenuhi kriteria dataset pada syarat penggunaan aplikasi.
e. Setelah dataset berhasil diupload, aplikasi akan menampilkan informasi dataset, preview data, tipe variabel, dan jumlah missing values.
3. Supervised Learning
a. Pilih menu Supervised.
b. Tentukan jenis kasus klasifikasi atau regresi.
c. Pilih variabel target yang ingin diprediksi.
d. Pilih variabel fitur yang akan digunakan.
e. Pilih algoritma yang tersedia.
f. Atur parameter algoritma sesuai kebutuhan.
g. Tentukan proporsi data testing.
h. Klik tombol Jalankan Analisis untuk memulai pemodelan.
i. Setelah proses selesai, hasil analisis dapat dilihat pada menu Results.
4. Unsupervised Learning
a. Pilih menu Unsupervised.
b. Pilih variabel yang ingin digunakan dalam proses clustering.
c. Tentukan algoritma clustering yang ingin digunakan.
d. Atur jumlah cluster yang ingin digunakan.
e. Klik tombol Jalankan Clustering.
f. Setelah proses selesai, hasil pengelompokan dapat dilihat pada menu Results.
5. Result
a. Pilih menu Results untuk melihat hasil analisis.
b. Pada hasil Supervised Learning, pengguna dapat melihat metrik evaluasi, tabel hasil prediksi, dan visualisasi.
c. Pada hasil Unsupervised Learning, pengguna dapat melihat metrik evaluasi, tabel hasil clustering, dan visualisasi cluster.
d. Klik tombol unduh yang tersedia untuk menyimpan hasil analisis dalam format CSV.

# Akses DataLab
Aplikasi DataLab dapat diakses 
melalui repository GitHub dan tautan deployment berikut:

Repository GitHub: [Masukkan tautan repository GitHub]

Aplikasi Web: [Masukkan tautan aplikasi setelah deployment]


# Anggota Kelompok dan Pembagian Tugas
1. Faya Syifa Nuraini (24031030010) - Tugas
2. Santang Sayidina Iqbar (24031030012) - Home, Upload Data, Preprocessing, Penyusunan Kode
3. Rizky Indra Setiawan (24031030013) - Tugas
4. Jovita Ananda Nariswari (24031030020) - README, Repository GitHub
5. Yuyun Andini Susilowati (24031030022) - Tugas

# Sumber dan Referensi
Sebagian kode diadaptasi dari contoh resmi scikit-learn (BSD-3-Clause) dengan bantuan AI Claude dan ChatGPT.
Rincian referensi ada di komentar setiap bagian ml_project.py.