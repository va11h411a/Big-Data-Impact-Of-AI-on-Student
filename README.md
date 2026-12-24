# Penggunaan AI generatif dan hasil belajar mahasiswa

Proyek akhir Big Data ini menggunakan **PySpark** untuk membandingkan perubahan GPA, retensi keterampilan, dan risiko burnout pada 50.000 rekaman mahasiswa.

[**Buka di Google Colab**](https://colab.research.google.com/github/va11h411a/Big-Data-Impact-Of-AI-on-Student/blob/main/Analisis_AI.ipynb) · [Lihat notebook dan grafik di GitHub](./Analisis_AI.ipynb) · [Dataset Kaggle](https://www.kaggle.com/datasets/laveshjadon/ai-impact-on-students)

## Cara menjalankan

1. Buka notebook di Google Colab dengan runtime Python dan koneksi internet. CPU sudah cukup.
2. Pilih **Runtime → Run all**. Sel pertama memasang PySpark 4.1.1, Pandas, dan Matplotlib. Instalasi awal dapat memakan waktu beberapa menit.
3. Ikuti hasil dari pemeriksaan data sampai bagian kesimpulan. Tabel dan grafik muncul langsung di notebook.

Notebook mengunduh ZIP publik dari Kaggle dan membaca CSV secara otomatis. Jika unduhan otomatis gagal, unduh dataset dari tautan di atas, ekstrak CSV, lalu unggah sebagai `ai_students.csv` ke folder kerja Colab dan jalankan ulang. Data hanya tersimpan di runtime.

Untuk Jupyter lokal, gunakan Python 3.10 atau lebih baru, JDK 17, dan arahkan `JAVA_HOME` ke folder JDK.

## Lima pertanyaan dan temuan

| Pertanyaan | Hasil dalam dataset |
|---|---|
| 1. Bidang studi mana yang paling lama menggunakan AI? | STEM memiliki rata-rata tertinggi, 10,49 jam per minggu. |
| 2. Bagaimana perubahan GPA berbeda menurut durasi AI? | Kelompok 5 hingga kurang dari 10 jam per minggu mencatat kenaikan rata-rata terbesar (+0,227 poin). |
| 3. Tujuan penggunaan mana yang memiliki kenaikan GPA terbesar? | Debugging (+0,249 poin), dibandingkan dengan meminta jawaban langsung (+0,133 poin). |
| 4. Bagaimana retensi berbeda menurut tingkat ketergantungan AI? | Rata-rata skor retensi sekitar 76 pada tingkat 1–4 dan turun hingga 63,55 pada tingkat 10. |
| 5. Bagaimana proporsi risiko burnout tinggi berbeda menurut durasi AI? | Proporsinya 10,46% pada kelompok kurang dari 5 jam dan 74,29% pada kelompok minimal 20 jam per minggu. |

## Cara membaca analisis

- **Data.** [Impact of Ai on Students](https://www.kaggle.com/datasets/laveshjadon/ai-impact-on-students) oleh Lavesh Jadon (CC0) memuat 16 kolom. Setiap baris mewakili satu ID mahasiswa. Arti semua kolom ada di bagian pertama notebook.
- **Kualitas data.** Spark memeriksa tipe, statistik deskriptif, nilai kosong, duplikat, keunikan ID, dan rentang nilai. Seluruh 50.000 baris lolos pemeriksaan.
- **Perhitungan.** Perubahan GPA dihitung per mahasiswa dengan mengurangi GPA akhir dengan GPA awal. Untuk pertanyaan 2 dan 5, satu agregasi menghasilkan rata-rata perubahan GPA dan komposisi risiko burnout per kelompok durasi.
- **Visualisasi.** PySpark memproses data di mode lokal. Hanya hasil agregasi yang dikonversi ke Pandas untuk ditampilkan sebagai tabel dan grafik Matplotlib.

Analisis ini bersifat deskriptif. Deskripsi sumber tidak merinci cara pengambilan sampel atau apakah data disimulasikan. Perbedaan antarkelompok tidak membuktikan sebab-akibat, menentukan durasi ideal penggunaan AI, atau memberi diagnosis burnout.
