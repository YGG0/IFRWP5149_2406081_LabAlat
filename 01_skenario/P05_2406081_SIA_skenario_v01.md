# P05 – Skenario Use Case: Tugas SIA (Layanan Hasil Studi)

- NIM: 2406081
- Nama: Rezha Achmad Muharam
- Kasus: Sistem Informasi Akademik (lanjutan Pertemuan 4)
- Berkas: `01_skenario/P05_2406081_SIA_skenario_v01.md` (v01); salinan tersunting: `04_model_analisis/P05/SIA/P05_2406081_SIA_skenario_v01.drawio`
- Acuan: diagram SIA Pertemuan 4 (tidak diubah); kebutuhan SIA-R07 sampai SIA-R12

## Indeks

| ID | Nama use case | Aktor | Catatan pemetaan |
|---|---|---|---|
| SIA-UC07 | Lihat Kalender Akademik | Civitas Akademika (berlaku untuk Mahasiswa dan Dosen) | Satu tabel atas nama Civitas Akademika; berlaku untuk Mahasiswa dan Dosen |
| SIA-UC08 | Input Nilai Mata Kuliah | Dosen | Prasyarat dosen pengampu; nilai di luar rentang ditolak; SIA-CO01 |
| SIA-UC09 | Lihat KHS | Mahasiswa | Hanya nilai terpublikasi; SIA-CO02 |
| SIA-UC10 | Kelola Data Mahasiswa | Admin Akademik | Skenario umum; dirujuk UC11, UC12, UC13 |
| SIA-UC11 | Tambah Data Mahasiswa | Admin Akademik | Khusus dari UC10; data mahasiswa baru tersimpan |
| SIA-UC12 | Ubah Data Mahasiswa | Admin Akademik | Khusus dari UC10; data mahasiswa berubah |
| SIA-UC13 | Hapus Data Mahasiswa | Admin Akademik | Khusus dari UC10; data terhapus; syarat tidak ada data akademik aktif |

## Tabel 5.15 Skenario Use Case SIA-UC07 Lihat Kalender Akademik

| Field | Isi |
|---|---|
| Nama use case | SIA-UC07 Lihat Kalender Akademik |
| Aktor | Civitas Akademika (berlaku untuk Mahasiswa dan Dosen) |
| Tujuan | Civitas Akademika dapat mengetahui kegiatan akademik beserta tanggalnya |
| Deskripsi | Civitas Akademika membuka fungsi kalender akademik, memilih tahun akademik dan semester, lalu melihat kegiatan akademik pada semester tersebut |

| Kegiatan | Respon sistem |
|---|---|
| **Skenario Normal** | |
| 1. Civitas Akademika membuka fungsi Lihat Kalender Akademik |  |
|  | 2. Sistem menampilkan daftar tahun akademik dan semester |
| 3. Civitas Akademika memilih tahun akademik dan semester |  |
|  | 4. Sistem menampilkan kalender akademik berisi nama kegiatan, tanggal mulai, dan tanggal selesai |
| **Skenario Alternative** | |
| 5. Kalender akademik untuk semester yang dipilih belum tersedia (cabang dari langkah 4) |  |
|  | 6. Sistem menampilkan pesan kalender akademik belum tersedia untuk semester tersebut |

**Skenario Akhir:** Use case selesai jika kalender akademik semester yang dipilih ditampilkan; jika kalender belum tersedia, use case selesai dengan pesan tersebut dan tidak ada data yang berubah.

Keterangan: ditulis satu kali atas nama Civitas Akademika karena Mahasiswa dan Dosen mewarisi use case ini melalui generalization aktor; tidak ada perbedaan perilaku antara Mahasiswa dan Dosen sehingga tidak dibuat tabel terpisah.

## Tabel 5.16 Skenario Use Case SIA-UC08 Input Nilai Mata Kuliah

