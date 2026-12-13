# Replikasi dan Analisis Optimasi Clustering Data Teks Bahasa Indonesia Menggunakan Algoritma Particle Swarm Optimization: Studi Kasus Terjemahan Al-Qur'an

## 1. Deskripsi Proyek

Proyek ini merupakan implementasi dan replikasi penelitian mengenai optimasi clustering data teks terjemahan Al-Qur'an menggunakan algoritma Particle Swarm Optimization (PSO). Fokus utama penelitian adalah mengoptimalkan posisi centroid untuk memperoleh hasil pengelompokan data yang lebih baik.

Penelitian ini menerapkan dan membandingkan tiga metode, yaitu K-Means++, K-Means PSO, dan Hybrid PSO. Algoritma PSO digunakan untuk mencari kombinasi posisi centroid terbaik melalui proses pencarian berulang berdasarkan nilai fitness.

## 2. Anggota Kelompok

1. Fina Nihayatul Husna
2. Ulfia Nurmalizha Ramadhani
3. Hidayah Atma Negara

## 3. Dataset

Dataset yang digunakan adalah `Dataset Terjemah-Al-Quran.csv` dengan 6.234 baris dan 3 kolom:

- `Id`: Identitas ayat.
- `Terjemah`: Teks terjemahan Al-Qur'an.
- `TjClean`: Teks yang telah melalui preprocessing.

Terdapat selisih 2 data dibandingkan dengan jurnal yang mencatat sebanyak 6.236 ayat.

## 4. Alur Kerja Program

Implementasi program dilakukan melalui beberapa tahapan:

1. **Import Library:** Memanggil pustaka Python yang diperlukan.
2. **Memuat Dataset:** Membaca dan memeriksa struktur dataset.
3. **Preprocessing:** Menggunakan teks pada kolom `TjClean` yang telah melalui proses lemmatization dan stopword removal.
4. **Pembobotan TF-IDF:** Mengubah teks menjadi representasi numerik agar dapat diproses oleh algoritma clustering.
5. **Perhitungan Jarak:** Menghitung jarak Euclidean antara data dan centroid.
6. **Pencarian Jumlah Cluster:** Menguji K-Means++ dengan jumlah cluster K = 3 sampai K = 9.
7. **Optimasi PSO:** Mencari posisi centroid terbaik menggunakan mekanisme pergerakan partikel berdasarkan pBest dan gBest.
8. **Perbandingan Model:** Membandingkan K-Means++, K-Means PSO, dan Hybrid PSO dengan K = 4.
9. **Evaluasi dan Analisis:** Membandingkan hasil clustering berdasarkan metrik evaluasi dan proses konvergensi.

## 5. Optimasi Particle Swarm Optimization (PSO)

Particle Swarm Optimization merupakan algoritma optimasi yang terinspirasi dari perilaku kolektif sekelompok partikel dalam mencari solusi terbaik. Dalam penelitian ini, PSO digunakan untuk mengoptimalkan posisi centroid pada proses clustering.

Setiap partikel merepresentasikan satu kandidat solusi berupa kumpulan centroid sebanyak K cluster. Posisi partikel kemudian dievaluasi menggunakan fungsi fitness untuk mengetahui kualitas pengelompokan yang dihasilkan.

### 5.1 Representasi dan Inisialisasi Partikel

Setiap partikel merepresentasikan sekumpulan centroid dalam ruang fitur TF-IDF. Dengan jumlah cluster K = 4, setiap partikel memiliki empat centroid.

Populasi terdiri atas 10 partikel yang diinisialisasi menggunakan pemilihan data secara acak. Setiap partikel memiliki posisi dan kecepatan yang digunakan dalam proses optimasi.

### 5.2 Fungsi Fitness

Fungsi fitness digunakan untuk mengukur kualitas solusi yang dihasilkan setiap partikel. Penelitian ini menggunakan Silhouette Coefficient sebagai fungsi fitness utama.

Nilai Silhouette yang lebih tinggi menunjukkan kualitas pengelompokan yang lebih baik. Karena PSO dalam implementasi ini bekerja dengan meminimalkan fungsi objektif, nilai fitness menggunakan negatif dari Silhouette Coefficient.

Dengan demikian, proses optimasi diarahkan untuk mencari nilai Silhouette tertinggi.

### 5.3 Pembaruan pBest dan gBest

Dalam proses optimasi, terdapat dua komponen penting:

- **pBest (Personal Best):** Posisi terbaik yang pernah dicapai oleh masing-masing partikel berdasarkan nilai fitness.
- **gBest (Global Best):** Posisi terbaik yang ditemukan dari seluruh partikel dalam populasi.

Kedua komponen tersebut menjadi acuan bagi partikel dalam menentukan arah pergerakan menuju solusi yang lebih baik.

### 5.4 Pembaruan Kecepatan dan Posisi Partikel

Setiap iterasi, kecepatan dan posisi partikel diperbarui berdasarkan pengalaman terbaik individu dan pengalaman terbaik seluruh populasi.

Parameter yang digunakan dalam implementasi adalah:

