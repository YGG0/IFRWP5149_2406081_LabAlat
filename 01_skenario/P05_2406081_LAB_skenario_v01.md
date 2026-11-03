
## 1. Acuan 17 hubungan diagram P04 (LAB)

| No | Sumber | Hubungan | Tujuan |
|---:|---|---|---|
| 1 | Peminjam | Association | LAB-UC01 Lihat Ketersediaan Peralatan |
| 2 | Peminjam | Association | LAB-UC03 Ajukan Peminjaman |
| 3 | Mahasiswa | Association (khusus) | LAB-UC05 Cetak Bukti Pengajuan |
| 4 | Mahasiswa | Generalization | Peminjam |
| 5 | Dosen | Generalization | Peminjam |
| 6 | Petugas Laboratorium | Association | LAB-UC02 Kelola Data Peralatan |
| 7 | Petugas Laboratorium | Association | LAB-UC06 Proses Keputusan Peminjaman |
| 8 | Petugas Laboratorium | Association | LAB-UC11 Catat Pengembalian Peralatan |
| 9 | Kepala Laboratorium | Association | LAB-UC07 Lihat Laporan Peminjaman |
| 10 | LAB-UC03 | «include» | LAB-UC04 Periksa Ketersediaan |
| 11 | LAB-UC05 | «extend» | LAB-UC03 Ajukan Peminjaman |
| 12 | LAB-UC08 | Generalization | LAB-UC02 |
| 13 | LAB-UC09 | Generalization | LAB-UC02 |
| 14 | LAB-UC10 | Generalization | LAB-UC02 |
| 15 | LAB-UC11 | «include» | LAB-UC12 Periksa Kondisi Peralatan |
| 16 | LAB-CO01 | Realization | LAB-UC03 |
| 17 | LAB-CO02 | Realization | LAB-UC11 |

## 2. Kolom penelusuran per tabel

| Tabel skenario | Relasi yang ditelusur (nomor pada bagian 1) | Hasil pencocokan |
|---|---|---|
| Tabel 5.3 LAB-UC01 | No 1 Peminjam–UC01; No 4 dan 5 Mahasiswa dan Dosen ke Peminjam | Cocok. Aktor Peminjam (berlaku untuk Mahasiswa dan Dosen) ditulis satu kali. Tidak ada include atau extend pada UC01. |
| Tabel 5.1 LAB-UC03 | No 2 Peminjam–UC03; No 10 include UC04; No 11 extend UC05; No 16 CO01; No 4 dan 5 | Cocok. Langkah 2 merujuk Tabel UC04 (include); langkah 11–12 merujuk Tabel UC05 dengan condition [mahasiswa memilih cetak] dan extension point Bukti pengajuan tersedia; LAB-CO01 hanya di keterangan. Catatan minor: langkah 4 dan 6 memuat dua tanggapan. |
| Tabel 5.4 LAB-UC04 | No 10 (UC04 sebagai use case yang disertakan) | ID dan nama cocok. UC04 tidak punya asosiasi aktor pada diagram, sehingga baris Aktor "Peminjam (berjalan di dalam UC03)" adalah penjelasan, bukan relasi diagram. Temuan T1. |
| Tabel 5.5 LAB-UC05 | No 3 Mahasiswa–UC05; No 11 extend ke UC03 | Cocok. Aktor Mahasiswa (khusus) sesuai asosiasi khusus; condition dan extension point sama dengan yang ditulis di Tabel 5.1. Tidak ada tabel Dosen karena Dosen tidak punya asosiasi ke UC05. |
| Tabel 5.6 LAB-UC02 | No 6 Petugas–UC02; No 12–14 generalization | Cocok. Memuat perilaku bersama dan menyebut tambah, ubah, hapus sebagai bentuk khusus. Catatan minor: langkah 8 memuat dua tanggapan. |
| Tabel 5.7 LAB-UC08 | No 12 UC08 ke UC02 | Cocok. Hanya perilaku pembeda (data baru tersimpan) dan merujuk Tabel UC02. Aktor diwarisi dari UC02. |
| Tabel 5.8 LAB-UC09 | No 13 UC09 ke UC02 | Cocok. Pembeda: data berubah; cabang data tidak ditemukan dari langkah 2. |
| Tabel 5.9 LAB-UC10 | No 14 UC10 ke UC02 | Cocok. Pembeda: data terhapus dengan syarat tidak sedang dipinjam dan tidak punya pengajuan aktif. Catatan minor: langkah 4 memuat dua tanggapan. |
| Tabel 5.10 LAB-UC06 | No 7 Petugas–UC06 | Cocok. UC06 berdiri sendiri, tanpa include, extend, atau generalization. Catatan minor T4. |
| Tabel 5.11 LAB-UC07 | No 9 Kepala Laboratorium–UC07 | Cocok. Satu-satunya use case Kepala Laboratorium; tabel berdiri sendiri tanpa relasi lain. |
| Tabel 5.12 LAB-UC11 | No 8 Petugas–UC11; No 15 include UC12; No 17 CO02 | Cocok untuk relasi: langkah 6 merujuk Tabel UC12 (include), LAB-CO02 hanya di keterangan. Temuan T2 pada penempatan kolom langkah 5. |
| Tabel 5.13 LAB-UC12 | No 15 (UC12 sebagai use case yang disertakan) | ID dan nama cocok. Temuan T3: baris Aktor dan langkah 3 memuat interaksi Petugas, padahal diagram tidak punya asosiasi aktor ke UC12 dan Deskripsi menyatakan tidak ada interaksi langsung dengan aktor. |

