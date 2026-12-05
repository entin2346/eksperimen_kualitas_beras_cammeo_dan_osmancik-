Klasifikasi Varietas Beras Cammeo dan Osmancik dengan MLP

Tugas penelitian Kelompok 10, mata kuliah Jaringan Syaraf Tiruan, Program Studi Teknik Komputer, Universitas Negeri Makassar.

Deskripsi, Repositori ini berisi eksperimen klasifikasi dua varietas beras, Cammeo dan Osmancik, menggunakan Multilayer Perceptron (MLP). Masukan model adalah tujuh fitur morfologi butir beras. Selain membangun modelnya, kami membandingkan pengaruh jumlah lapisan tersembunyi, jumlah neuron, fungsi aktivasi, dan optimizer terhadap kinerja klasifikasi.

Tahapan yang dilakukan di notebook:

1. Memeriksa data: nilai kosong, baris ganda, dan tipe data.
2. Mengubah label kelas menjadi angka (Cammeo = 0, Osmancik = 1).
3. Menyamakan jumlah kedua kelas dengan undersampling acak, sehingga masing-masing 1.630 butir (total 3.260 butir).
4. Membagi data 80:20 secara stratified dengan seed 42, menghasilkan 2.608 data latih dan 652 data uji.
5. Normalisasi Min-Max di dalam pipeline, sehingga nilai minimum dan maksimum hanya dihitung dari data latih.
6. Mencoba 30 skenario konfigurasi MLP dengan validasi silang 5 lipatan pada data latih.
7. Melatih ulang konfigurasi terpilih sebanyak 10 kali dengan seed berbeda, lalu mengujinya pada data uji.

Konfigurasi yang diuji (5 x 3 x 2 = 30 skenario):

| Aspek | Nilai |
|---|---|
| Arsitektur lapisan tersembunyi | (8), (16), (32), (16, 8), (32, 16) |
| Fungsi aktivasi | relu, tanh, logistic |
| Optimizer | SGD, Adam |

Konfigurasi yang dipilih adalah satu lapisan tersembunyi dengan 8 neuron, aktivasi tanh, dan optimizer SGD (73 bobot dan bias). Pada data uji, model ini mencapai akurasi 0,9104 dan F1-score makro 0,9103.

Sumber Dataset

Dataset yang dipakai adalah Rice (Cammeo and Osmancik) dari UCI Machine Learning Repository.

- Tautan: https://archive.ics.uci.edu/dataset/545/rice+cammeo+and+osmancik
- Jumlah data: 3.810 butir (Cammeo 1.630, Osmancik 2.180)
- Fitur (7): Area, Perimeter, Major_Axis_Length, Minor_Axis_Length, Eccentricity, Convex_Area, Extent
- Label: Class (Cammeo atau Osmancik)

Sitasi:
Cinar, I. and Koklu, M. (2019). Classification of Rice Varieties Using Artificial Intelligence Methods. International Journal of Intelligent Systems and Applications in Engineering, 7(3), 188-194.

Dataset tersedia di repositori ini dalam dua format, Rice_Cammeo_Osmancik.arff dan Rice_Cammeo_Osmancik.xlsx. Notebook memakai file .arff.

## Isi Repositori

| File | Keterangan |
|---|---|
| eksperimen_mlp_beras1.ipynb | Notebook eksperimen |
| Rice_Cammeo_Osmancik.arff | Dataset yang dibaca notebook |
| Rice_Cammeo_Osmancik.xlsx | Dataset dalam format Excel |
| Rice_Dataset_(Commeo and Osmancik)_Citation) | File sitasi dataset |
| requirements.txt | Daftar library yang dibutuhkan |
| kelompok_10.md | Catatan kelompok |

Cara Menjalankan

1. Clone repositori:

   git clone https://github.com/entin2346/eksperimen_kualitas_beras_cammeo_dan_osmancik-.git
   cd eksperimen_kualitas_beras_cammeo_dan_osmancik-

2. Install dependensi:

   pip install -r requirements.txt

3. Pastikan file Rice_Cammeo_Osmancik.arff berada satu folder dengan notebook.

4. Buka notebook:

   jupyter notebook eksperimen_mlp_beras1.ipynb

5. Jalankan semua sel dari atas ke bawah. Bagian validasi silang 30 skenario butuh waktu beberapa menit, tergantung spesifikasi komputer.

Notebook juga bisa dijalankan di Google Colab. Upload dulu file .arff ke sesi Colab sebelum menjalankan sel pertama.

Semua keluaran disimpan otomatis ke folder hasil/, berupa tabel CSV (misalnya hasil_cv_30_skenario.csv, hasil_uji_10_seed.csv, ringkasan_kinerja.csv) dan gambar (matriks konfusi, kurva pelatihan, perbandingan skenario).

Dependensi

- Python 3
- numpy
- pandas
- matplotlib
- scipy (untuk membaca file .arff)
- scikit-learn
- jupyter

Anggota Kelompok

- Muja Adila Setiawan
- Fitri Afrianti
- Nur Azizah Eka Budiarti