| Parameter | Nilai |
|---|---:|
| Jumlah partikel | 10 |
| Maksimum iterasi | 2.000 |
| Inertia weight (w) | 0,72 |
| Koefisien kognitif (c1) | 1,49 |
| Koefisien sosial (c2) | 1,49 |
| Jumlah cluster (K) | 4 |

Nilai parameter PSO tersebut merupakan asumsi implementasi karena tidak seluruhnya dijelaskan secara rinci dalam jurnal.

### 5.5 Proses Optimasi

Proses optimasi PSO dilakukan melalui tahapan berikut:

1. Menginisialisasi populasi partikel dengan posisi centroid secara acak.
2. Menghitung nilai fitness setiap partikel.
3. Menentukan pBest dan gBest berdasarkan nilai fitness terbaik.
4. Memperbarui kecepatan dan posisi setiap partikel.
5. Menghitung kembali nilai fitness setelah perpindahan partikel.
6. Memperbarui pBest dan gBest apabila ditemukan solusi yang lebih baik.
7. Mengulangi proses hingga mencapai maksimum 2.000 iterasi.
8. Menggunakan posisi gBest sebagai centroid akhir untuk menentukan anggota setiap cluster.

## 6. Metode yang Dibandingkan

### 6.1 K-Means++

Metode K-Means++ digunakan sebagai metode pembanding dengan menentukan centroid awal menggunakan pendekatan inisialisasi K-Means++. Pengelompokan dilakukan berdasarkan jarak terdekat antara data dan centroid.

### 6.2 K-Means PSO

K-Means PSO menggunakan PSO murni untuk mengoptimalkan posisi centroid. Seluruh partikel diinisialisasi secara acak, kemudian diperbarui berdasarkan pBest dan gBest. Posisi gBest menjadi centroid akhir untuk menentukan hasil pengelompokan.

### 6.3 Hybrid PSO

Hybrid PSO menggabungkan proses K-Means dengan optimasi PSO. Hasil satu kali proses K-Means digunakan sebagai posisi awal partikel pertama, sedangkan partikel lainnya diinisialisasi secara acak.

Selanjutnya, seluruh partikel mengikuti proses optimasi PSO untuk memperoleh posisi centroid terbaik.

## 7. Evaluasi Model

Hasil clustering dievaluasi menggunakan tiga metrik:

- **SSE (Sum of Squared Errors):** Mengukur total kuadrat jarak anggota cluster terhadap centroid.
- **Silhouette Coefficient:** Mengukur kualitas pengelompokan berdasarkan kedekatan anggota dalam cluster dan pemisahan antarcluster.
- **Quantization Error:** Mengukur rata-rata jarak anggota cluster terhadap centroid-nya.

Selain itu, dilakukan pengamatan terhadap grafik konvergensi untuk melihat perkembangan nilai gBest selama proses optimasi PSO.

## 8. Pengaturan Eksperimen

Eksperimen dilakukan menggunakan pengaturan berikut:

- Jumlah cluster utama: K = 4.
- Jumlah partikel PSO: 10.
- Maksimum iterasi PSO: 2.000.
- Jumlah pengulangan setiap model: 20 run.
- Random seed: 42.

Pengujian jumlah cluster K = 3 hingga K = 9 dilakukan terlebih dahulu menggunakan K-Means++.

## 9. Library yang Digunakan

Program menggunakan beberapa library Python:

- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn

Instalasi library:

```bash
pip install numpy pandas scipy matplotlib scikit-learn
```

## 10. Cara Menjalankan Program

1. Clone atau unduh repository GitHub.
2. Pastikan file notebook dan dataset berada dalam satu folder.
3. Instal seluruh library yang diperlukan.
4. Buka file `.ipynb` menggunakan Jupyter Notebook atau Google Colab.
5. Jalankan seluruh cell secara berurutan.
6. Hasil clustering, evaluasi, dan grafik konvergensi akan ditampilkan sesuai proses program.

## 11. Reproduksibilitas

Program menggunakan random seed sebesar 42 untuk membantu menjaga konsistensi hasil eksperimen. Pengaturan parameter, inisialisasi partikel, perhitungan fitness, serta proses pembaruan posisi dan kecepatan telah dicantumkan dalam notebook sehingga implementasi dapat dijalankan kembali pada perangkat lain dengan dataset dan library yang sesuai.

## 12. Referensi

Wahyudi, M. D. R., dkk. *Optimizing Clustering of Indonesian Text Data Using Particle Swarm Optimization Algorithm: A Case Study of the Quran Translation.*

Link jurnal: https://www.researchgate.net/profile/M-Didik-R-Wahyudi-2/publication/379064219_Optimizing_Clustering_of_Indonesian_Text_Data_Using_Particle_Swarm_Optimization_Algorithm_A_Case_Study_of_the_Quran_Translation/links/6668ed5ca54c5f0b945ff53f/Optimizing-Clustering-of-Indonesian-Text-Data-Using-Particle-Swarm-Optimization-Algorithm-A-Case-Study-of-the-Quran-Translation.pdf
