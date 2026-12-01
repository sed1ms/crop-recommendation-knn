# PLAN.md — Sistem Rekomendasi Tanaman Pertanian (KNN)

Dokumen ini adalah acuan alur kerja (*workflow blueprint*) untuk pengerjaan **Tugas Besar Mata Kuliah Kecerdasan Buatan** secara mandiri (*One Man Show*).

---

## 1. Informasi Proyek
* **Judul Sistem:** Sistem Rekomendasi Jenis Tanaman Pertanian Berdasarkan Kondisi Unsur Hara Tanah dan Iklim Menggunakan Algoritma K-Nearest Neighbors (KNN).
* **Algoritma Wajib:** K-Nearest Neighbors (KNN) — Klasifikasi.
* **Bahasa Pemrograman:** Python (3.10+).
* **Dataset:** `Crop_recommendation.csv` (Kaggle — *Crop Recommendation Dataset* oleh Atharva Ingle, 2.200 sampel, 22 kelas tanaman, 7 fitur numerik: `N`, `P`, `K`, `temperature`, `humidity`, `ph`, `rainfall`, 1 target: `label`).
* **Fokus Utama Penilaian:** Validasi dan evaluasi hasil luaran model secara ilmiah (bukan sekadar aplikasi berjalan), serta penguasaan algoritma saat UAS.
* **Tenggat Waktu:**
  * Pendaftaran Topik: Sabtu, 4 Desember 2026.
  * Pengumpulan Akhir (Program Python, GitHub, Laporan, Video Presentasi): Kamis, 31 Desember 2026.

---

## 2. Aturan Kerja untuk Agen AI (Google Antigravity)
1. **Eksekusi Bertahap (Phase-by-Phase):** Kerjakan hanya **satu fase** sesuai instruksi pengguna. Jangan melompat ke fase berikutnya sebelum kriteria selesai (*Definition of Done*) pada fase saat ini diverifikasi.
2. **Reproduksibilitas:** Selalu gunakan `random_state=42` pada setiap proses acak (seperti `train_test_split` dan `StratifiedKFold`).
3. **Anti *Data Leakage*:** Proses *feature scaling* (`StandardScaler`) **wajib** dilakukan setelah *train-test split* atau dibungkus di dalam `sklearn.pipeline.Pipeline`.
4. **Kode Bersih & Terdokumentasi:** Berikan komentar singkat pada bagian logika penting dan sediakan ringkasan penjelasan singkat setelah menyelesaikan setiap file agar pengguna dapat menguasainya untuk UAS.

---

## 3. Target Struktur Direktori

```text
rekomendasi-tanaman-knn/
├── data/
│   └── Crop_recommendation.csv       # Dataset mentah dari Kaggle
├── notebooks/
│   └── eksperimen_validasi_knn.ipynb # Eksplorasi data, tuning K, & evaluasi
├── models/
│   └── knn_crop_pipeline.pkl         # Model final + scaler tersimpan
├── outputs/
│   ├── distribusi_fitur.png          # Visualisasi EDA untuk laporan
│   ├── grafik_akurasi_k.png          # Grafik evaluasi nilai K & metrik jarak
│   └── confusion_matrix.png          # Confusion Matrix model terbaik
├── src/
│   ├── train.py                      # Script melatih & menyimpan pipeline final
│   └── knn_manual.py                 # Implementasi KNN from scratch (verifikasi UAS)
├── app.py                            # Aplikasi prediksi interaktif (Streamlit)
├── PLAN.md                           # Dokumen rencana kerja ini
├── requirements.txt                  # Daftar dependensi Python
├── .gitignore                        # Abaikan venv, __pycache__, dll.
└── README.md                         # Dokumentasi repositori GitHub
```

---

## 4. Rencana Eksekusi Per Fase

