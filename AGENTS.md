# AGENTS.md — NovaFlow

Aturan proyek yang otomatis dibaca agent sebelum bekerja di repo ini. Ganti bagian bertanda `(isi)` kalau ada keputusan tim yang berbeda.

## Tentang proyek

- **Nama:** NovaFlow
- **Deskripsi:** Sistem informasi manajemen organisasi kampus: keanggotaan, kegiatan, absensi, keuangan, kearsipan, persuratan, dan pelaporan dalam satu platform dengan hak akses per peran. Cakupan perancangan: 10 modul dan 73 use case (lihat `design/` dan `docs/`).
- **Pengguna utama / aktor:** Publik / Calon Anggota, Admin, Ketua & Dosen Pembina, Bendahara, Sekretaris, Anggota & Ketua Divisi, Alumni.

## Teknologi & arsitektur

- **Framework:** Laravel Rust (status beta, dokumentasi versi 0.x), dibangun di atas Axum dan Tokio. Aplikasi berbentuk monolit full-stack: backend dan frontend satu proyek, tanpa REST API terpisah untuk UI.
- **Bahasa:** Rust 1.99 atau lebih baru (stable), dan TypeScript untuk frontend.
- **Frontend:** Inertia dengan React, TypeScript, Tailwind CSS, dan Vite Plus, semuanya bawaan `laravel new`. Halaman berupa komponen `.tsx` di `resources/js/pages/`, dirender dari handler dengan `inertia::render("NamaHalaman", ...)`.
- **Basis data:** PostgreSQL (bawaan). Data diakses lewat model di `src/models/` dan query berparameter (`db::query!`). Migrasi ada di `database/migrations/`.
- **Fitur bawaan yang dipakai:** autentikasi dan sesi, cookie terenkripsi, proteksi CSRF, validasi input, otorisasi (policies), queue, mail, notifikasi, events dan listeners, serta helper testing.
- **Struktur folder kode:**

  ```text
  novaflow/
  ├── Cargo.toml
  ├── .env                     # rahasia, jangan di-commit
  ├── database/
  │   ├── migrations/          # migrasi berurutan
  │   └── seeders/
  ├── src/
  │   ├── app.rs               # konfigurasi aplikasi: migrasi, guard auth, rute, middleware
  │   ├── main.rs, lib.rs, testing.rs
  │   ├── routes/              # web.rs (sesi, CSRF, Inertia) dan api.rs (stateless, prefix /api)
  │   ├── http/
  │   │   ├── handlers/        # satu modul per resource atau fitur
  │   │   └── middleware/
  │   ├── models/
  │   ├── policies/            # aturan otorisasi per peran
  │   ├── events/ dan listeners/
  │   ├── jobs/, mail/, services/
  │   └── config/
  ├── resources/
  │   ├── js/pages/            # halaman Inertia (React)
  │   ├── views/app.html       # root view
  │   └── css/app.css
  ├── tests/                   # tiap file jadi crate test terpisah
  ├── intent/                  # intent.md, spec.md, plan.md per fitur
  ├── design/                  # diagram UML dan rujukan UI
  └── docs/                    # dokumen pemodelan
  ```

  Setiap modul baru harus dideklarasikan di `src/lib.rs` dan di `mod.rs` modul itu. Rust melewati file yang `mod`-nya lupa ditulis tanpa peringatan, jadi kode di dalamnya tidak akan berjalan.
- **Perintah build / run:**
  - Dev (aplikasi, queue worker, dan Vite sekaligus): `laravel dev`, lalu buka `http://127.0.0.1:8000`
  - Migrasi: `laravel migrate`
  - Daftar rute: `laravel route:list`, semua perintah: `laravel list`
  - Produksi: `npm run build`, lalu `cargo run --release`
- **Perintah test:** `cargo test` (membutuhkan PostgreSQL, setiap test mendapat basis data sendiri)
- **Perintah lint / format:**
  - Rust: `cargo fmt --all` dan `cargo clippy --all-targets -- -D warnings`
  - Frontend (format, lint, dan tipe): `npm run check`, perbaikan otomatis dengan `npm run check:fix`

## Status framework: beta

Laravel Rust masih beta, dan rilis sebelum 1.0 boleh mengubah API dan konfigurasi. Pengembangnya merencanakan versi stabil sekitar enam sampai delapan minggu setelah rilis beta pada 1 Desember 2026, tetapi itu rencana, bukan jaminan.

