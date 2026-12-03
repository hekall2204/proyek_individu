# AI Usage Log — `proyek_individu`

## 1. Ringkasan Penggunaan AI
Dokumen ini mencatat penggunaan AI sebagai alat bantu penyusunan struktur dokumentasi, draf narasi laporan, dan perapian format luaran **Tugas 15 — Release Candidate dan Dokumentasi Final Individu** untuk repositori `proyek_individu` (`v1.0.0-rc1`). Seluruh keputusan akhir, eksekusi perintah, dan verifikasi fungsional tetap dilakukan secara manual.

## 2. Catatan Aktivitas & Verifikasi Manual

| No | Area / Topik | Bantuan AI | Verifikasi Manual | Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Rilis Kandidat (`v1.0.0-rc1`) & Git | Membantu menyusun urutan perintah Git serta daftar bukti rilis kandidat dan *commit history* | Menjalankan `git status`, `git add`, `git commit`, `git tag -a v1.0.0-rc1`, dan `git push` di PowerShell serta memeriksa halaman Tags dan commit di GitHub | Terverifikasi |
| 2 | Dokumentasi (`README.md`, API Docs, User Guide) | Membantu menyusun kerangka dan draf bagian `README.md` (tujuan, fitur, instalasi, endpoint API, *user guide*) | Memeriksa kesesuaian nama berkas (`api/*.php`, `Database.php`, `OrderRepository.php`, `auth.php`, `schema.sql`, `test_plan.md`) dan tampilan `README.md` di repositori | Terverifikasi |
| 3 | Pengujian *Before–After* (`test_plan.md`) | Membantu menyusun format tabel perbandingan *before–after* untuk keamanan, validasi, dan alur fungsional | Menyesuaikan dengan skenario pada `test_plan.md` serta mengecek langsung konfigurasi `.env`/`.env.example`, endpoint, dan alur aplikasi | Terverifikasi |
| 4 | Penyusunan Bukti Laporan Tugas 15 | Membantu merapikan ringkasan poin bukti agar selaras dengan instruksi tugas | Membaca ulang setiap bagian laporan dan memastikan tidak ada klaim yang menyimpang dari kondisi aktual proyek | Terverifikasi |

## 3. Prinsip Verifikasi & Tanggung Jawab
- Output AI diperlakukan sebagai draf awal, bukan kebenaran mutlak tanpa pengecekan.
- Setiap perintah terminal, status repositori, dan perilaku aplikasi diperiksa langsung pada lingkungan kerja lokal dan repositori GitHub.