### Fase 0: Inisialisasi Proyek & Environment (Target: 2 – 4 Des 2026)
**Tugas Mandiri Pengguna (Sebelum Coding):**
- [ ] Mendaftarkan nama dan judul rencana sistem di *sheet* kelas sebelum 4 Desember 2026.
- [ ] Mengunduh `Crop_recommendation.csv` dari Kaggle dan meletakkannya di folder `data/`.

**Tugas Agen AI:**
- [ ] Membuat struktur folder: `data/`, `notebooks/`, `models/`, `outputs/`, `src/`.
- [ ] Membuat file `requirements.txt` berisi: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `joblib`, `streamlit`, `jupyter`.
- [ ] Membuat file `.gitignore` standar untuk proyek Python (`venv/`, `__pycache__/`, `.ipynb_checkpoints/`, `.DS_Store`).
- [ ] Menyiapkan *virtual environment* (`venv`) dan menginstal seluruh dependensi dari `requirements.txt`.

**Kriteria Selesai (*Done*):**
* File `data/Crop_recommendation.csv` tersedia dan terbaca.
* Seluruh library di `requirements.txt` terinstal tanpa *error*.

---

### Fase 1: Eksplorasi Data (EDA) & Preprocessing (Target: 5 – 8 Des 2026)
**Tugas Agen AI:**
- [ ] Membuat `notebooks/eksperimen_validasi_knn.ipynb` (Bagian 1: EDA & Preprocessing).
- [ ] Menampilkan dimensi data (`shape`), tipe data (`info`), pengecekan *missing values* (`isnull().sum()`), dan data duplikat (`duplicated().sum()`).
- [ ] Menampilkan distribusi kelas target (`label`) untuk memastikan keseimbangan 22 jenis tanaman.
- [ ] Menampilkan statistik deskriptif (`min`, `max`, `mean`, `std`) dari 7 fitur input sebagai acuan rentang *slider* aplikasi nantinya.
- [ ] Membuat visualisasi *boxplot* atau *correlation heatmap* untuk menunjukkan perbedaan skala antar fitur, lalu menyimpannya ke `outputs/distribusi_fitur.png`.
- [ ] Memisahkan data latih dan data uji (*Train-Test Split*) dengan rasio **80:20** menggunakan `stratify=y` dan `random_state=42`.

**Kriteria Selesai (*Done*):**
* Notebook berjalan mulus dari atas ke bawah.
* Grafik EDA tersimpan di `outputs/distribusi_fitur.png`.
* Data latih dan uji terpisah dengan proporsi kelas seimbang.

---

### Fase 2: Eksperimen, Validasi & Evaluasi Model (Target: 9 – 14 Des 2026)
**Tugas Agen AI:**
- [ ] Melanjutkan `notebooks/eksperimen_validasi_knn.ipynb` (Bagian 2: Eksperimen & Validasi).
- [ ] **Eksperimen 1 (Dampak Feature Scaling):** Membandingkan akurasi KNN baseline (`n_neighbors=5`) **tanpa scaling** vs **dengan `StandardScaler`** (di dalam `Pipeline`).
- [ ] **Eksperimen 2 (Hyperparameter Tuning):** Menguji nilai $K$ ganjil (`1, 3, 5, ..., 25`) dan membandingkan metrik jarak `euclidean` vs `manhattan` menggunakan **5-Fold Stratified Cross-Validation**.
- [ ] Membuat grafik perbandingan akurasi Cross-Validation terhadap nilai $K$ untuk kedua metrik jarak, lalu menyimpannya ke `outputs/grafik_akurasi_k.png`.
- [ ] **Eksperimen 3 (Evaluasi Model Terbaik):** Melatih model terbaik pada data latih dan mengevaluasinya pada data uji:
  * Menampilkan *Accuracy* dan *Classification Report* (*Precision, Recall, F1-Score*).
  * Membuat dan menyimpan *Confusion Matrix* resolusi tinggi ke `outputs/confusion_matrix.png`.
  * Menampilkan daftar pasangan kelas tanaman yang paling sering salah prediksi (*misclassification analysis*) untuk bahan pembahasan laporan.

