# Arsip Tugas Visi Komputer

## Identitas

- **Nama** : Naufal Azka Fadhlillah
- **NIM** : 4.33.25.2.16
- **Kelas** : TI-2C

## Deskripsi Repository

Repository ini merupakan arsip tugas mata kuliah Visi Komputer. Di dalamnya berisi kumpulan jobsheet/praktikum yang dikerjakan selama perkuliahan, mencakup topik klasifikasi gambar, regresi berbasis citra, serta analisis pose dan geometri tubuh menggunakan Python dan pustaka pendukung seperti TensorFlow/Keras, scikit-learn, OpenCV, dan MediaPipe.

## Daftar Jobsheet

### 1. Jobsheet 02 — Klasifikasi Gambar (`Praktikum_02_Klasifikasi_Gambar.ipynb`)
Membahas teknik klasifikasi citra dari yang sederhana hingga yang lebih kompleks:
- **D1 — MNIST (dasar):** memuat dan menampilkan sampel dataset digit tulisan tangan MNIST.
- **D2 — Machine Learning Tradisional (SVM):** klasifikasi digit MNIST menggunakan Support Vector Machine, termasuk percobaan perubahan kernel (mis. `linear` ke `rbf`).
- **D3 — CNN Sederhana (MNIST):** membangun model Convolutional Neural Network sederhana untuk klasifikasi digit.
- **D4 — Dataset Lebih Kompleks (CIFAR-10):** melatih CNN pada dataset CIFAR-10 dan menambahkan regularisasi (Dropout) untuk mengurangi overfitting.
- **D5 — Transfer Learning (VGG16):** memanfaatkan model pralatih VGG16 dan melakukan fine-tuning pada lapisan akhir.
- **D6 — Evaluasi Model:** mengevaluasi performa model menggunakan confusion matrix, precision, recall, dan F1-score, serta mengidentifikasi kelas yang paling sering salah diklasifikasikan.

### 2. Jobsheet 03 — Teknik Regresi Gambar (`Praktikum_03_Teknik_Regresi_Gambar.ipynb`)
Membahas penerapan regresi berbasis citra untuk memprediksi nilai kontinu:
- **D1 — Regresi dari Citra Sintetis:** memprediksi radius lingkaran dari citra sintetis yang dibangkitkan secara programatik.
- **D2 — Prediksi Umur (UTKFace):** memprediksi usia seseorang dari citra wajah menggunakan dataset UTKFace.
- **D3 — Pawpularity:** memprediksi skor popularitas (Pawpularity) hewan peliharaan berdasarkan citra.

### 3. Jobsheet 04 — Teknik Analisis Pose & Geometri Tubuh pada Gambar (`Praktikum_04_Teknik Analisis Pose & Geometri Tubuh pada Gambar.ipynb`)
Membahas deteksi landmark tubuh/wajah/tangan secara real-time menggunakan MediaPipe (via cvzone) dan OpenCV:
- **D1 — Inisialisasi Kamera & Akuisisi Citra:** membuka kamera, menampilkan citra real-time, dan mencatat FPS.
- **D2 — Deteksi Pose & Analisis Sudut Tubuh:** mendeteksi kerangka tubuh, menghitung sudut sendi (siku/lutut) dengan rumus dot product, dan memeriksa rentang sudut.
- **D3 — Deteksi Wajah & Analisis Kedipan Mata:** mendeteksi Face Mesh (468 titik) dan menghitung Eye Aspect Ratio (EAR) untuk mendeteksi kedipan.
- **D4 — Deteksi Tangan & Penghitungan Jumlah Jari:** mendeteksi 21 landmark tangan dan menghitung jumlah jari yang terangkat.
- **D5 — Pengenalan Gestur Tangan:** mengklasifikasikan gestur (mis. ROCK/PAPER/SCISSORS/OK/THUMBS_UP) berdasarkan relasi geometris antar landmark, serta mengukur waktu respons per frame.
- **D6 — Analisis Gerakan Tubuh & Penghitung Aktivitas:** menghitung repetisi squat dan push-up menggunakan sudut/rasio tubuh dengan logika kondisi dan debounce, dilengkapi uji logika penghitung berbasis simulasi (tanpa kamera).

## Catatan

- Model MediaPipe (`*.task`) disertakan di repository untuk mendukung Jobsheet 04.
- Folder environment lokal (`venv/`, `.venv/`) tidak diikutsertakan ke repository (lihat `.gitignore`).