| Field | Isi |
|---|---|
| Nama use case | SIA-UC08 Input Nilai Mata Kuliah |
| Aktor | Dosen |
| Tujuan | Nilai mata kuliah yang diampu tersimpan dengan status belum dipublikasikan |
| Deskripsi | Dosen pengampu memilih mata kuliah, mengisi nilai tiap mahasiswa, dan menyimpan nilai. Prasyarat: dosen terautentikasi, dosen adalah pengampu mata kuliah yang dipilih, dan masa perkuliahan telah berakhir |

| Kegiatan | Respon sistem |
|---|---|
| **Skenario Normal** | |
| 1. Dosen memilih mata kuliah yang diampu |  |
|  | 2. Sistem memeriksa bahwa dosen adalah pengampu mata kuliah yang dipilih |
|  | 3. Sistem menampilkan daftar mahasiswa mata kuliah tersebut |
| 4. Dosen mengisi nilai tiap mahasiswa |  |
|  | 5. Sistem menampung isian nilai |
|  | 6. Sistem memeriksa setiap nilai berada dalam rentang yang sah |
| 7. Dosen menyimpan nilai |  |
|  | 8. Sistem menyimpan nilai dengan status belum dipublikasikan |
| 9. Dosen melihat konfirmasi |  |
|  | 10. Sistem menampilkan ringkasan nilai yang tersimpan |
| **Skenario Alternative** | |
| 11. Dosen bukan pengampu mata kuliah yang dipilih (cabang dari langkah 2) |  |
|  | 12. Sistem menolak akses input nilai dan menampilkan pesan bahwa dosen bukan pengampu |
| 13. Nilai berada di luar rentang yang sah (cabang dari langkah 6) |  |
|  | 14. Sistem menolak nilai tersebut dan menandai isian yang salah |
|  | 15. Sistem meminta dosen mengoreksi nilai sebelum penyimpanan |

**Skenario Akhir:** Use case selesai jika nilai tersimpan dengan status belum dipublikasikan sehingga belum tampil pada KHS; jika dosen bukan pengampu atau nilai di luar rentang yang sah, tidak ada nilai baru yang tersimpan dan nilai yang sudah ada tidak berubah.

Keterangan: use case ini direalisasikan oleh collaboration SIA-CO01 Input Nilai Mata Kuliah. Collaboration tersebut tidak mempunyai langkah kegiatan pada tabel ini.

## Tabel 5.17 Skenario Use Case SIA-UC09 Lihat KHS

| Field | Isi |
|---|---|
| Nama use case | SIA-UC09 Lihat KHS |
| Aktor | Mahasiswa |
| Tujuan | Mahasiswa dapat melihat hasil studi per semester |
| Deskripsi | Mahasiswa membuka fungsi KHS, memilih semester, dan melihat KHS yang hanya memuat nilai yang sudah dipublikasikan. Prasyarat: mahasiswa terautentikasi |

| Kegiatan | Respon sistem |
|---|---|
| **Skenario Normal** | |
| 1. Mahasiswa membuka fungsi Lihat KHS |  |
|  | 2. Sistem menampilkan daftar semester |
| 3. Mahasiswa memilih semester |  |
|  | 4. Sistem memeriksa status publikasi nilai pada semester yang dipilih |
|  | 5. Sistem menampilkan KHS semester tersebut berisi mata kuliah dan nilai yang sudah dipublikasikan |
| **Skenario Alternative** | |
| 6. Nilai pada semester yang dipilih belum dipublikasikan (cabang dari langkah 4) |  |
|  | 7. Sistem tidak menampilkan nilai tersebut dan menampilkan pesan nilai belum dipublikasikan |

**Skenario Akhir:** Use case selesai jika KHS semester terpilih ditampilkan dengan nilai yang sudah dipublikasikan; jika nilai belum dipublikasikan, nilai tersebut tidak ditampilkan dan tidak ada data yang berubah.

Keterangan: use case ini direalisasikan oleh collaboration SIA-CO02 Lihat KHS. Collaboration tersebut tidak mempunyai langkah kegiatan pada tabel ini. Aturan: KHS hanya menampilkan nilai yang sudah dipublikasikan.