**Kriteria Selesai (*Done*):**
* Parameter terbaik ($K$ optimal dan metrik jarak) terpilih berdasarkan bukti kuantitatif.
* Semua grafik evaluasi tersimpan rapi di `outputs/`.

---

### Fase 3: Training Pipeline & Verifikasi KNN Manual (Target: 15 – 18 Des 2026)
**Tugas Agen AI:**
- [ ] Membuat `src/train.py` yang:
  * Membaca `data/Crop_recommendation.csv`.
  * Membangun `Pipeline([('scaler', StandardScaler()), ('knn', KNeighborsClassifier(...))])` dengan parameter terbaik dari Fase 2.
  * Melatih model dan menyimpannya ke `models/knn_crop_pipeline.pkl` menggunakan `joblib`.
  * Mencetak akurasi uji di terminal sebagai konfirmasi.
- [ ] Membuat `src/knn_manual.py` (untuk pembuktian penguasaan algoritma saat UAS):
  * Mengimplementasikan perhitungan jarak (Euclidean/Manhattan) dan *majority voting* KNN secara manual hanya menggunakan `numpy` (tanpa `KNeighborsClassifier`).
  * Membuat fungsi verifikasi yang membandingkan hasil prediksi `knn_manual.py` dengan `scikit-learn` pada minimal 10 sampel data uji.

**Kriteria Selesai (*Done*):**
* `models/knn_crop_pipeline.pkl` berhasil dibuat tanpa *error*.
* Skrip `src/knn_manual.py` menghasilkan kecocokan prediksi **100%** terhadap `scikit-learn` (*assertion passed*).

---

### Fase 4: Aplikasi Demo (Streamlit) & Dokumentasi GitHub (Target: 19 – 23 Des 2026)
**Tugas Agen AI:**
- [ ] Membuat `app.py` menggunakan **Streamlit** yang:
  * Memuat `models/knn_crop_pipeline.pkl`.
  * Menyediakan 7 input parameter (`N`, `P`, `K`, `temperature`, `humidity`, `ph`, `rainfall`) dengan rentang nilai realistis berdasarkan EDA Fase 1.
  * Menampilkan **Rekomendasi Tanaman Utama** beserta tingkat keyakinan (*confidence score*).
  * Menampilkan **Top-3 Rekomendasi Tanaman Alternatif** menggunakan `predict_proba()`.
  * Menampilkan ringkasan tabel input pengguna.
- [ ] Menulis `README.md` lengkap (judul, latar belakang singkat, sumber dataset, ringkasan hasil evaluasi terbaik, dan langkah menjalankan `train.py` serta `app.py`).

**Kriteria Selesai (*Done*):**
* Aplikasi berjalan lancar lewat perintah `streamlit run app.py`.
* Seluruh kode, model, dan dokumentasi telah di-*commit* dan di-*push* ke repositori GitHub.

---

### Fase 5: Laporan, Video Presentasi & Persiapan UAS (Target: 24 – 30 Des 2026)
**Tugas Mandiri Pengguna:**
- [ ] Menyusun dokumen laporan sesuai template dosen dengan memasukkan tabel EDA, perbandingan *scaling*, grafik $K$, dan analisis *Confusion Matrix* dari `outputs/`.
- [ ] Merekam video presentasi (penjelasan masalah, alur KNN, hasil validasi/evaluasi, dan demo langsung `app.py`).
- [ ] Mempelajari ulang `src/knn_manual.py` dan alasan pemilihan `StandardScaler` serta nilai $K$ optimal untuk sesi tanya jawab UAS.
- [ ] Mengumpulkan seluruh luaran (Program Python, Link GitHub, Laporan, Video Presentasi) sebelum **Kamis, 31 Desember 2026**.