- Versi yang dipakai dikunci oleh `Cargo.lock`. Jangan menjalankan `cargo update` atau menaikkan versi framework tanpa persetujuan, dan baca panduan upgrade resmi lebih dulu.
- Pengetahuan agent tentang framework ini bisa kurang atau keliru karena barunya. Sebelum menulis kode yang memakai API framework, baca dokumentasi yang dibundel di dalam crate framework (sesuai versi di `Cargo.lock`) dan dokumentasi resmi di `laravel.com/rust/docs`. Jangan mengarang nama fungsi, atribut, atau perintah.
- Aplikasi baru dari `laravel new` membawa `AGENTS.md` dan `CLAUDE.md` bawaan beserta skill framework. Aturan bawaan itu tetap berlaku, dan bila bertentangan dengan file ini, aturan di file ini yang dipakai.

## Aturan kerja

1. Ikuti alur SDLC di `README.md`: `intent.md` → `spec.md` → `plan.md` → test & kode → review (`REVIEW.md`).
2. Jangan menulis kode sebelum `intent.md`, `spec.md`, dan `plan.md` fitur tersebut disetujui.
3. Tulis test dari kriteria penerimaan di `spec.md` lebih dulu, pastikan gagal, lalu implementasikan kode sampai test lulus. Jangan mengubah test supaya lulus.
4. Baca `lessons.md` sebelum menyelidiki bug baru.
5. Jangan commit rahasia (`.env`, `APP_KEY`, API key, kredensial, password).
6. Sebelum menyatakan pekerjaan selesai, jalankan: `cargo fmt --all`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, dan `npm run check`. Semuanya harus bersih.
7. Penanganan error: ikuti pola error dan respons bawaan framework, kembalikan `Result`, dan jangan menelan error secara diam-diam.
8. Setiap handler yang membaca atau mengubah data milik peran tertentu wajib memeriksa hak akses di server lewat policy atau middleware, bukan hanya menyembunyikan menu di UI.
9. Aksi sensitif (ubah hak akses, hapus data, tutup buku periode, restore backup, akses arsip terbatas, keputusan persetujuan akun) wajib menulis catatan ke audit trail, misalnya lewat event dan listener.
10. Waktu disimpan dalam UTC dan ditampilkan dalam WIB. Teks yang tampil ke pengguna memakai bahasa Indonesia.
11. Satu migrasi per perubahan skema, bernama berurutan, dan bisa dijalankan dari basis data kosong. Migrasi yang sudah di-merge tidak boleh diedit, tambahkan migrasi baru.
12. Tambah dependensi baru (crate maupun paket npm) hanya setelah disebut di `plan.md` dan disetujui.
13. Validasi semua input di server dengan mekanisme validasi bawaan framework. Validasi di React hanya pelengkap untuk kenyamanan pengguna.
14. Autentikasi, sesi, cookie, dan CSRF memakai fitur bawaan framework. Jangan membuat mekanisme sendiri. Hash password memakai fasilitas bawaan framework.
15. UI mengikuti desain Figma: tema Dark dan Light, sidebar Expanded dan Collapsed, serta layout Desktop, Tablet, dan Mobile. Warna dan jarak memakai token Tailwind, bukan nilai hard-coded.
16. Pastikan `APP_ENV=production` dan `APP_DEBUG=false` di lingkungan produksi.

## Batasan yang dilarang

- `unwrap()`, `expect()`, `panic!`, dan `todo!` di kode Rust non-test. Di test dan di inisialisasi awal aplikasi, `expect()` dengan pesan jelas masih boleh.
- Blok `unsafe`, kecuali ada persetujuan tertulis di `plan.md`.
- Menyusun query SQL dengan penggabungan string. Pakai query berparameter.
- Menyimpan password sebagai teks biasa.
- Mencatat data sensitif (password, token, isi dokumen arsip) ke log.
- Mengedit migrasi yang sudah di-merge.
- Menjalankan `cargo update` atau menaikkan versi framework tanpa persetujuan.
- Memakai tipe `any` atau `@ts-ignore` di TypeScript tanpa alasan tertulis di komentar.
- Menyimpan token atau data sesi di `localStorage` atau `sessionStorage`.
- Memakai `dangerouslySetInnerHTML` pada konten yang berasal dari pengguna.
- Menambah dependensi tanpa persetujuan, atau memakai paket yang tidak dirawat lagi.
