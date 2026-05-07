# Product Requirements Document (PRD)
## Sistem Informasi Akademik Berbasis Web untuk Sekolah

---

**Dokumen:** PRD-SIA-001  
**Versi:** 1.0  
**Tanggal:** 2025  
**Status:** Draft  
**Disusun Oleh:** [Nama Peneliti]  
**Disetujui Oleh:** [Nama Pembimbing / Institusi]

---

## Daftar Isi

1. [Ringkasan Produk](#1-ringkasan-produk)
2. [Tujuan Produk](#2-tujuan-produk)
3. [Pengguna (User Persona)](#3-pengguna-user-persona)
4. [Arsitektur Fitur](#4-arsitektur-fitur)
5. [Spesifikasi Fitur Detail](#5-spesifikasi-fitur-detail)
6. [User Stories](#6-user-stories)
7. [Alur Pengguna (User Flow)](#7-alur-pengguna-user-flow)
8. [Persyaratan Non-Fungsional](#8-persyaratan-non-fungsional)
9. [Tumpukan Teknologi (Tech Stack)](#9-tumpukan-teknologi-tech-stack)
10. [Metodologi Pengembangan](#10-metodologi-pengembangan)
11. [Rencana Pengujian](#11-rencana-pengujian)
12. [Roadmap dan Prioritas Fitur](#12-roadmap-dan-prioritas-fitur)
13. [Definisi Selesai (Definition of Done)](#13-definisi-selesai-definition-of-done)

---

## 1. Ringkasan Produk

### 1.1 Nama Produk
**SIA-Web** – Sistem Informasi Akademik Berbasis Web

### 1.2 Deskripsi Singkat
SIA-Web adalah aplikasi web multi-user yang dirancang untuk mengdigitalisasi dan mengintegrasikan seluruh proses administrasi akademik di sekolah formal jenjang TK, SD, SMP, dan SMA. Sistem ini memungkinkan empat jenis pengguna—Admin Akademik, Guru, Siswa, dan Orang Tua—untuk mengakses dan mengelola informasi akademik secara real-time melalui browser tanpa instalasi aplikasi tambahan.

### 1.3 Pernyataan Masalah
> Pengelolaan administrasi akademik sekolah yang masih manual atau semi-digital menyebabkan data terfragmentasi, pelaporan lambat, dan rendahnya transparansi informasi akademik bagi orang tua dan siswa.

### 1.4 Solusi yang Ditawarkan
Sebuah platform web terpusat dengan hak akses bertingkat yang mengelola data kurikulum, jadwal, nilai, presensi, dan komunikasi akademik dalam satu ekosistem digital yang mudah digunakan.

---

## 2. Tujuan Produk

| Kode | Tujuan Produk | Metrik Keberhasilan |
|------|--------------|---------------------|
| TP-01 | Menyediakan antarmuka pengelolaan akademik yang intuitif | Skor SUS ≥ 70 (rata-rata semua peran) |
| TP-02 | Mengintegrasikan data akademik dalam satu platform | 100% fitur utama dapat diakses tanpa perpindahan aplikasi |
| TP-03 | Mendukung multi-jenjang pendidikan | Sistem dapat dikonfigurasi untuk TK, SD, SMP, SMA |
| TP-04 | Menyediakan akses real-time bagi orang tua dan siswa | Data nilai/presensi tampil dalam < 24 jam setelah input |
| TP-05 | Melewati pengujian fungsionalitas tanpa critical bug | 0 critical bug pada Black-box Testing tahap final |

---

## 3. Pengguna (User Persona)

### Persona 1 – Admin Akademik
> **"Bu Ratna, Staf Tata Usaha SMA, 35 tahun"**

- **Tujuan:** Mengelola seluruh data master sekolah dengan cepat dan akurat.
- **Frustrasi:** Harus memasukkan data yang sama ke beberapa file Excel berbeda.
- **Kebutuhan Utama:** Dashboard terpusat, manajemen data master, cetak laporan dengan sekali klik.
- **Kemampuan Teknis:** Menengah (mahir Excel, familiar browser).

---

### Persona 2 – Guru / Wali Kelas
> **"Pak Andi, Guru Matematika SMP, 42 tahun"**

- **Tujuan:** Input nilai dan presensi dengan mudah tanpa mengganggu waktu mengajar.
- **Frustrasi:** Bolak-balik antara aplikasi nilai, grup WhatsApp, dan buku absen fisik.
- **Kebutuhan Utama:** Form input nilai yang simpel, rekap presensi otomatis, lihat jadwal mengajar.
- **Kemampuan Teknis:** Dasar-menengah (pengguna smartphone aktif).

---

### Persona 3 – Siswa
> **"Dani, Siswa Kelas 10 SMA, 16 tahun"**

- **Tujuan:** Mengetahui jadwal, nilai terbaru, dan mengunduh materi kapan saja.
- **Frustrasi:** Nilai keluar lambat, jadwal berubah tanpa pemberitahuan resmi.
- **Kebutuhan Utama:** Tampilan nilai per mata pelajaran, kalender jadwal, notifikasi perubahan.
- **Kemampuan Teknis:** Tinggi (digital native, aktif di media sosial).

---

### Persona 4 – Orang Tua / Wali
> **"Bu Sari, Ibu Rumah Tangga, 45 tahun"**

- **Tujuan:** Memantau perkembangan akademik anak tanpa harus datang ke sekolah.
- **Frustrasi:** Hanya tahu nilai anak saat penerimaan rapor semester.
- **Kebutuhan Utama:** Halaman ringkasan akademik anak (nilai, kehadiran), notifikasi otomatis.
- **Kemampuan Teknis:** Dasar (pengguna WhatsApp, browsing sederhana).

---

## 4. Arsitektur Fitur

```
SIA-Web
├── Modul Autentikasi
│   ├── Login Multi-Role
│   ├── Manajemen Sesi
│   └── Reset Password
│
├── Modul Admin Akademik
│   ├── Manajemen Tahun Ajaran
│   ├── Manajemen Kurikulum & Mata Pelajaran
│   ├── Manajemen Kelas & Rombel
│   ├── Manajemen Data Guru
│   ├── Manajemen Data Siswa
│   ├── Manajemen Jadwal Pelajaran
│   ├── Manajemen Pengguna & Hak Akses
│   └── Laporan & Ekspor Data
│
├── Modul Guru
│   ├── Lihat Jadwal Mengajar
│   ├── Input & Kelola Nilai
│   ├── Input & Kelola Presensi
│   ├── Unggah Materi Pembelajaran
│   └── Fitur Wali Kelas (rekap kelas binaan)
│
├── Modul Siswa
│   ├── Lihat Jadwal Pelajaran
│   ├── Lihat Nilai per Mata Pelajaran
│   ├── Lihat Rekap Kehadiran
│   └── Unduh Materi Pembelajaran
│
└── Modul Orang Tua
    ├── Lihat Profil Akademik Anak
    ├── Pantau Nilai Anak
    ├── Pantau Kehadiran Anak
    └── Terima Notifikasi Akademik
```

---

## 5. Spesifikasi Fitur Detail

### 5.1 Modul Autentikasi

| ID | Fitur | Deskripsi | Prioritas |
|----|-------|-----------|-----------|
| AUTH-01 | Login | Pengguna login menggunakan username/NIP/NISN dan password | Wajib |
| AUTH-02 | Role Routing | Setelah login, sistem mengarahkan ke dashboard sesuai peran | Wajib |
| AUTH-03 | Logout | Pengguna dapat keluar dari sesi aktif | Wajib |
| AUTH-04 | Reset Password | Admin dapat mereset password pengguna | Wajib |
| AUTH-05 | Remember Me | Opsi tetap login pada perangkat yang sama | Opsional |

---

### 5.2 Modul Admin Akademik

| ID | Fitur | Deskripsi | Prioritas |
|----|-------|-----------|-----------|
| ADM-01 | CRUD Tahun Ajaran | Buat, edit, aktifkan, nonaktifkan tahun ajaran | Wajib |
| ADM-02 | CRUD Mata Pelajaran | Kelola daftar mata pelajaran per jenjang dan kurikulum | Wajib |
| ADM-03 | CRUD Kelas & Rombel | Buat dan atur kelas (X-A, VII-B, dsb.) beserta wali kelas | Wajib |
| ADM-04 | CRUD Data Siswa | Input, edit, nonaktifkan data siswa beserta kelas | Wajib |
| ADM-05 | CRUD Data Guru | Input, edit, nonaktifkan data guru dan mata pelajaran ajar | Wajib |
| ADM-06 | Manajemen Jadwal | Buat dan atur jadwal pelajaran per kelas per hari | Wajib |
| ADM-07 | Manajemen Pengguna | Buat akun, assign role, reset password pengguna | Wajib |
| ADM-08 | Laporan Nilai | Generate dan ekspor laporan nilai per kelas/siswa | Wajib |
| ADM-09 | Laporan Presensi | Generate dan ekspor rekap kehadiran | Wajib |
| ADM-10 | Konfigurasi Komponen Nilai | Atur bobot nilai (tugas, UTS, UAS) per mata pelajaran | Disarankan |

---

### 5.3 Modul Guru

| ID | Fitur | Deskripsi | Prioritas |
|----|-------|-----------|-----------|
| GUR-01 | Lihat Jadwal Mengajar | Tampilan jadwal mengajar mingguan guru yang bersangkutan | Wajib |
| GUR-02 | Input Nilai Siswa | Form input nilai per komponen (tugas, UTS, UAS) per kelas | Wajib |
| GUR-03 | Edit Nilai | Guru dapat mengedit nilai sebelum dikunci admin | Wajib |
| GUR-04 | Input Presensi | Tandai kehadiran siswa (Hadir/Sakit/Izin/Alfa) per pertemuan | Wajib |
| GUR-05 | Lihat Rekap Presensi Kelas | Tampilan rekap kehadiran siswa di kelas yang diajar | Wajib |
| GUR-06 | Unggah Materi | Upload file materi (PDF, DOCX, PPT) per mata pelajaran/kelas | Disarankan |
| GUR-07 | Dashboard Wali Kelas | Ringkasan akademik seluruh siswa kelas binaan | Disarankan |

---

### 5.4 Modul Siswa

| ID | Fitur | Deskripsi | Prioritas |
|----|-------|-----------|-----------|
| SIS-01 | Lihat Jadwal Pelajaran | Jadwal mingguan per kelas siswa yang bersangkutan | Wajib |
| SIS-02 | Lihat Nilai | Daftar nilai per mata pelajaran per semester aktif | Wajib |
| SIS-03 | Lihat Rekap Kehadiran | Jumlah hadir/sakit/izin/alfa per mata pelajaran | Wajib |
| SIS-04 | Unduh Materi | Download file materi yang diunggah guru | Disarankan |
| SIS-05 | Lihat Profil | Informasi data diri dan kelas aktif | Wajib |

---

### 5.5 Modul Orang Tua

| ID | Fitur | Deskripsi | Prioritas |
|----|-------|-----------|-----------|
| OT-01 | Lihat Profil Anak | Data diri dan informasi kelas anak | Wajib |
| OT-02 | Pantau Nilai Anak | Daftar nilai anak per mata pelajaran | Wajib |
| OT-03 | Pantau Kehadiran Anak | Rekap kehadiran anak secara real-time | Wajib |
| OT-04 | Notifikasi In-App | Pemberitahuan nilai baru atau presensi tidak hadir | Disarankan |
| OT-05 | Multi-Anak | Satu akun orang tua dapat memantau lebih dari satu anak | Opsional |

---

## 6. User Stories

### Admin Akademik

```
US-ADM-01
Sebagai Admin Akademik,
Saya ingin dapat membuat tahun ajaran baru dan menetapkannya sebagai aktif,
Agar seluruh proses akademik semester berjalan berdasarkan tahun ajaran yang benar.

Kriteria Penerimaan:
- Admin dapat membuat tahun ajaran dengan format "2024/2025 - Ganjil"
- Hanya satu tahun ajaran yang dapat berstatus aktif dalam satu waktu
- Sistem menampilkan peringatan jika admin mencoba mengaktifkan tahun ajaran kedua

US-ADM-02
Sebagai Admin Akademik,
Saya ingin dapat mengunggah dan mengelola data siswa secara massal,
Agar proses input data awal tidak memakan waktu terlalu lama.

Kriteria Penerimaan:
- Admin dapat mengimpor data siswa via file CSV/Excel
- Sistem memvalidasi format data sebelum menyimpan
- Admin dapat melihat laporan error jika ada data yang tidak valid
```

---

### Guru

```
US-GUR-01
Sebagai Guru,
Saya ingin dapat menginput nilai siswa per komponen penilaian,
Agar nilai akhir terhitung otomatis sesuai bobot yang telah ditetapkan.

Kriteria Penerimaan:
- Guru hanya dapat menginput nilai untuk kelas dan mata pelajaran yang ditugaskan
- Sistem menghitung nilai akhir secara otomatis berdasarkan bobot komponen
- Guru dapat menyimpan nilai sementara (draft) sebelum finalisasi

US-GUR-02
Sebagai Guru,
Saya ingin dapat mencatat presensi siswa dengan cepat,
Agar rekap kehadiran tersedia segera setelah sesi kelas berakhir.

Kriteria Penerimaan:
- Presensi dapat dilakukan per pertemuan dengan status: Hadir, Sakit, Izin, Alfa
- Sistem menampilkan daftar siswa kelas secara otomatis
- Guru dapat mengedit presensi yang sudah diinput pada hari yang sama
```

---

### Siswa

```
US-SIS-01
Sebagai Siswa,
Saya ingin dapat melihat jadwal pelajaran mingguan saya,
Agar saya tidak terlewat jadwal pelajaran atau perubahan jadwal.

Kriteria Penerimaan:
- Jadwal ditampilkan dalam format tabel per hari (Senin–Sabtu)
- Jadwal mencantumkan mata pelajaran, guru, dan ruangan
- Perubahan jadwal tercermin secara real-time

US-SIS-02
Sebagai Siswa,
Saya ingin dapat melihat nilai saya per mata pelajaran,
Agar saya dapat memantau perkembangan akademik saya sendiri.

Kriteria Penerimaan:
- Nilai ditampilkan per komponen (Tugas, UTS, UAS) dan nilai akhir
- Hanya nilai yang telah difinalisasi guru yang tampil
- Data nilai historis per semester dapat diakses
```

---

### Orang Tua

```
US-OT-01
Sebagai Orang Tua,
Saya ingin dapat melihat rekap kehadiran anak saya,
Agar saya segera mengetahui jika anak saya sering tidak masuk tanpa keterangan.

Kriteria Penerimaan:
- Rekap menampilkan jumlah Hadir, Sakit, Izin, Alfa per mata pelajaran
- Data kehadiran diperbarui paling lambat hari yang sama
- Orang tua mendapat notifikasi jika anak tidak hadir (Alfa)

US-OT-02
Sebagai Orang Tua,
Saya ingin dapat melihat nilai anak saya kapan saja,
Agar saya tidak perlu menunggu penerimaan rapor untuk mengetahui perkembangan anak.

Kriteria Penerimaan:
- Nilai yang tampil adalah nilai yang sudah difinalisasi oleh guru
- Tampilan nilai sederhana dan mudah dipahami orang tua non-teknis
- Orang tua dapat membandingkan nilai antar semester
```

---

## 7. Alur Pengguna (User Flow)

### 7.1 Alur Login dan Dashboard

```
[Halaman Login]
    → Masukkan Username & Password
    → Validasi Kredensial
        ├── Gagal → Tampilkan pesan error, kembali ke form login
        └── Berhasil → Identifikasi Role
                ├── Admin   → Dashboard Admin
                ├── Guru    → Dashboard Guru
                ├── Siswa   → Dashboard Siswa
                └── OrangTua → Dashboard Orang Tua
```

### 7.2 Alur Input Nilai oleh Guru

```
[Dashboard Guru]
    → Menu "Input Nilai"
    → Pilih Mata Pelajaran
    → Pilih Kelas
    → Pilih Komponen Nilai (Tugas / UTS / UAS)
    → Tampil Daftar Siswa
    → Input Nilai per Siswa
    → Simpan (Draft)
    → Review & Finalisasi
    → Nilai Tersimpan & Terlihat Siswa/Orang Tua
```

### 7.3 Alur Pemantauan Orang Tua

```
[Dashboard Orang Tua]
    → Pilih Anak (jika lebih dari satu)
    → Tampil Ringkasan Akademik
        ├── Tab Nilai   → Lihat nilai per mapel
        ├── Tab Presensi → Lihat rekap kehadiran
        └── Tab Notifikasi → Baca notifikasi masuk
```

---

## 8. Persyaratan Non-Fungsional

### 8.1 Performa

| ID | Persyaratan | Target |
|----|-------------|--------|
| PF-01 | Waktu muat halaman utama | < 3 detik pada koneksi 4G |
| PF-02 | Waktu respons API | < 1 detik untuk operasi CRUD standar |
| PF-03 | Jumlah pengguna bersamaan | Minimal 50 pengguna concurrent tanpa degradasi signifikan |

### 8.2 Keamanan

| ID | Persyaratan | Detail |
|----|-------------|--------|
| SEC-01 | Autentikasi | Session-based atau JWT Token |
| SEC-02 | Otorisasi | Middleware role-check pada setiap endpoint |
| SEC-03 | Password | Disimpan dalam bentuk hash (bcrypt) |
| SEC-04 | Input Validation | Sanitasi input untuk mencegah SQL Injection dan XSS |
| SEC-05 | HTTPS | Seluruh komunikasi menggunakan HTTPS |

### 8.3 Kompatibilitas

| ID | Persyaratan | Detail |
|----|-------------|--------|
| COMP-01 | Browser Desktop | Chrome 90+, Firefox 88+, Edge 90+, Safari 14+ |
| COMP-02 | Browser Mobile | Chrome Mobile, Safari Mobile versi terbaru |
| COMP-03 | Responsivitas | Tampilan optimal pada layar 320px – 2560px |
| COMP-04 | Sistem Operasi Server | Linux (Ubuntu 20.04 LTS atau lebih baru) |

### 8.4 Kegunaan (Usability)

| ID | Persyaratan | Target |
|----|-------------|--------|
| USB-01 | Skor SUS rata-rata | ≥ 70 (kategori Acceptable) |
| USB-02 | Bahasa antarmuka | Bahasa Indonesia |
| USB-03 | Pesan error | Deskriptif dan memberikan panduan solusi |
| USB-04 | Navigasi | Pengguna dapat mencapai fitur utama dalam ≤ 3 klik dari dashboard |

---

## 9. Tumpukan Teknologi (Tech Stack)

### 9.1 Frontend

| Komponen | Teknologi | Versi |
|----------|-----------|-------|
| Markup | HTML5 | - |
| Styling | CSS3 + Bootstrap / Tailwind CSS | 5.x / 3.x |
| Interaktivitas | JavaScript | ES6+ |
| Framework (Opsional) | React.js | 18.x |

### 9.2 Backend

| Komponen | Teknologi | Versi |
|----------|-----------|-------|
| Runtime | PHP | 8.x |
| Framework | Laravel | 10.x / 11.x |
| Autentikasi | Laravel Sanctum / Breeze | - |
| API | RESTful API | - |

*Alternatif: Python 3.11+ dengan Django 4.x atau FastAPI 0.100+*

### 9.3 Database

| Komponen | Teknologi | Keterangan |
|----------|-----------|------------|
| RDBMS | MySQL 8.x | Utama |
| Alternatif | PostgreSQL 15.x | Jika dibutuhkan fitur lanjutan |
| ORM | Eloquent (Laravel) | - |
| Migrasi | Laravel Migrations | Versi kontrol skema database |

### 9.4 Infrastruktur

| Komponen | Pilihan |
|----------|---------|
| Hosting | VPS (DigitalOcean / AWS EC2) atau Shared Hosting |
| Web Server | Apache / Nginx |
| Version Control | Git + GitHub / GitLab |
| Environment | XAMPP (Development) / Docker (Opsional) |

---

## 10. Metodologi Pengembangan

### 10.1 Model Pengembangan

Proyek ini menggunakan **model Waterfall** dengan tahapan:

```
Fase 1: Perencanaan & Analisis Kebutuhan
    ↓
Fase 2: Perancangan Sistem (Arsitektur, Database, UI/UX)
    ↓
Fase 3: Implementasi (Coding Frontend + Backend)
    ↓
Fase 4: Pengujian (Black-box Testing + SUS)
    ↓
Fase 5: Deployment & Evaluasi
    ↓
Fase 6: Dokumentasi & Pelaporan
```

*Alternatif: RAD (Rapid Application Development) jika diperlukan iterasi cepat dengan feedback pengguna.*

### 10.2 Artefak Perancangan

- Entity Relationship Diagram (ERD)
- Data Flow Diagram (DFD) Level 0, 1, 2
- Flowchart Sistem
- Wireframe / Mockup UI
- Skema Database (DDL)
- Dokumentasi API

---

## 11. Rencana Pengujian

### 11.1 Black-Box Testing

Pengujian fungsional yang memverifikasi setiap fitur bekerja sesuai spesifikasi tanpa memperhatikan kode internal.

**Contoh Test Case:**

| ID TC | Skenario | Input | Expected Output | Status |
|-------|----------|-------|-----------------|--------|
| TC-001 | Login dengan kredensial valid | Username: admin, Password: benar | Diarahkan ke Dashboard Admin | [ ] |
| TC-002 | Login dengan password salah | Username: admin, Password: salah | Muncul pesan "Username atau password salah" | [ ] |
| TC-003 | Input nilai siswa | Nilai tugas: 85, UTS: 78, UAS: 90 | Nilai akhir terhitung sesuai bobot | [ ] |
| TC-004 | Guru coba akses menu Admin | Login sebagai guru, akses /admin | Redirect ke halaman 403 Forbidden | [ ] |
| TC-005 | Orang tua lihat nilai anak | Login sebagai orang tua | Tampil nilai anak yang terhubung | [ ] |

### 11.2 System Usability Scale (SUS)

Pengujian usability menggunakan kuesioner SUS 10 item dengan skala Likert 1–5.

**Target Responden:**
- Admin Akademik: minimal 3 responden
- Guru: minimal 5 responden
- Siswa: minimal 10 responden
- Orang Tua: minimal 5 responden
- **Total:** minimal 23 responden

**Interpretasi Skor SUS:**

| Skor | Kategori | Keterangan |
|------|----------|------------|
| ≥ 85 | Excellent | Sangat mudah digunakan |
| 70 – 84 | Good / Acceptable | Dapat diterima |
| 51 – 69 | OK / Marginal | Perlu perbaikan |
| < 51 | Poor | Tidak dapat diterima |

**Target penelitian ini:** Skor SUS rata-rata **≥ 70**

---

## 12. Roadmap dan Prioritas Fitur

### 12.1 MVP (Minimum Viable Product) – Sprint 1–4

Fitur wajib yang harus selesai sebelum pengujian:

- [x] AUTH: Login multi-role & logout
- [x] ADM: CRUD tahun ajaran, kelas, siswa, guru, jadwal
- [x] ADM: Manajemen pengguna dan hak akses
- [x] GUR: Input nilai dan presensi
- [x] SIS: Lihat jadwal dan nilai
- [x] OT: Pantau nilai dan kehadiran anak

### 12.2 Fitur Lanjutan – Sprint 5–6 (jika waktu memungkinkan)

- [ ] GUR: Unggah materi pembelajaran
- [ ] SIS: Unduh materi
- [ ] OT: Notifikasi in-app
- [ ] ADM: Ekspor laporan ke PDF/Excel
- [ ] ADM: Konfigurasi bobot komponen nilai

### 12.3 Fitur Future (di luar scope penelitian)

- [ ] Integrasi Dapodik
- [ ] Modul keuangan / SPP
- [ ] Notifikasi push (mobile)
- [ ] Aplikasi mobile native
- [ ] e-Learning (penugasan digital)

---

## 13. Definisi Selesai (Definition of Done)

Sebuah fitur dinyatakan selesai jika memenuhi seluruh kriteria berikut:

**Level Kode:**
- [ ] Kode telah diimplementasikan sesuai spesifikasi fitur
- [ ] Tidak ada bug kritis (critical/blocker) yang diketahui
- [ ] Kode telah di-commit ke repository dengan pesan commit yang deskriptif

**Level Pengujian:**
- [ ] Seluruh test case Black-box terkait fitur lulus (pass)
- [ ] Fitur dapat diakses dan berfungsi di browser utama (Chrome, Firefox)
- [ ] Tampilan responsif pada layar mobile (min. 375px)

**Level Dokumentasi:**
- [ ] Fitur terdokumentasi dalam laporan penelitian
- [ ] Screenshot / demo fitur tersedia

**Level Produk:**
- [ ] Fitur dapat didemonstrasikan kepada pengguna nyata
- [ ] Pengguna dapat menyelesaikan task terkait fitur tanpa bantuan

---

## Lampiran

### A. Skema Hak Akses (Permission Matrix)

| Fitur | Admin | Guru | Siswa | Orang Tua |
|-------|-------|------|-------|-----------|
| CRUD Data Master | ✅ | ❌ | ❌ | ❌ |
| Manajemen Jadwal | ✅ | ❌ | ❌ | ❌ |
| Manajemen Pengguna | ✅ | ❌ | ❌ | ❌ |
| Input Nilai | ✅ | ✅ | ❌ | ❌ |
| Lihat Nilai Sendiri | ✅ | ✅ | ✅ | ❌ |
| Lihat Nilai Anak | ❌ | ❌ | ❌ | ✅ |
| Input Presensi | ✅ | ✅ | ❌ | ❌ |
| Lihat Presensi Sendiri | ✅ | ✅ | ✅ | ❌ |
| Lihat Presensi Anak | ❌ | ❌ | ❌ | ✅ |
| Unggah Materi | ✅ | ✅ | ❌ | ❌ |
| Unduh Materi | ✅ | ✅ | ✅ | ❌ |
| Ekspor Laporan | ✅ | ⚠️ (terbatas) | ❌ | ❌ |
| Lihat Laporan Seluruh Kelas | ✅ | ⚠️ (kelas sendiri) | ❌ | ❌ |

*✅ = Boleh, ❌ = Tidak Boleh, ⚠️ = Terbatas*

---

### B. Entitas Database Utama

| Entitas | Atribut Kunci |
|---------|--------------|
| `users` | id, name, username, password, role, status |
| `tahun_ajaran` | id, nama, semester, is_active |
| `kelas` | id, nama, jenjang, wali_kelas_id, tahun_ajaran_id |
| `siswa` | id, nis, nama, kelas_id, orang_tua_id |
| `guru` | id, nip, nama, mata_pelajaran |
| `mata_pelajaran` | id, nama, kode, jenjang, kurikulum |
| `jadwal` | id, kelas_id, mapel_id, guru_id, hari, jam_mulai, jam_selesai |
| `nilai` | id, siswa_id, mapel_id, guru_id, komponen, nilai, semester |
| `presensi` | id, siswa_id, jadwal_id, tanggal, status |
| `materi` | id, mapel_id, guru_id, judul, file_path, tanggal_upload |
| `notifikasi` | id, user_id, pesan, is_read, created_at |

---

*Dokumen ini bersifat hidup (living document) dan dapat diperbarui seiring perkembangan penelitian.*

**Riwayat Revisi:**

| Versi | Tanggal | Perubahan | Penulis |
|-------|---------|-----------|---------|
| 1.0 | 2025 | Draft awal | [Nama Peneliti] |