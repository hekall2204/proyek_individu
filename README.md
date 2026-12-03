# Sistem Layanan & Pemesanan Jasa Las — `proyek_individu`

## 1. Deskripsi & Tujuan Aplikasi
Aplikasi web untuk menampilkan katalog layanan (seperti pagar dan railing), pendaftaran/autentikasi akun, serta pengelolaan pemesanan/order layanan jasa las.

## 2. Fitur Utama
- **Layanan & Katalog (`api/layanan.php`, `js/layanan.js`, `js/data.js`, `assets/images/`):** Menampilkan daftar layanan dan aset gambar produk.
- **Autentikasi & Akun (`api/register.php`, `api/login.php`, `api/logout.php`, `api/me.php`, `auth.php`):** Registrasi, login, sesi/akses pengguna, dan logout.
- **Health Check (`api/health.php`):** Memeriksa status layanan backend.
- **Database & Order (`Database.php`, `OrderRepository.php`, `schema.sql`):** Koneksi basis data, repositori data order, dan skema tabel.

## 3. Tech Stack & Instalasi
- **Backend & Frontend:** PHP, Composer (`vendor/`), HTML (`index.html`), CSS (`styles.css`), JavaScript (`js/api.js`, `js/main.js`, dll.)
- **Database:** SQL (`schema.sql`)
- **Langkah Menjalankan:**
  1. Salin `.env.example` menjadi `.env` dan atur konfigurasi lingkungan/database (pastikan `.env` tidak di-commit).
  2. Jalankan `composer install` bila dependensi belum tersedia.
  3. Import `schema.sql` ke basis data.
  4. Jalankan aplikasi di server lokal/lingkungan proyek dan verifikasi alur menggunakan `test_plan.md`.

## 4. Ringkasan Endpoint API
- `GET /api/health.php` — Cek kesehatan layanan
- `POST /api/register.php` — Registrasi akun baru
- `POST /api/login.php` — Masuk ke sistem
- `POST /api/logout.php` — Keluar dari sesi
- `GET /api/me.php` — Cek profil pengguna aktif
- `GET/POST/PUT/DELETE /api/layanan.php` — Kelola data layanan (sesuai implementasi endpoint)

## 5. Panduan Penggunaan Singkat (User Guide)
1. Buka halaman utama (`index.html`) dan lihat daftar layanan yang tersedia.
2. Daftar akun lewat `register.php` atau masuk lewat `login.php` bila fitur memerlukan autentikasi.
3. Telusuri layanan dan lakukan/kelola pemesanan sesuai alur pada antarmuka serta `test_plan.md`.

## 6. Rilis, Pengujian, Code Review & AI Usage
- **Rilis Kandidat:** `v1.0.0-rc1`
- **Pengujian & Keamanan:** Mengacu pada `test_plan.md` beserta catatan *before–after* perbaikan/validasi.
- **Code Review & Refactor:** Dicatat pada berkas/catatan bukti review individu.
- **AI Usage Log:** Dicatat pada `AI_USAGE_LOG.md` beserta verifikasi manual.