## 3. Temuan telaah

Temuan di bawah ini berasal dari pembacaan tabel jobsheet terhadap daftar hubungan P04 dan kaidah penulisan pada bab B.3. Temuan ini tidak mengubah tabel jobsheet; keputusan perbaikan diserahkan kepada pengampu atau dicatat di logbook.

- T1 (UC04, Tabel 5.4). Langkah 3 "Sistem menyatakan peralatan tersedia" jatuh pada kolom Kegiatan dan langkah 1 serta 4 adalah aksi "alur pengajuan", bukan aksi aktor. Ini bertentangan dengan butir pemisahan kolom. Wajar karena use case ini tidak punya interaksi aktor langsung, tetapi pemisahan kolom perlu dijelaskan atau langkah 3 dipindah ke kolom Respon sistem.
- T2 (UC11, Tabel 5.12). Langkah 5 "Sistem memeriksa status peminjaman harus Dipinjam" adalah aksi sistem, tetapi berada pada kolom Kegiatan (urutan 4, 5, 6 berturut-turut milik sistem). Langkah 8 juga memuat dua tanggapan (menyimpan tanggal kembali dan kondisi, mengubah status).
- T3 (UC12, Tabel 5.13). Baris Aktor menulis Petugas Laboratorium, dan langkah 3 "Petugas memilih nilai kondisi peralatan" adalah aksi aktor. Padahal Deskripsi menyatakan use case ini tidak mempunyai interaksi langsung dengan aktor, dan pada daftar 17 hubungan UC12 hanya muncul sebagai tujuan include dari UC11. Salah satunya perlu diselaraskan.
- T4 (UC06, Tabel 5.10). Cabang penolakan pada langkah 5 ditulis "cabang dari langkah 4", padahal keputusan menolak diambil pada langkah 3 (petugas menetapkan keputusan), sedangkan langkah 4 adalah respon persetujuan.
- T5 (umum). Beberapa langkah respon memuat dua tanggapan sekaligus (UC03 langkah 4 dan 6, UC02 langkah 8, UC10 langkah 4, UC11 langkah 8). Ini melanggar kaidah "satu langkah satu aksi" secara ketat, tetapi sudah menjadi gaya contoh pada Tabel 5.1.
- T6 (jobsheet). Bagian B.6 butir d merujuk "Tabel 5.0", sedangkan tabel pemetaan relasi pada bab B.4 bernomor "Tabel 5". Hanya soal penomoran, tidak memengaruhi isi.
- T7 (berkas). Teks jobsheet menyebut SIA `.drawio` di `01_skenario` dan melarang tabel di berkas drawio, sedangkan bagan struktur folder menaruh SIA `.md` di `01_skenario` dan SIA `.drawio` di `04_model_analisis/P05/SIA`. Pengumpulan mengikuti bagan folder: `.md` di `01_skenario`, `.drawio` di `P05/SIA`.

## 4. Ringkasan

12 tabel skenario ditelaah. Seluruh 12 tabel cocok terhadap daftar 17 hubungan pada aspek aktor, ID, nama, include, extend, generalization, dan realization. Penyimpangan yang ditemukan terbatas pada pemisahan kolom (UC04, UC11, UC12), kesesuaian aktor UC12, dan satu aksi per langkah (T5).
