# AGENTS.md — NovaFlow

Aturan proyek yang otomatis dibaca agent sebelum bekerja di repo ini. Ganti bagian bertanda `(isi)` kalau ada keputusan tim yang berbeda.

## Tentang proyek

- **Nama:** NovaFlow
- **Deskripsi:** Sistem informasi manajemen organisasi kampus: keanggotaan, kegiatan, absensi, keuangan, kearsipan, persuratan, dan pelaporan dalam satu platform dengan hak akses per peran. Cakupan perancangan: 10 modul dan 73 use case (lihat `design/` dan `docs/`).
- **Pengguna utama / aktor:** Publik / Calon Anggota, Admin, Ketua & Dosen Pembina, Bendahara, Sekretaris, Anggota & Ketua Divisi, Alumni.

## Teknologi & arsitektur

- **Backend:** Rust (edisi 2021 atau lebih baru, toolchain `stable`), Axum di atas Tokio, `serde` untuk serialisasi. Menyediakan REST API JSON di bawah prefix `/api`.
- **Frontend:** React dengan TypeScript (mode `strict`), dibangun dengan Vite. Routing dengan React Router, data server dengan TanStack Query, styling dengan Tailwind CSS. Paket dikelola dengan `pnpm`.
- **Basis data:** PostgreSQL, diakses dengan SQLx (query ter-cek saat kompilasi, mode offline lewat `.sqlx/`). Migrasi ada di `migrations/`.
- **Kontrak API:** backend mendokumentasikan API dengan OpenAPI (`utoipa`) ke `openapi.json`. Tipe dan klien TypeScript di frontend dibangkitkan dari file itu, bukan ditulis tangan.
- **Struktur folder kode:**

  ```text
  novaflow/
  ├── Cargo.toml            # workspace Rust
  ├── crates/
  │   ├── domain/           # entitas dan aturan bisnis murni, tanpa I/O
  │   ├── db/               # repository SQLx
  │   └── server/           # Axum: router, handler, middleware auth dan RBAC
  ├── web/                  # aplikasi React (Vite)
  │   └── src/
  │       ├── api/          # klien hasil generate dan pembungkus fetch
  │       ├── features/     # satu folder per modul (keanggotaan, kegiatan, ...)
  │       ├── components/   # komponen UI bersama
  │       └── routes/       # halaman dan routing
  ├── migrations/           # migrasi SQL berurutan
  ├── openapi.json          # kontrak API (dibangkitkan dari backend)
  ├── intent/               # intent.md, spec.md, plan.md per fitur
  ├── design/               # diagram UML dan rujukan UI
  └── docs/                 # dokumen pemodelan
  ```

  Ketergantungan antar crate searah: `server` boleh memakai `db` dan `domain`; `db` hanya boleh memakai `domain`; `domain` tidak bergantung pada crate lain di workspace.
- **Perintah build / run:**
  - Basis data lokal: `docker compose up -d db`, lalu `sqlx migrate run`
  - Backend: `cargo run -p server` (default `http://localhost:8080`)
  - Frontend: `pnpm --dir web install`, lalu `pnpm --dir web dev` (Vite mem-proxy `/api` ke backend)
  - Build: `cargo build --workspace` dan `pnpm --dir web build`
  - Bangkitkan ulang klien API: `pnpm --dir web gen:api`
- **Perintah test:**
  - Backend: `cargo test --workspace`
  - Frontend: `pnpm --dir web test` (Vitest dan Testing Library)
- **Perintah lint / format:**
  - Backend format: `cargo fmt --all` (CI memakai `cargo fmt --all -- --check`)
  - Backend lint: `cargo clippy --workspace --all-targets -- -D warnings`
  - Setelah mengubah query SQLx: `cargo sqlx prepare --workspace`
  - Frontend lint dan format: `pnpm --dir web lint` dan `pnpm --dir web format`
  - Frontend tipe: `pnpm --dir web typecheck`

