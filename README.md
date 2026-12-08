# Klasifikasi Gambar Cats vs Dogs dengan TensorFlow

Latihan membangun model klasifikasi gambar (computer vision) menggunakan TensorFlow dan Keras, mengikuti alur tutorial Image Classification dari TensorFlow dengan dataset diganti menjadi Cats and Dogs.

## Dataset

Dataset terdiri dari dua kelas, yaitu cat dan dog, dengan pembagian sebagai berikut.

| Split | Cat | Dog | Total |
|-------|-----|-----|-------|
| Train | 95  | 180 | 275   |
| Val   | 24  | 46  | 70    |

Catatan: jumlah gambar dog hampir dua kali jumlah gambar cat, jadi evaluasi tidak hanya memakai akurasi, tetapi juga precision, recall, dan confusion matrix.

Struktur folder:

```
dataset/
  train/
    cat/
    dog/
  val/
    cat/
    dog/
```

File dataset (archive.zip) tidak disertakan di repository ini. Taruh file tersebut di Colab saat menjalankan notebook.

## Isi Repository

- Klasifikasi_Gambar_Cats_vs_Dogs_TensorFlow.ipynb : notebook utama (Google Colab)

## Tahapan di Notebook

1. Import library dan persiapan dataset
2. Memuat data dengan image_dataset_from_directory (ukuran gambar 180x180, batch 32)
3. Visualisasi contoh data
4. Optimasi pipeline data dengan cache dan prefetch
5. Membuat model CNN (3 blok Conv2D + MaxPooling2D, Flatten, Dense) dan training 10 epoch
6. Analisis grafik akurasi dan loss untuk melihat overfitting
7. Data augmentation (RandomFlip, RandomRotation, RandomZoom) dan Dropout
8. Training ulang 15 epoch
9. Evaluasi dengan classification report dan confusion matrix
10. Prediksi gambar baru dan penyimpanan model (.keras)

## Cara Menjalankan

1. Buka notebook di Google Colab (klik ikon Open in Colab di GitHub, atau lewat menu File, Open notebook, tab GitHub).
2. Jalankan sel dari atas ke bawah.
3. Saat diminta, upload file archive.zip.
4. Tunggu training selesai, lalu lihat grafik dan hasil evaluasi.

## Hasil

Isi bagian ini setelah notebook dijalankan.

- Akurasi training akhir: ...
- Akurasi validasi akhir: ...
- Catatan overfitting sebelum dan sesudah augmentation: ...

## Teknologi

- Python 3
- TensorFlow dan Keras
- NumPy, Matplotlib, scikit-learn, seaborn
- Google Colab
