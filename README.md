# Klasifikasi Ekspresi Wajah Menggunakan Convolutional Neural Network

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/analisis335-ai/PROJECT-BESAR-AI/blob/main/AI_CNN_KEL_1.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)

Project ini membangun model **Convolutional Neural Network (CNN)** untuk mengklasifikasikan ekspresi wajah ke dalam **3 kelas sentimen emosi** (positif, netral, negatif) menggunakan dataset **FER2013**.

---

## 👥 Anggota Kelompok 1

| No | Nama                 | NIM        |
|----|----------------------|------------|
| 1  | Muhamad Adhit Asis   | F1G125039  |
| 2  | Reinaldi Novaldo     | F1G125049  |
| 3  | Awdiyah Suhaila      | F1G125004  |
| 4  | Wa Ode Nur Aisya     | F1G125019  |

---

## 📌 Deskripsi Project

Dataset FER2013 aslinya memiliki 7 kelas emosi. Pada project ini, ketujuh kelas tersebut **digabung menjadi 3 kelas** agar klasifikasi lebih sederhana dan lebih stabil:

| Kelas Akhir | Emosi Asli (FER2013)                  |
|-------------|----------------------------------------|
| `positif`   | happy                                  |
| `netral`    | neutral, surprise                      |
| `negatif`   | angry, disgust, fear, sad              |

### Distribusi Data

| Split | negatif | netral | positif |
|-------|--------:|-------:|--------:|
| Train | 13.358  | 8.136  | 7.215   |
| Test  | 3.340   | 2.064  | 1.774   |

Karena distribusi kelas tidak seimbang, digunakan **class weight (balanced)** saat training.

---

## 🧠 Arsitektur & Metode

- **Input**: citra grayscale ukuran 48×48 piksel
- **Pembagian data**: 85% training, 15% validasi (dari folder train), test terpisah
- **Augmentasi data**: random flip horizontal, rotasi, translasi, zoom, brightness, dan contrast
- **Preprocessing**: rescaling 1/255 dan Gaussian noise ringan (hanya saat training)
- **Arsitektur CNN**:
  - 4 blok konvolusi (filter 32 → 64 → 128 → 256), masing-masing berisi 2× `Conv2D (3×3)` + `BatchNormalization` + `ReLU`, lalu `MaxPooling2D` dan `Dropout`
  - `Flatten` → `Dense(256)` + `BatchNormalization` + `ReLU` + `Dropout(0.5)`
  - Output `Dense(3, softmax)`
- **Optimizer**: Adam (learning rate 1e-3)
- **Loss**: Sparse Categorical Crossentropy
- **Callbacks**: `EarlyStopping`, `ReduceLROnPlateau`, dan `ModelCheckpoint` (menyimpan model terbaik)
- **Epoch maksimum**: 20, batch size 64
- **Evaluasi**: akurasi, macro F1-score, classification report, confusion matrix, dan perbandingan dengan baseline (selalu menebak kelas terbanyak)

---

## 📁 Struktur Repository

```
PROJECT-BESAR-AI/
├── AI_CNN_KEL_1.ipynb    # Notebook utama (preprocessing, training, evaluasi, prediksi)
└── README.md
```

Output yang dihasilkan notebook (disimpan di `/content/hasil`):

- `model_terbaik.keras` – model dengan val_loss terbaik
- `kurva_training.png` – kurva loss dan akurasi
- `confusion_matrix.png` – confusion matrix (jumlah dan ternormalisasi)

---

## 🗂️ Dataset

- **Sumber**: [FER2013](https://www.kaggle.com/datasets/msambare/fer2013) (format gambar per folder emosi, `train/` dan `test/`)
- Dataset disiapkan dalam file `archive.zip`, kemudian diekstrak dan dikelompokkan ulang menjadi 3 kelas oleh notebook.

---

## 🚀 Cara Menjalankan

### Opsi 1: Google Colab (disarankan)

1. Klik badge **Open In Colab** di bagian atas.
2. Aktifkan GPU: `Runtime > Change runtime type > GPU`.
3. Siapkan dataset `archive.zip`, lalu pilih salah satu:
   - Letakkan di Google Drive pada `MyDrive/dataset_AI kel _1/archive.zip` (sesuai path di notebook), atau
   - Unggah langsung ke panel **Files** Colab sebagai `/content/archive.zip`.
4. Jalankan seluruh sel secara berurutan (`Runtime > Run all`).

### Opsi 2: Lokal

```bash
pip install tensorflow numpy matplotlib scikit-learn pillow
```

Kemudian sesuaikan path dataset pada notebook dan hapus bagian yang bergantung pada `google.colab` (mount Drive dan `files.upload()`).

---

## 🔍 Prediksi Gambar Baru

Notebook menyediakan fungsi `prediksi_gambar(path, kotak=None)` untuk memprediksi ekspresi dari gambar yang diunggah. Fungsi ini menampilkan:

- bounding box berwarna sesuai kelas (hijau = positif, kuning = netral, merah = negatif),
- probabilitas setiap kelas,
- citra 48×48 grayscale yang dilihat model.

Jika wajah hanya menempati sebagian gambar, gunakan parameter `kotak=(kiri, atas, kanan, bawah)` dengan nilai relatif 0–1, misalnya `kotak=(0.45, 0.20, 0.85, 0.80)`.

---

## 📊 Hasil

> Isi bagian ini setelah menjalankan notebook (lihat output sel evaluasi).

| Metrik                              | Nilai |
|-------------------------------------|-------|
| Test Accuracy                       | …     |
| Macro F1-score                      | …     |
| Baseline (tebak kelas terbanyak)    | …     |

---

## 🛠️ Teknologi

- Python, TensorFlow / Keras
- NumPy, Matplotlib, Pillow
- scikit-learn (metrik evaluasi dan class weight)
- Google Colab (GPU)

---

## 📝 Catatan

- Project ini dibuat untuk keperluan tugas/proyek mata kuliah Kecerdasan Buatan.
- Model dilatih pada citra 48×48 grayscale sehingga performa pada foto di luar dataset dapat berbeda.