## Aturan kerja

1. Ikuti alur SDLC di `README.md`: `intent.md` → `spec.md` → `plan.md` → test & kode → review (`REVIEW.md`).
2. Jangan menulis kode sebelum `intent.md`, `spec.md`, dan `plan.md` fitur tersebut disetujui.
3. Tulis test dari kriteria penerimaan di `spec.md` lebih dulu, pastikan gagal, lalu implementasikan kode sampai test lulus. Jangan mengubah test supaya lulus.
4. Baca `lessons.md` sebelum menyelidiki bug baru.
5. Jangan commit rahasia (`.env`, API key, kredensial, password).
6. Sebelum menyatakan pekerjaan selesai, jalankan pemeriksaan sesuai bagian yang diubah. Backend: `cargo fmt --all`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`. Frontend: `pnpm --dir web lint`, `pnpm --dir web typecheck`, `pnpm --dir web test`. Semuanya harus bersih.
7. Penanganan error di backend: kembalikan `Result`, definisikan error domain dengan `thiserror`, dan pakai `anyhow` hanya di lapisan paling luar (`main` dan handler). Jangan menelan error secara diam-diam. Error API dikembalikan dalam bentuk JSON seragam dengan kode HTTP yang tepat.
8. Setiap handler yang mengubah atau membaca data milik peran tertentu wajib memeriksa hak akses di server, bukan hanya menyembunyikan menu di UI.
9. Aksi sensitif (ubah hak akses, hapus data, tutup buku periode, restore backup, akses arsip terbatas) wajib menulis catatan ke audit trail.
10. Waktu disimpan dalam UTC (`timestamptz`) dan ditampilkan dalam WIB. Teks yang tampil ke pengguna memakai bahasa Indonesia.
11. Satu migrasi per perubahan skema, bernama berurutan, dan bisa dijalankan dari basis data kosong. Migrasi yang sudah di-merge tidak boleh diedit, tambahkan migrasi baru.
12. Tambah dependensi baru (crate maupun paket npm) hanya setelah disebut di `plan.md` dan disetujui.
13. Perubahan bentuk request atau response API dilakukan di backend lebih dulu, lalu `openapi.json` dan klien di `web/src/api/` dibangkitkan ulang. Jangan menulis tipe respons API secara manual di frontend.
14. Autentikasi memakai cookie `HttpOnly`, `Secure`, dan `SameSite` yang diset backend, disertai perlindungan CSRF. CORS hanya mengizinkan origin frontend yang terdaftar.
15. UI mengikuti desain Figma: tema Dark dan Light, sidebar Expanded dan Collapsed, serta layout Desktop, Tablet, dan Mobile. Warna dan jarak memakai token Tailwind, bukan nilai hard-coded.

## Batasan yang dilarang

- `unwrap()`, `expect()`, `panic!`, dan `todo!` di kode Rust non-test. Di test dan di inisialisasi awal aplikasi, `expect()` dengan pesan jelas masih boleh.
- Blok `unsafe`, kecuali ada persetujuan tertulis di `plan.md`.
- Menyusun query SQL dengan penggabungan string. Pakai query SQLx berparameter.
- Menyimpan password sebagai teks biasa. Pakai hash Argon2.
- Mencatat data sensitif (password, token, isi dokumen arsip) ke log.
- Mengedit migrasi yang sudah di-merge.
- Memakai tipe `any` atau `@ts-ignore` di TypeScript tanpa alasan tertulis di komentar.
- Menyimpan token atau data sesi di `localStorage` atau `sessionStorage`.
- Memakai `dangerouslySetInnerHTML` pada konten yang berasal dari pengguna.
- Memanggil `fetch` langsung dari komponen. Semua panggilan API lewat klien di `web/src/api/` dan hook TanStack Query.
- Menambah dependensi tanpa persetujuan, atau memakai paket yang tidak dirawat lagi.
