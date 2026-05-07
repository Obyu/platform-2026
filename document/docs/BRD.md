# Business Requirements Document (BRD)
## Sistem Informasi Akademik Berbasis Web untuk Sekolah

---

**Dokumen:** BRD-SIA-001  
**Versi:** 1.0  
**Tanggal:** 2025  
**Status:** Draft  
**Disusun Oleh:** [Nama Peneliti]  
**Disetujui Oleh:** [Nama Pembimbing / Institusi]

---

## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
2. [Latar Belakang Bisnis](#2-latar-belakang-bisnis)
3. [Tujuan Bisnis](#3-tujuan-bisnis)
4. [Ruang Lingkup](#4-ruang-lingkup)
5. [Pemangku Kepentingan (Stakeholder)](#5-pemangku-kepentingan-stakeholder)
6. [Kebutuhan Bisnis](#6-kebutuhan-bisnis)
7. [Batasan dan Asumsi](#7-batasan-dan-asumsi)
8. [Risiko Bisnis](#8-risiko-bisnis)
9. [Kriteria Keberhasilan](#9-kriteria-keberhasilan)
10. [Glosarium](#10-glosarium)

---

## 1. Pendahuluan

### 1.1 Tujuan Dokumen

Dokumen Business Requirements Document (BRD) ini disusun untuk mendefinisikan kebutuhan bisnis dari pengembangan Sistem Informasi Akademik (SIA) berbasis web yang akan diimplementasikan di institusi pendidikan formal (TK, SD, SMP, SMA). Dokumen ini menjadi acuan bagi seluruh pemangku kepentingan sebelum proses perancangan teknis dilakukan.

### 1.2 Audiens Dokumen

- Peneliti / Developer
- Pembimbing Penelitian / Akademik
- Kepala Sekolah / Manajemen Sekolah
- Staf Administrasi Akademik
- Guru dan Wali Kelas

### 1.3 Referensi

- Framework PICOS: Population, Intervention, Comparison, Outcome, Setting
- Standar Kurikulum Merdeka dan K-13 Kemendikbudristek
- Peraturan Menteri Pendidikan dan Kebudayaan terkait Administrasi Sekolah

---

## 2. Latar Belakang Bisnis

### 2.1 Kondisi Saat Ini

Sebagian besar sekolah di Indonesia, terutama pada jenjang TK, SD, SMP, dan SMA, masih mengelola administrasi akademik secara manual atau semi-digital menggunakan aplikasi spreadsheet (Microsoft Excel/Google Sheets) yang tidak terintegrasi. Kondisi ini mengakibatkan:

- **Duplikasi data** antara bagian tata usaha, guru, dan kepala sekolah.
- **Keterlambatan pelaporan** nilai dan kehadiran kepada orang tua.
- **Kesulitan akses informasi** bagi orang tua yang ingin memantau perkembangan anak secara real-time.
- **Beban kerja administratif tinggi** bagi guru karena pengelolaan nilai dan presensi dilakukan secara terpisah dari sistem utama.
- **Ketidakseragaman format data** antar kelas dan antar tahun ajaran.

### 2.2 Permasalahan Utama

| No | Permasalahan | Dampak |
|----|-------------|--------|
| 1 | Tidak ada sistem terpusat untuk data akademik | Data terfragmentasi, sulit diaudit |
| 2 | Laporan nilai masih manual ke orang tua | Informasi tidak real-time, potensi ketidakakuratan |
| 3 | Jadwal pelajaran tidak dapat diakses digital oleh siswa | Konfusi jadwal, keterlambatan informasi perubahan |
| 4 | Presensi dicatat manual per guru | Rekap kehadiran memakan waktu lama |
| 5 | Tidak ada kanal komunikasi resmi antara sekolah dan orang tua | Informasi kegiatan sekolah tersebar tidak merata |

### 2.3 Peluang

- Penetrasi smartphone yang tinggi di kalangan guru, orang tua, dan siswa SMP/SMA memungkinkan adopsi sistem berbasis web yang responsif.
- Regulasi pemerintah mendorong digitalisasi administrasi sekolah.
- Kebutuhan laporan akademik yang lebih cepat dan akurat untuk keperluan akreditasi sekolah.

---

## 3. Tujuan Bisnis

| Kode | Tujuan Bisnis | Indikator Keberhasilan |
|------|--------------|------------------------|
| TB-01 | Meningkatkan efisiensi pengelolaan data akademik sekolah | Waktu pengolahan data berkurang minimal 50% dibanding proses manual |
| TB-02 | Menyediakan akses informasi akademik yang real-time bagi semua pemangku kepentingan | Orang tua dan siswa dapat mengakses nilai/presensi dalam 24 jam setelah input |
| TB-03 | Mengurangi kesalahan data akibat proses manual | Tingkat akurasi data akademik ≥ 95% |
| TB-04 | Mendukung pengambilan keputusan berbasis data oleh kepala sekolah | Tersedia laporan analitik akademik yang dapat diekspor |
| TB-05 | Meningkatkan kepuasan dan kepercayaan orang tua terhadap transparansi sekolah | Skor kepuasan orang tua ≥ 75% (berdasarkan survei pasca implementasi) |

---

## 4. Ruang Lingkup

### 4.1 Dalam Lingkup (In Scope)

- Pengembangan aplikasi web yang dapat diakses melalui browser desktop dan mobile (responsive).
- Manajemen data pengguna: Admin Akademik, Guru, Siswa, dan Orang Tua.
- Modul manajemen kurikulum dan tahun ajaran.
- Modul jadwal pelajaran.
- Modul pengelolaan nilai dan rapor digital.
- Modul presensi siswa.
- Modul unggah dan unduh materi pembelajaran.
- Sistem notifikasi dasar (in-app dan/atau email).
- Dukungan multi-jenjang: TK, SD, SMP, SMA.
- Pengujian usability menggunakan System Usability Scale (SUS).

### 4.2 Di Luar Lingkup (Out of Scope)

- Integrasi dengan sistem keuangan / pembayaran SPP.
- Aplikasi mobile native (Android/iOS).
- Integrasi dengan platform pihak ketiga (Google Classroom, Dapodik, dsb.) pada fase awal.
- Fitur video conference atau e-learning interaktif.
- Pemeliharaan sistem jangka panjang pasca penelitian.

---

## 5. Pemangku Kepentingan (Stakeholder)

| Pemangku Kepentingan | Peran dalam Sistem | Kepentingan Utama |
|---------------------|-------------------|-------------------|
| **Kepala Sekolah** | Sponsor / Penerima Manfaat | Transparansi data, laporan kinerja akademik |
| **Admin Akademik (TU)** | Pengguna Utama (Admin) | Kemudahan input dan kelola data master |
| **Guru / Wali Kelas** | Pengguna Utama | Input nilai, presensi, komunikasi jadwal |
| **Siswa** | Pengguna Akhir | Akses jadwal, nilai, dan materi |
| **Orang Tua / Wali** | Pengguna Akhir (Monitoring) | Pemantauan perkembangan akademik anak |
| **Peneliti / Developer** | Pembangun Sistem | Keberhasilan implementasi dan pengujian |
| **Pembimbing Penelitian** | Pengawas Akademik | Validitas metodologi dan hasil penelitian |

---

## 6. Kebutuhan Bisnis

### 6.1 Kebutuhan Fungsional Bisnis

#### BF-01: Manajemen Data Akademik Terpusat
Sekolah membutuhkan satu sistem tunggal yang menjadi sumber kebenaran (single source of truth) untuk seluruh data akademik: data siswa, guru, kelas, kurikulum, nilai, dan kehadiran.

#### BF-02: Hak Akses Bertingkat (Role-Based Access)
Setiap jenis pengguna harus memiliki hak akses yang sesuai dengan perannya agar keamanan dan integritas data terjaga.

| Peran | Hak Akses Utama |
|-------|-----------------|
| Admin Akademik | CRUD seluruh data master, kelola pengguna, cetak laporan |
| Guru | Input nilai & presensi, unggah materi, lihat jadwal |
| Siswa | Lihat nilai, jadwal, unduh materi, pantau kehadiran |
| Orang Tua | Lihat perkembangan akademik anak, terima notifikasi |

#### BF-03: Pelaporan Akademik
Sistem harus mampu menghasilkan laporan nilai per siswa, rekap presensi, dan rangkuman kinerja kelas yang dapat dicetak atau diekspor.

#### BF-04: Notifikasi Informasi Penting
Orang tua dan siswa harus mendapatkan notifikasi terkait nilai baru, presensi, dan pengumuman sekolah tanpa harus mengunjungi sekolah secara langsung.

#### BF-05: Adaptabilitas Multi-Jenjang
Sistem harus dapat dikonfigurasi untuk mendukung struktur kurikulum yang berbeda antara TK, SD, SMP, dan SMA tanpa perubahan kode yang signifikan.

### 6.2 Kebutuhan Non-Fungsional Bisnis

| Kode | Kebutuhan | Target |
|------|-----------|--------|
| BNF-01 | Kemudahan penggunaan (Usability) | Skor SUS ≥ 70 (Acceptable) |
| BNF-02 | Ketersediaan sistem | Uptime ≥ 95% selama jam operasional sekolah |
| BNF-03 | Keamanan data | Login terautentikasi, data sensitif terenkripsi |
| BNF-04 | Performa | Halaman utama dimuat dalam < 3 detik pada koneksi 4G |
| BNF-05 | Kompatibilitas | Berjalan optimal di Chrome, Firefox, dan Safari versi terbaru |

---

## 7. Batasan dan Asumsi

### 7.1 Batasan

- Sistem dikembangkan dalam batas waktu penelitian skripsi (1 semester).
- Implementasi awal bersifat prototipe untuk keperluan pengujian dan evaluasi.
- Infrastruktur server disesuaikan dengan ketersediaan anggaran penelitian (dapat menggunakan shared hosting atau VPS entry-level).
- Bahasa antarmuka sistem adalah Bahasa Indonesia.

### 7.2 Asumsi

- Sekolah target telah memiliki akses internet yang memadai.
- Pengguna (guru, admin) memiliki kemampuan dasar penggunaan komputer dan smartphone.
- Data awal (data siswa, guru, kurikulum) akan diinput secara manual oleh admin saat pertama kali menggunakan sistem.
- Proses pengujian dilakukan dengan pengguna nyata dari sekolah mitra penelitian.

---

## 8. Risiko Bisnis

| Kode | Risiko | Tingkat | Mitigasi |
|------|--------|---------|----------|
| RB-01 | Resistensi pengguna terhadap adopsi sistem baru | Tinggi | Pelatihan penggunaan sistem dan pendampingan awal |
| RB-02 | Infrastruktur internet sekolah tidak memadai | Sedang | Desain sistem yang ringan dan mendukung koneksi lambat |
| RB-03 | Keamanan data siswa bocor | Tinggi | Implementasi autentikasi yang kuat dan enkripsi data |
| RB-04 | Ketidaksesuaian fitur dengan kebutuhan nyata sekolah | Sedang | Lakukan analisis kebutuhan (need assessment) di awal |
| RB-05 | Keterbatasan waktu pengembangan dalam kerangka skripsi | Sedang | Batasi scope pada fitur MVP (Minimum Viable Product) |

---

## 9. Kriteria Keberhasilan

Proyek dinyatakan berhasil apabila memenuhi seluruh kriteria berikut:

- [x] Sistem dapat diakses dan berfungsi penuh oleh keempat jenis pengguna (Admin, Guru, Siswa, Orang Tua).
- [x] Seluruh fitur utama lolos Black-box Testing tanpa critical bug.
- [x] Skor System Usability Scale (SUS) rata-rata ≥ 70 dari responden pengujian.
- [x] Sistem berhasil didemonstrasikan pada minimal satu sekolah mitra.
- [x] Dokumentasi teknis (skripsi/laporan) selesai dan disetujui pembimbing.

---

## 10. Glosarium

| Istilah | Definisi |
|---------|----------|
| **SIA** | Sistem Informasi Akademik |
| **Admin Akademik** | Staf tata usaha yang bertanggung jawab atas data akademik sekolah |
| **Multi-user** | Sistem yang dapat diakses oleh lebih dari satu jenis pengguna secara bersamaan |
| **SUS** | System Usability Scale – kuesioner standar untuk mengukur kemudahan penggunaan sistem |
| **MVP** | Minimum Viable Product – versi sistem dengan fitur minimum yang fungsional |
| **CRUD** | Create, Read, Update, Delete – operasi dasar pengelolaan data |
| **Role-Based Access** | Sistem kontrol akses berdasarkan peran pengguna |
| **Single Source of Truth** | Satu sumber data yang menjadi acuan tunggal dalam organisasi |

---

*Dokumen ini bersifat hidup (living document) dan dapat diperbarui seiring perkembangan penelitian.*

**Riwayat Revisi:**

| Versi | Tanggal | Perubahan | Penulis |
|-------|---------|-----------|---------|
| 1.0 | 2025 | Draft awal | [Nama Peneliti] |