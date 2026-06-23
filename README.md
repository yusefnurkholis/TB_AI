<div align="center">

# 🌾 RiceLeaf AI

### Sistem Klasifikasi Penyakit Daun Padi Berbasis Computer Vision

Aplikasi web berbasis **Flask** dan **TensorFlow** untuk mengidentifikasi penyakit pada daun padi melalui gambar. Model menggunakan arsitektur **EfficientNetB0 Transfer Learning** dan dapat mengklasifikasikan empat jenis penyakit daun padi.

</div>

---

## 📌 Tentang Proyek

RiceLeaf AI merupakan aplikasi Computer Vision yang dikembangkan untuk membantu proses klasifikasi penyakit daun padi secara otomatis.

Pengguna dapat mengunggah gambar daun padi melalui halaman web. Sistem kemudian memproses gambar menggunakan model deep learning dan menampilkan:

- Hasil kelas penyakit yang diprediksi
- Tingkat keyakinan atau confidence
- Probabilitas untuk setiap kelas
- Peringatan apabila hasil prediksi memiliki confidence rendah
- Hasil evaluasi dan riwayat training model

Proyek ini dibuat sebagai implementasi pembelajaran **Artificial Intelligence**, **Deep Learning**, dan **Computer Vision**.

---

## 🦠 Kelas Penyakit

Model dapat mengklasifikasikan gambar ke dalam empat kelas berikut:

| No. | Kelas |
|---:|---|
| 1 | Bacterial Blight |
| 2 | Blast |
| 3 | Brown Spot |
| 4 | Tungro |

---

## ✨ Fitur Utama

- Upload dan preview gambar daun padi
- Prediksi penyakit menggunakan model `.keras`
- Menampilkan kelas hasil prediksi
- Menampilkan confidence hasil prediksi
- Menampilkan probabilitas seluruh kelas
- Menandai hasil sebagai tidak pasti apabila confidence kurang dari 60%
- Menampilkan accuracy dan loss model
- Menampilkan precision, recall, dan F1-score
- Menampilkan grafik training dan validation
- Menampilkan classification report
- Menampilkan confusion matrix
- Validasi file gambar
- Batas maksimum upload gambar sebesar 10 MB
- REST API untuk status model, hasil training, dan prediksi

---

## 🧠 Arsitektur Model

Model menggunakan:

```text
EfficientNetB0 Transfer Learning
```

Konfigurasi input model:

| Konfigurasi | Nilai |
|---|---:|
| Ukuran gambar | 224 × 224 piksel |
| Channel | 3 atau RGB |
| Jumlah kelas | 4 |
| Format model | Keras `.keras` |
| Metode | Transfer Learning |

---

## 📊 Hasil Evaluasi Model

Berdasarkan hasil evaluasi yang tersimpan pada konfigurasi model:

| Metrik | Hasil |
|---|---:|
| Test Accuracy | 99,31% |
| Test Loss | 0,02796 |
| Weighted Precision | 99,32% |
| Weighted Recall | 99,31% |
| Weighted F1-Score | 99,30% |

> Nilai evaluasi berasal dari hasil training model yang tersimpan di dalam proyek.

---

## 🛠️ Teknologi yang Digunakan

### Backend dan AI

- Python
- Flask 3.0.3
- TensorFlow 2.16.1
- NumPy 1.26.4
- Pillow 10.3.0

### Frontend

- HTML
- CSS
- JavaScript

### Model

- EfficientNetB0
- Transfer Learning
- Keras

---

## 📁 Struktur Folder

```text
TB_AI/
├── app.py
├── requirements.txt
├── README.md
├── EXPORT_WEB_ARTIFACTS_COLAB.py
│
├── model/
│   ├── rice_leaf_disease_model.keras
│   ├── model_config.json
│   └── LETAKKAN_MODEL_DI_SINI.txt
│
├── data/
│   ├── training_history.json
│   ├── classification_report.csv
│   ├── metrics.json
│   ├── confusion_matrix.json
│   └── LETAKKAN_HASIL_TRAINING_DI_SINI.txt
│
├── templates/
│   └── index.html
│
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── app.js
```

---

## ⚙️ Persiapan

Pastikan perangkat sudah memiliki:

- Python
- pip
- Git
- Koneksi internet saat instalasi library

Periksa Python dan pip:

```bash
python --version
pip --version
```

---

## 🚀 Instalasi di Windows

### 1. Clone repository

```powershell
git clone https://github.com/yusefnurkholis/TB_AI.git
```

### 2. Masuk ke folder proyek

```powershell
cd TB_AI
```

### 3. Buat virtual environment

```powershell
python -m venv .venv
```

### 4. Aktifkan virtual environment

Untuk PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Untuk Command Prompt:

```cmd
.venv\Scripts\activate
```

### 5. Instal seluruh dependensi

```powershell
pip install -r requirements.txt
```

### 6. Jalankan aplikasi

```powershell
python app.py
```

### 7. Buka aplikasi

Buka alamat berikut melalui browser:

```text
http://127.0.0.1:5000
```

---

## 🚀 Instalasi di macOS atau Linux

```bash
git clone https://github.com/yusefnurkholis/TB_AI.git
cd TB_AI

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
python3 app.py
```

Kemudian buka:

```text
http://127.0.0.1:5000
```

---

## 🖼️ Cara Menggunakan Aplikasi

1. Jalankan aplikasi menggunakan `python app.py`.
2. Buka `http://127.0.0.1:5000`.
3. Masuk ke bagian **Prediksi**.
4. Pilih atau unggah gambar daun padi.
5. Pastikan file yang dipilih merupakan gambar yang valid.
6. Jalankan proses prediksi.
7. Sistem akan menampilkan:
   - Nama kelas penyakit
   - Confidence prediksi
   - Probabilitas setiap kelas
   - Status ketidakpastian prediksi

---

## 🔌 API Endpoint

| Method | Endpoint | Fungsi |
|---|---|---|
| `GET` | `/` | Menampilkan halaman utama aplikasi |
| `GET` | `/api/status` | Memeriksa ketersediaan model dan artefak training |
| `GET` | `/api/results` | Mengambil metrik dan hasil evaluasi model |
| `POST` | `/api/predict` | Melakukan prediksi dari gambar yang diunggah |

### Contoh request prediksi dengan cURL

```bash
curl -X POST \
  -F "image=@contoh_daun.jpg" \
  http://127.0.0.1:5000/api/predict
```

### Contoh respons prediksi

```json
{
  "predicted_class": "Blast",
  "confidence": 0.98,
  "uncertain": false,
  "probabilities": [
    {
      "class": "Blast",
      "probability": 0.98
    },
    {
      "class": "Brownspot",
      "probability": 0.01
    }
  ]
}
```

---

## 📦 Artefak Model yang Dibutuhkan

Aplikasi membutuhkan beberapa file agar seluruh fitur berjalan dengan lengkap.

### Folder `model`

```text
model/rice_leaf_disease_model.keras
model/model_config.json
```

### Folder `data`

```text
data/training_history.json
data/classification_report.csv
data/metrics.json
data/confusion_matrix.json
```

Jika file belum tersedia:

- Fitur prediksi dapat dinonaktifkan
- Grafik training tidak dapat ditampilkan
- Classification report tidak dapat ditampilkan
- Confusion matrix tidak dapat ditampilkan
- Metrik tertentu akan ditampilkan sebagai belum tersedia

---

## ⚠️ Penyesuaian Nama File

Pastikan nama classification report adalah:

```text
classification_report.csv
```

Apabila file masih bernama:

```text
classification_report (2).csv
```

ubah namanya melalui PowerShell:

```powershell
Rename-Item ".\data\classification_report (2).csv" "classification_report.csv"
```

Hal ini diperlukan karena aplikasi mencari file dengan nama tepat:

```text
data/classification_report.csv
```

---

## 🧪 Pemeriksaan Status Sistem

Setelah aplikasi berjalan, buka endpoint:

```text
http://127.0.0.1:5000/api/status
```

Contoh hasil:

```json
{
  "model_ready": true,
  "config_ready": true,
  "history_ready": true,
  "report_ready": true,
  "metrics_ready": true,
  "confusion_ready": true,
  "class_names": [
    "Bacterialblight",
    "Blast",
    "Brownspot",
    "Tungro"
  ],
  "architecture": "EfficientNetB0 Transfer Learning",
  "image_size": 224
}
```

Apabila terdapat nilai `false`, periksa kembali file yang dibutuhkan pada folder `model` atau `data`.

---

## ❗ Troubleshooting

### TensorFlow gagal diinstal

Pastikan versi Python yang digunakan kompatibel dengan versi TensorFlow pada `requirements.txt`.

Perbarui pip:

```powershell
python -m pip install --upgrade pip
```

Kemudian ulangi:

```powershell
pip install -r requirements.txt
```

### Virtual environment tidak dapat diaktifkan

Jalankan PowerShell sebagai pengguna biasa, kemudian gunakan:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
```

### Model tidak ditemukan

Pastikan file berikut tersedia:

```text
model/rice_leaf_disease_model.keras
```

### Konfigurasi kelas kosong

Pastikan file berikut tersedia dan berisi `class_names`:

```text
model/model_config.json
```

### File terlalu besar

Aplikasi hanya menerima file dengan ukuran maksimum 10 MB.

### Keluar dari virtual environment

```powershell
deactivate
```

---

## 🔄 Memperbarui Repository

Setelah melakukan perubahan:

```powershell
git add .
git commit -m "Memperbarui proyek RiceLeaf AI"
git push
```

---

## ⚠️ Catatan

- Hasil prediksi bergantung pada kualitas dan karakteristik dataset training.
- Gunakan gambar daun yang jelas dan memiliki pencahayaan yang cukup.
- Model hanya mengenali kelas yang digunakan saat proses training.
- Aplikasi ini dibuat untuk tujuan pembelajaran dan pengembangan sistem Computer Vision.
- Hasil prediksi tidak menggantikan pemeriksaan langsung oleh ahli pertanian.

---

## 📄 Lisensi

Repository ini belum menyertakan file lisensi khusus. Tambahkan file `LICENSE` apabila proyek akan didistribusikan atau dikembangkan sebagai proyek terbuka.

---

<div align="center">

Dibuat sebagai proyek Artificial Intelligence dan Computer Vision untuk klasifikasi penyakit daun padi.

</div>