## Tabel 5.18 Skenario Use Case SIA-UC10 Kelola Data Mahasiswa

| Field | Isi |
|---|---|
| Nama use case | SIA-UC10 Kelola Data Mahasiswa |
| Aktor | Admin Akademik |
| Tujuan | Data mahasiswa terkelola melalui satu fungsi pengelolaan bersama |
| Deskripsi | Admin Akademik membuka fungsi pengelolaan data mahasiswa, memilih bentuk pengelolaan, dan menyimpan perubahan. Bentuk tambah, ubah, dan hapus dijabarkan pada tabel khususnya masing-masing |

| Kegiatan | Respon sistem |
|---|---|
| **Skenario Normal** | |
| 1. Admin Akademik membuka fungsi Kelola Data Mahasiswa |  |
|  | 2. Sistem menampilkan daftar data mahasiswa |
| 3. Admin Akademik memilih bentuk pengelolaan, yaitu tambah, ubah, atau hapus |  |
|  | 4. Sistem menampilkan formulir sesuai bentuk pengelolaan yang dipilih |
| 5. Admin Akademik mengisi atau mengonfirmasi data mahasiswa |  |
|  | 6. Sistem memeriksa kelengkapan dan keabsahan data |
| 7. Admin Akademik menyimpan perubahan |  |
|  | 8. Sistem menyimpan perubahan dan menampilkan konfirmasi |
| **Skenario Alternative** | |
| 9. Data tidak lengkap atau tidak sah (cabang dari langkah 6) |  |
|  | 10. Sistem menolak penyimpanan dan menampilkan pesan kesalahan data |

**Skenario Akhir:** Use case selesai jika perubahan data mahasiswa tersimpan; jika data tidak lengkap atau tidak sah, perubahan tidak tersimpan.

Keterangan: use case umum bagi SIA-UC11 Tambah Data Mahasiswa, SIA-UC12 Ubah Data Mahasiswa, dan SIA-UC13 Hapus Data Mahasiswa (generalization use case). Tabel ini memuat langkah bersama yang dirujuk ketiga tabel khusus.

## Tabel 5.19 Skenario Use Case SIA-UC11 Tambah Data Mahasiswa

| Field | Isi |
|---|---|
| Nama use case | SIA-UC11 Tambah Data Mahasiswa |
| Aktor | Admin Akademik |
| Tujuan | Data mahasiswa baru tersimpan sebagai bentuk khusus dari pengelolaan data mahasiswa |
| Deskripsi | Admin Akademik mengisi data mahasiswa baru dan menyimpannya; langkah bersama mengikuti Tabel skenario SIA-UC10 |

| Kegiatan | Respon sistem |
|---|---|
| **Skenario Normal** | |
| 1. Admin Akademik membuka fungsi Tambah Data Mahasiswa |  |
|  | 2. Sistem menampilkan formulir data mahasiswa baru |
| 3. Admin Akademik mengisi data mahasiswa baru |  |
|  | 4. Sistem memeriksa kelengkapan data |
| 5. Admin Akademik menyimpan data |  |
|  | 6. Sistem menyimpan data mahasiswa baru dan menampilkan konfirmasi |
| **Skenario Alternative** | |
| 7. Data mahasiswa baru tidak lengkap (cabang dari langkah 4) |  |
|  | 8. Sistem menolak penyimpanan dan meminta Admin Akademik melengkapi data |

**Skenario Akhir:** Use case selesai jika data mahasiswa baru tersimpan; jika data tidak lengkap, data tidak tersimpan.

Keterangan: use case khusus dari SIA-UC10 Kelola Data Mahasiswa. Perilaku pembeda: data mahasiswa baru tersimpan. Langkah bersama mengikuti Tabel skenario SIA-UC10.

## Tabel 5.20 Skenario Use Case SIA-UC12 Ubah Data Mahasiswa

