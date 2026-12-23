# Penggunaan AI generatif dan hasil belajar mahasiswa

Bagaimana perubahan IPK dan retensi keterampilan mahasiswa yang menggunakan AI untuk memecahkan masalah teknis dibandingkan dengan mahasiswa yang meminta jawaban langsung? Proyek akhir Big Data Analytics ini menggunakan Apache Spark melalui PySpark untuk menjawab pertanyaan tersebut bersama sebelas pertanyaan terkait.

[Buka notebook di Google Colab](https://colab.research.google.com/github/va11h411a/Big-Data-Impact-Of-AI-on-Student/blob/main/Analisis_AI.ipynb) · [Lihat notebook di GitHub](Analisis_AI.ipynb) · [Unduh rancangan analisis](Rancangan_Analisis.docx)

[Baca hasil eksekusi Colab dengan 14 grafik](Hasil_Analisis_AI.ipynb)

Uji Colab dengan PySpark 4.1.1 pada dataset versi 1 mempertahankan seluruh 50.000 baris. Pemeriksaan tidak menemukan duplikat identik, nilai kosong, atau nilai di luar rentang yang diuji. Tahap ekspor Drive dijalankan terpisah dari analisis.

## Menjalankan analisis

1. Buka notebook di Colab dengan runtime CPU baru. Jika ingin mengedit, simpan salinan ke Drive terlebih dahulu.
2. Jalankan bagian 1 sampai 8 secara berurutan. KaggleHub mengunduh CSV terbaru secara otomatis. Jika Kaggle meminta autentikasi, gunakan akun Kaggle melalui mekanisme login KaggleHub tanpa menulis token di notebook.
3. Baca audit kualitas data sebelum menafsirkan hasil. Bandingkan jumlah observasi tiap kelompok dan periksa satuan pada grafik.
4. Untuk menyimpan hasil, jalankan bagian 9 dan izinkan akses dengan akun Google yang dapat menambahkan file ke folder proyek. Untuk penyimpanan pribadi, ganti nilai `folder_id` dengan ID folder milik sendiri. Analisis tetap dapat dijalankan tanpa tahap ekspor.

Setiap ekspor membuat subfolder bertanggal UTC. Isinya mencakup CSV sumber, 14 tabel CSV, 14 grafik PNG, catatan audit dan ringkasan temuan. Nomor 01 sampai 12 mengikuti urutan pertanyaan. Grafik 13 dan 14 melengkapi pertanyaan 8 dan 12 dengan skor retensi. Perubahan notebook di Drive tidak otomatis memperbarui GitHub.

## Dataset dan metode

[Impact of AI on Students](https://www.kaggle.com/datasets/laveshjadon/ai-impact-on-students) karya Lavesh Jadon berlisensi CC0. Versi acuan berisi 50.000 catatan sintetis dengan 16 kolom. Satu baris mewakili satu mahasiswa. Nilai SHA256 pada audit mengidentifikasi berkas yang digunakan jika versi Kaggle berubah.

Spark memeriksa skema, distribusi, nilai kosong, duplikasi dan rentang nilai. Selanjutnya Spark menghitung perubahan IPK akhir terhadap IPK awal, kelompok durasi mingguan dan proporsi risiko kelelahan tinggi. Analisis berlangsung dalam mode lokal pada satu mesin. Pandas dan Matplotlib hanya menerima hasil agregasi untuk penyajian.

| Pertanyaan | Fokus | Ukuran utama |
|---|---|---|
| 1 sampai 3 | Pola penggunaan | Durasi, bidang studi, proporsi tujuan penggunaan |
| 4 sampai 6 | Performa akademik | Perubahan IPK menurut durasi, kemampuan menyusun instruksi dan langganan |
| 7 sampai 9 | Ketergantungan dan cara belajar | Retensi, perubahan IPK dan korelasi waktu belajar |
| 10 dan 11 | Kondisi psikologis | Kecemasan saat ujian dan persentase risiko kelelahan tinggi |
| 12 | Kebijakan kampus | Perubahan IPK dan retensi menurut kebijakan |

## Temuan pada versi acuan

| Tujuan penggunaan | Mahasiswa | Rata-rata perubahan IPK | Rata-rata retensi |
|---|---:|---:|---:|
| Pemecahan masalah teknis | 12.295 | 0,249 | 78,07 |
| Permintaan jawaban langsung | 6.340 | 0,133 | 73,72 |

Selisih berdasarkan nilai sebelum pembulatan mencapai 0,116 poin IPK dan 4,35 poin retensi. Tujuan penggunaan tidak menunjukkan seberapa berpengalaman seseorang. Perbandingan deskriptif ini tidak membuktikan bahwa cara menggunakan AI menyebabkan perbedaan hasil belajar.

Dosen dapat menguji pertanyaan lanjutan melalui tugas pemrograman. Setelah mendapat bantuan AI, apakah mahasiswa dapat menjelaskan perbaikan kode dan mengerjakan soal sejenis secara mandiri?

