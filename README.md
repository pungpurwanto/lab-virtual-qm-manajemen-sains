# Laboratorium Virtual & Dashboard Praktikum Quantitative Methods (QM)
### Mata Kuliah: Manajemen Sains — Program Studi Sistem Informasi (FTIKV ISTA)

Aplikasi web interaktif berbasis klien (*client-side web app*) yang dirancang sebagai sarana praktikum mandiri dan simulasi pengambilan keputusan kuantitatif bagi mahasiswa **Program Studi Sistem Informasi, Fakultas Teknologi Informasi dan Komunikasi Visual (FTIKV), Institut Sains dan Teknologi Al-Kamal (ISTA)**.

Seluruh komputasi matematis, visualisasi grafik interaktif, penyimpanan draf otomatis (*auto-save*), serta pembuatan laporan praktikum resmi berkop FTIKV ISTA berformat **PDF** berjalan langsung di browser tanpa memerlukan instalasi perangkat lunak desktop tambahan.

---

## Deskripsi Mata Kuliah

Mata kuliah **Manajemen Sains (Management Science / Quantitative Methods)** membekali mahasiswa dengan pendekatan analitis dan pemodelan matematis untuk memecahkan persoalan pengambilan keputusan bisnis dan operasional secara terukur dan optimal. Melalui laboratorium virtual ini, mahasiswa dapat menguji parameter studi kasus, memvalidasi perhitungan manual, serta mengamati sensitivitas hasil keputusan secara visual dan *real-time*.

---

## Daftar 6 Modul Praktikum QM

| No | Modul Praktikum | Fokus Topik & Metode | Keluaran Komputasi & Visualisasi |
| :--- | :--- | :--- | :--- |
| **1** | **Break-Even Point (BEP) & CVP** | Analisis Titik Impas & *Cost-Volume-Profit* | BEP Unit, BEP Rupiah, Margin Kontribusi, Volume Target Laba, serta grafik perpotongan *Total Revenue* (TR) dan *Total Cost* (TC). |
| **2** | **Linear Programming (LP)** | Optimasi Alokasi Sumber Daya (*Metode Grafik 2 Variabel*) | Evaluasi titik ekstrem daerah layak (*feasible region*), koordinat titik optimal, nilai $Z$ maksimum/minimum, serta grafik garis kendala. |
| **3** | **Transportation Problem** | Optimasi Biaya Distribusi (*NWC & Vogel's Approximation*) | Penyeimbangan *dummy* otomatis serta perbandingan alokasi dan total biaya minimum antara *Northwest Corner* dan *VAM*. |
| **4** | **Network Models (PERT/CPM)** | Manajemen Proyek & Penentuan Jalur Kritis | Waktu ekspektasi ($t_e$), varians, jadwal $ES, EF, LS, LF$, *Slack*, identifikasi **Jalur Kritis**, durasi proyek, dan Diagram Gantt. |
| **5** | **Inventory Control (EOQ & ROP)** | Pengendalian Persediaan Barang Optimal | Kuantitas pemesanan optimal ($Q^*$), *Reorder Point* (ROP), frekuensi pesan tahunan, rincian biaya persediaan, dan kurva *trade-off* biaya. |
| **6** | **Queuing Theory & Decision Analysis** | Sistem Antrean ($M/M/1$) & Keputusan Ketidakpastian | Tingkat utilisasi ($\rho$), rata-rata antrean ($L_q$), waktu tunggu ($W_q$), serta kriteria keputusan *Maximax, Maximin, Minimax Regret*, dan *EMV*. |

---

## Petunjuk Penggunaan bagi Mahasiswa

1. **Buka Tautan Praktikum:**
   Akses halaman aplikasi melalui browser (disarankan menggunakan **Google Chrome** atau **Microsoft Edge** versi terbaru) pada perangkat laptop, tablet, maupun ponsel.
2. **Pilih Modul Praktikum:**
   Klik salah satu dari 6 tab modul di bagian atas halaman sesuai topik pertemuan praktikum.
3. **Isi Parameter Studi Kasus:**
   - Masukkan data angka studi kasus ke dalam kolom input sesuai rumus yang tertera.
   - Untuk latihan awal, klik tombol **"Muat Contoh Kasus"** guna mengisi parameter standar secara otomatis, atau **"Kosongkan Form"** untuk memulai dari awal.
   - Seluruh angka yang diketik tersimpan otomatis di browser perangkat masing-masing (*Auto-Save Aktif*).
4. **Jalankan Komputasi:**
   Klik tombol **"Hitung & Analisis Hasil"** untuk memunculkan ringkasan hasil perhitungan, grafik analitik, serta uraian interpretasi manajerial.
5. **Unduh Laporan Praktikum (PDF):**
   - Lengkapi kolom **Identitas Praktikan** (*Nama Lengkap Mahasiswa, NPM, Kelas/Kelompok, Tanggal Praktikum,* dan *Dosen Pengampu*).
   - Klik tombol **"Download PDF"** untuk mengunduh laporan resmi berkop FTIKV ISTA dengan format penamaan file `Laporan_QM_[MODUL]_[NPM]_[NAMA].pdf`.
   - Unggah file `.pdf` hasil unduhan ke kantong tugas **LMS / e-Learning ISTA** sesuai jadwal pengumpulan.
6. **Gunakan Pusat Akses Cadangan (Jika Diperlukan):**
   Apabila unduhan otomatis tertahan oleh pengaturan browser, gunakan panel cadangan di bagian bawah modul untuk membuka PDF di tab baru, mencetak layar (`Ctrl+P` / `Cmd+P`), atau menyalin ringkasan laporan ke papan klip (*clipboard*).

---

## Teknologi yang Digunakan

- **HTML5 & JavaScript (ES6+)** — Mesin komputasi kuantitatif mandiri di sisi klien (*zero-backend*).
- **Tailwind CSS** — Tata letak antarmuka responsif dan bersih.
- **Chart.js** — Visualisasi grafik analitik dinamis untuk setiap modul.
- **html2pdf.js** — Konversi lembar laporan praktikum beserta grafik ke dokumen PDF A4.

---

## Identitas Akademik & Hak Cipta

- **Program Studi:** Sistem Informasi — Fakultas Teknologi Informasi dan Komunikasi Visual (FTIKV)
- **Institusi:** Institut Sains dan Teknologi Al-Kamal (ISTA), Jakarta
- **Dosen Pengampu:** Purwanto, S.Kom., M.Kom.

© 2026 Purwanto. All Rights Reserved. | Version 1.0
