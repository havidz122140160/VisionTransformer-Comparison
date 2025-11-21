# Vision Transformer Comparison: Perbandingan ViT dan Swin Transformer

**Tugas Eksplorasi Deep Learning (IF25-40401)** **Program Studi Teknik Informatika - Institut Teknologi Sumatera**

---

## 📌 Deskripsi Proyek
Repositori ini berisi implementasi dan analisis perbandingan antara dua arsitektur Vision Transformer modern, yaitu **Vision Transformer (ViT)** dan **Swin Transformer**, pada tugas klasifikasi citra menggunakan dataset **CIFAR-10**.

Proyek ini bertujuan untuk mengevaluasi performa kedua model berdasarkan:
1.  **Akurasi Klasifikasi**
2.  **Jumlah Parameter**
3.  **Waktu Inferensi (Kecepatan)**

Eksperimen dilakukan menggunakan teknik **Transfer Learning** dari bobot pre-trained ImageNet menggunakan library `timm`.

## 🛠️ Teknologi yang Digunakan
* **Python 3.x**
* **PyTorch** (Framework Deep Learning)
* **Timm** (PyTorch Image Models)
* **Torchvision** (Dataset & Transformasi)
* **Scikit-learn** (Evaluasi Metrik)
* **Matplotlib & Seaborn** (Visualisasi)
* **Google Colab** (Environment Training - GPU T4)

## ⚙️ Instalasi & Requirements
Untuk menjalankan kode ini di lingkungan lokal atau Colab, pastikan library berikut terinstall. Anda bisa menginstallnya menggunakan file `requirements.txt`.

```bash
pip install -r requirements.txt
```
## 🚀 Cara Menjalankan

1.  **Clone repositori ini:**
    ```bash
    git clone [https://github.com/havidz122140160/VisionTransformer-Comparison.git](https://github.com/havidz122140160/VisionTransformer-Comparison.git)
    ```
2.  Buka file notebook **`VisionTransformer_Comparison.ipynb`** di Google Colab atau Jupyter Notebook.
3.  Pastikan Runtime menggunakan **GPU**.
4.  Jalankan semua sel (**Run All**) secara berurutan.
    * [cite_start]Dataset CIFAR-10 akan di-download otomatis[cite: 1269].
    * Model akan di-download dan di-*finetune* selama 1 epoch (demo) atau lebih.
    * Hasil evaluasi dan grafik akan muncul di output cell.

## 📊 Hasil Eksperimen

Berikut adalah ringkasan hasil perbandingan pada dataset CIFAR-10 (pada GPU NVIDIA Tesla T4):

| Model | Parameter | Ukuran (MB) | Akurasi | Inferensi (ms/img) |
| :--- | :---: | :---: | :---: | :---: |
| **ViT Base Patch16** | 85.8 M | 346 MB | 96% | 12.23 ms |
| **Swin Base Patch4** | 86.7 M | 353 MB | 97% | 21.44 ms |

**Kesimpulan Singkat:**
* **Swin Transformer** sedikit lebih unggul dalam akurasi karena mekanisme *Shifted Window* yang menangkap fitur lokal dengan baik.
* **ViT** jauh lebih cepat dalam inferensi (~43% lebih cepat) karena arsitekturnya yang lebih sederhana (*pure Transformer*).

---

Teknik Informatika - ITERA
