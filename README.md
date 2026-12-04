# Medisca – Sistem Informasi Unit Kesehatan Sekolah (UKS)

<p align="center">
  <img src="public/logo.png" width="100" alt="Logo Medisca" />
</p>

<p align="center">
  <strong>Platform Digital Manajemen Layanan Kesehatan & Edukasi Siswa SMKN 5 Telkom Banda Aceh</strong>
</p>

<p align="center">
  <a href="https://medisca-eta.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-medisca--eta.vercel.app-0F4C45?style=for-the-badge&logo=vercel" alt="Vercel Deployment" /></a>
  <img src="https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel" alt="Laravel 12" />
  <img src="https://img.shields.io/badge/Database-Supabase_PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase" alt="Supabase PostgreSQL" />
  <img src="https://img.shields.io/badge/PWA-Supported-5A0FC8?style=for-the-badge&logo=pwa" alt="PWA" />
</p>

---

## Tentang Medisca

**Medisca** adalah aplikasi web sistem informasi Unit Kesehatan Sekolah (UKS) yang dirancang khusus untuk mempermudah operasional harian petugas kesehatan sekolah, monitoring pihak manajemen sekolah, serta edukasi kesehatan bagi seluruh siswa.

Dibangun dengan antarmuka yang ramah pengguna, cepat, dan responsif, Medisca menggantikan pencatatan manual berbasis buku fisik menjadi sistem digital yang aman, transparan, dan tersentralisasi.

---

## Fitur Utama

### 1. Pencatatan Rekam Medis & Surat Dispensasi Otomatis
- Pencatatan keluhan siswa sakit secara terstruktur (nama, kelas, gejala, obat diberikan, tindakan, dan status).
- Riwayat pemberian obat yang otomatis mengurangi stok obat di database secara real-time.
- Fitur cetak **Surat Izin / Surat Sakit / Surat Rujukan UKS** otomatis lengkap dengan kop resmi sekolah, nomor surat dinas, rincian kondisi medis, dan kolom tanda tangan Guru Piket serta Petugas UKS dalam format PDF / cetak A4.

### 2. Manajemen Stok Obat & Peringatan Dini
- Pendataan 23 jenis obat dan perlengkapan P3K yang bersumber dari inventaris nyata UKS sekolah.
- Kategori obat lengkap: Cair/Sirup, Tablet/Kapsul, Salep/Krim, Minyak Herbal, dan Perlengkapan Medis.
- Fitur tambah/kurang stok cepat disertai notifikasi melayang (*toast notification*) dan peringatan dini stok menipis/kritis.

### 3. Laporan & Kartu Statistik Visual
- Ringkasan kondisi kesehatan sekolah dalam bentuk kartu metrik visual (Total Siswa Sakit, Sedang Dirawat, Dirujuk ke Faskes, Stok Obat Kritis, dan Surat Dispensasi Khusus).
- Grafik batang keluhan terbanyak serta fitur ekspor data ke file **CSV**.

### 4. Role-Based Access Control (RBAC)
Sistem memiliki 3 tingkat hak akses pengguna:
- **Admin**: Akses penuh ke Dasbor UKS dan Panel Admin (`/admin`) untuk memantau bug, error sistem, dan aktivitas mencurigakan.
- **Petugas / Guru UKS (`guru_uks`)**: Mengelola rekam medis siswa sakit, memperbarui stok obat harian, dan mencetak surat izin/rujukan UKS.
- **Bendahara / Pihak Sekolah (`pihak_sekolah`)**: Hak akses pemantauan (*read-only*) untuk melihat statistik kesehatan siswa, memantau stok obat yang perlu dianggarkan, dan mengunduh laporan CSV.

### 5. Otentikasi Terintegrasi Google OAuth 2.0
- Login instan satu klik menggunakan akun Google resmi yang telah terdaftar sesuai perannya di sekolah.
- Integrasi *stateless session* yang kompatibel penuh dengan arsitektur cloud serverless.
- Foto profil Google otomatis sinkron ke profil navbar dan Panel Admin.

### 6. Progressive Web App (PWA)
- Dapat diinstal langsung (*Install Aplikasi / Add to Home Screen*) di perangkat Android, iOS, maupun desktop PC.
- Dilengkapi dengan *animated splash screen* dan antarmuka 3D responsif yang cepat di layar HP maupun komputer.

---

## Cara Akses Website Medisca