| Field | Isi |
|---|---|
| Nama use case | SIA-UC12 Ubah Data Mahasiswa |
| Aktor | Admin Akademik |
| Tujuan | Data mahasiswa berubah sebagai bentuk khusus dari pengelolaan data mahasiswa |
| Deskripsi | Admin Akademik memilih data mahasiswa, mengubah datanya, dan menyimpan perubahan; langkah bersama mengikuti Tabel skenario SIA-UC10 |

| Kegiatan | Respon sistem |
|---|---|
| **Skenario Normal** | |
| 1. Admin Akademik memilih data mahasiswa yang akan diubah |  |
|  | 2. Sistem menampilkan data mahasiswa saat ini |
| 3. Admin Akademik mengubah data mahasiswa |  |
|  | 4. Sistem memeriksa perubahan data |
| 5. Admin Akademik menyimpan perubahan |  |
|  | 6. Sistem menyimpan data mahasiswa yang diubah dan menampilkan konfirmasi |
| **Skenario Alternative** | |
| 7. Data mahasiswa tidak ditemukan (cabang dari langkah 2) |  |
|  | 8. Sistem menampilkan pesan data mahasiswa tidak ditemukan |

**Skenario Akhir:** Use case selesai jika perubahan data mahasiswa tersimpan; jika data tidak ditemukan, perubahan tidak tersimpan.

Keterangan: use case khusus dari SIA-UC10 Kelola Data Mahasiswa. Perilaku pembeda: data mahasiswa berubah. Langkah bersama mengikuti Tabel skenario SIA-UC10.

## Tabel 5.21 Skenario Use Case SIA-UC13 Hapus Data Mahasiswa

| Field | Isi |
|---|---|
| Nama use case | SIA-UC13 Hapus Data Mahasiswa |
| Aktor | Admin Akademik |
| Tujuan | Data mahasiswa terhapus sebagai bentuk khusus dari pengelolaan data mahasiswa |
| Deskripsi | Admin Akademik memilih data mahasiswa, mengonfirmasi penghapusan, dan sistem menghapus data tersebut; langkah bersama mengikuti Tabel skenario SIA-UC10 |

| Kegiatan | Respon sistem |
|---|---|
| **Skenario Normal** | |
| 1. Admin Akademik memilih data mahasiswa yang akan dihapus |  |
|  | 2. Sistem memeriksa bahwa mahasiswa tidak memiliki data akademik aktif |
| 3. Admin Akademik mengonfirmasi penghapusan |  |
|  | 4. Sistem menghapus data mahasiswa dan menampilkan konfirmasi penghapusan |
| **Skenario Alternative** | |
| 5. Mahasiswa memiliki data akademik aktif (cabang dari langkah 2) |  |
|  | 6. Sistem menolak penghapusan dan menampilkan pesan mahasiswa masih memiliki data akademik aktif |

**Skenario Akhir:** Use case selesai jika data mahasiswa terhapus; jika mahasiswa memiliki data akademik aktif, data tidak terhapus.

Keterangan: use case khusus dari SIA-UC10 Kelola Data Mahasiswa. Perilaku pembeda: data mahasiswa terhapus, dengan syarat tidak ada data akademik aktif. Langkah bersama mengikuti Tabel skenario SIA-UC10.

## Pemeriksaan checklist C.4

- Semua field terisi pada 7 tabel; setiap tabel punya Skenario Alternative dan Skenario Akhir.
- Penomoran berlanjut dari Skenario Normal ke Skenario Alternative tanpa pengulangan.
- Kolom Kegiatan hanya aksi aktor; kolom Respon sistem hanya tanggapan sistem.
- Generalization aktor: UC07 satu tabel atas nama Civitas Akademika.
- Generalization use case: UC10 umum; UC11, UC12, UC13 hanya perilaku pembeda dan merujuk Tabel SIA-UC10.
- Collaboration: SIA-CO01 di keterangan UC08 dan SIA-CO02 di keterangan UC09, tanpa langkah sendiri.
- Tidak ada use case, aktor, atau kebutuhan baru; diagram SIA P04 tidak diubah.