1. **Buka Alamat Website:**  
   Kunjungi **[https://medisca-eta.vercel.app](https://medisca-eta.vercel.app)** melalui browser di HP, tablet, atau laptop.
2. **Akses Halaman Umum (Tanpa Login):**  
   Siswa dan pengunjung dapat langsung membaca informasi layanan UKS, panduan gejala ringan, edukasi kesehatan, kontak UKS, dan FAQ pada halaman beranda.
3. **Masuk ke Dasbor Layanan (Khusus Petugas, Bendahara, Pihak Sekolah & Admin):**  
   - Klik tombol **Masuk** pada bagian kanan atas (atau tombol **Masuk ke akun** di halaman utama).
   - Pilih **Masuk dengan Google** untuk login otomatis menggunakan akun Gmail yang telah didaftarkan, atau masukkan **Nama pengguna / Email** beserta **Kata sandi** akun Medisca.
   - Sistem akan langsung mengarahkan pengguna ke halaman sesuai hak aksesnya: **Dasbor UKS** (`/dashboard`) untuk Petugas/Guru UKS dan Bendahara/Pihak Sekolah, atau **Panel Admin** (`/admin`) untuk Administrator.
4. **Pasang Sebagai Aplikasi (Opsional):**  
   Klik tombol **Install Aplikasi** di bar navigasi (atau pilih *Tambahkan ke Layar Utama* di menu browser HP) agar Medisca bisa dibuka langsung layaknya aplikasi ponsel.

---

## Cara Kerja Sistem Medisca

1. **Pencatatan Kunjungan Siswa Sakit:**  
   Saat siswa datang ke ruang UKS, Petugas / Guru UKS masuk ke menu **Siswa sakit**, mengisi tanggal, nama, kelas, kategori keluhan, obat yang diberikan, tindakan medis, dan status kondisi siswa (`sedang_dirawat`, `selesai`, atau `dirujuk`), lalu klik **Simpan Rekam Medis**.
2. **Pemotongan Stok Obat Otomatis:**  
   Ketika petugas memilih obat dan jumlahnya pada formulir siswa sakit, sistem backend Laravel secara otomatis memotong sisa stok obat di database **Supabase PostgreSQL** dan memperbarui status stok (`aman`, `menipis`, atau `kritis`) tanpa perlu menghitung manual.
3. **Penerbitan Surat Izin / Rujukan UKS:**  
   Pada tabel data siswa sakit, petugas cukup menekan tombol **Surat Izin** / **Surat Sakit** / **Surat Rujukan** pada baris siswa yang bersangkutan. Sistem langsung menyusun surat resmi bernomor dinas lengkap dengan kop SMKN 5 Telkom Banda Aceh dan dapat langsung dicetak atau disimpan menjadi PDF.
4. **Pemantauan oleh Bendahara & Pihak Sekolah:**  
   Akun Bendahara atau Pihak Sekolah dapat masuk ke tab **Stok obat** dan **Laporan** untuk melihat daftar obat yang stoknya mulai menipis/kritis sebagai dasar pengadaan dana serta mengunduh rekapitulasi laporan dalam format CSV.
5. **Pemantauan Stabilitas oleh Admin Website:**  
   Admin dapat berpindah antara **Dasbor UKS** dan **Panel Admin** (`/admin`) untuk memantau serta menindaklanjuti catatan bug tampilan, error server, maupun aktivitas login yang mencurigakan.

---

## Akun Demo Pengujian

Anda dapat mencoba masuk menggunakan akun demo berikut:

| Peran | Username / Email | Kata Sandi |
|---|---|---|
| **Admin** | `admin` *(atau admin@medisca.sch.id)* | `admin123` |
| **Petugas UKS** | `petugas` *(atau petugas@medisca.sch.id)* | `uks123` |
| **Pihak Sekolah** | `sekolah` *(atau sekolah@medisca.sch.id)* | `sekolah123` |

Atau klik tombol **Masuk dengan Google** untuk masuk menggunakan akun Gmail yang telah didaftarkan.

---

## Teknologi yang Digunakan

- **Backend Framework**: Laravel 12 (PHP 8.3+)
- **Database Utama**: Supabase Cloud PostgreSQL (via Transaction Pooler)
- **Database Alternatif**: MySQL / SQLite
- **Autentikasi**: Laravel Breeze & Laravel Socialite (Google OAuth 2.0)
- **Deployment**: Vercel Serverless Platform
- **PWA**: Service Worker & Web App Manifest
- **Desain & UI**: HTML5 Semantik, CSS3 Modern (CSS Grid/Flexbox), Tipografi Plus Jakarta Sans

---

## Panduan Instalasi Lokal

### Prasyarat
- PHP >= 8.2 (ekstensi `pdo`, `pdo_pgsql` / `pdo_mysql`, `curl`, `mbstring` aktif)
- Composer
- Node.js & NPM

### Langkah-langkah

1. **Clone repositori:**
```bash
git clone https://github.com/Asya-Code2146/Medisca.git
cd Medisca
```

2. **Pasang dependensi PHP:**
```bash
composer install
```

3. **Salin konfigurasi environment:**
```bash
cp .env.example .env
php artisan key:generate
```

4. **Konfigurasi Database di file `.env`:**
```env
DB_CONNECTION=pgsql
DB_HOST=aws-1-ap-southeast-2.pooler.supabase.com
DB_PORT=6543
DB_DATABASE=postgres
DB_USERNAME=postgres.ynnhyuzsrakwmzqoqnkh
DB_PASSWORD=mediscauks76
DB_SSLMODE=require
```

5. **Jalankan migrasi tabel dan data awal (seeder):**
```bash
php artisan migrate:fresh --seed
```

6. **Jalankan server aplikasi:**
```bash
php artisan serve
```

Akses aplikasi di browser melalui `http://localhost:8000`.

---

## Informasi Sekolah & Kontak Resmi

Aplikasi ini dikembangkan untuk mendukung operasional:

- **Instansi**: SMK Negeri 5 Telkom Banda Aceh
- **Lokasi**: Ruang UKS, Lantai 1
- **Telepon**: 0651-7552314
- **Email Resmi**: smkn5telkombandaaceh@gmail.com
- **Instagram**: [@smkn5telkomaceh](https://www.instagram.com/smkn5telkomaceh/)
- **TikTok**: [@smkn5telkomaceh](https://www.tiktok.com/@smkn5telkomaceh/)
- **Facebook**: SMK Negeri 5 Telkom Banda Aceh

---

## Lisensi

Proyek ini dilisensikan di bawah lisensi terbuka [MIT](LICENSE).
