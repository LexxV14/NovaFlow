# Rancangan

Dokumentasi rancangan sistem **NovaFlow**. Kalau rancangan berubah, ganti filenya dengan nama yang sama.

## Use case

Simpan di `design/use-case/`. Satu file per diagram.

| File | Isi |
| --- | --- |
| `uc0-overview.png` | Overview |
| `uc1-autentikasi-keanggotaan.png` | Autentikasi & Keanggotaan |
| `uc2-kegiatan-absensi.png` | Kegiatan & Absensi |
| `uc3-keuangan-kearsipan.png` | Keuangan & Kearsipan |
| `uc4-persuratan-komunikasi.png` | Persuratan & Komunikasi |
| `uc5-dashboard-sistem.png` | Dashboard & Sistem |
| `uc6-penambahan-modul-1-4.png` | Penambahan Modul 1-4 |
| `uc7-penambahan-modul-5-10.png` | Penambahan Modul 5-10 |

## Architecture

Simpan di `design/architecture/` dengan nama `architecture.png`.

![Architecture](architecture/architecture.png)

## ERD

Simpan di `design/erd/` dengan nama `erd.png`.

![ERD](erd/erd.png)

## Mockup

Mockup dibuat dan dikelola langsung di Figma, bukan sebagai gambar di folder ini. Setiap layar dirujuk lewat node-id frame-nya. Kalau satu fitur perlu bukti tertulis, ekspor layar itu ke `design/mockup/` dengan penomoran berurutan, misalnya `01-admin-dashboard.png`.

File Figma: <https://www.figma.com/design/NOSLrLMOtGJfpBhgWJFemg/RPL>

**Cara membuka frame dari node-id:** ganti tanda `:` menjadi `-`, lalu tambahkan ke link di atas sebagai `?node-id=`. Contoh: `332:128` menjadi `https://www.figma.com/design/NOSLrLMOtGJfpBhgWJFemg/RPL?node-id=332-128`.

Tabel berisi layar Desktop dengan sidebar Expanded. Varian lain ada di Figma dengan pola nama yang sama dan tinggal dicari:

| Varian | Cara menemukan |
| --- | --- |
| Sidebar Collapsed | nama frame berakhiran atau memuat `Collapsed` |
| Tablet | nama frame memuat `Tablet` (lebar 834) |
| Mobile | nama frame memuat `Mobile` (lebar 390), tersedia juga di section `Mobile App` |
| Popup aksi dan toast | section `Overlay · Popup Aksi` (node `1117:19975`) |

Total ada 889 frame (446 layar unik termasuk semua varian). Tabel di bawah memuat 116 layar utama dan tab.

| No | Role | Layar | Dark | Light |
| --- | --- | --- | --- | --- |
| 1 | Publik | Masuk | `372:238` | `372:679` |
| 2 | Publik | Daftar Akun | `916:10114` | `916:10242` |
| 3 | Publik | Lupa Kata Sandi | `917:10114` | `917:10215` |
| 4 | Publik | Buat Kata Sandi Baru | `922:10114` | `922:10228` |
| 5 | Publik | Masuk Gagal | `925:10114` | `925:10216` |
| 6 | Publik | Daftar Gagal | `925:10320` | `925:10435` |
| 7 | Publik | Email Tidak Ditemukan | `925:10552` | `925:10637` |
| 8 | Publik | Popup Pendaftaran Terkirim | `921:10117` | `921:10336` |
| 9 | Publik | Popup Email Terkirim | `921:10240` | `921:10459` |
| 10 | Publik | Popup Kode Verifikasi | `928:10433` | `928:10588` |
| 11 | Publik | Popup Email Terverifikasi | `927:10425` | `927:10545` |
| 12 | Publik | Popup Kata Sandi Diperbarui | `922:10343` | `922:10447` |
| 13 | Publik | Pendaftaran Event Publik | `393:268` | `393:769` |
| 14 | Publik | Konfirmasi Pendaftaran Event | `560:323` | `560:552` |
| 15 | Admin | Dashboard | `332:128` | `332:512` |
| 16 | Admin | Akun & Hak Akses: Hak Akses Role (utama) | `371:1397` | `371:2016` |
| 17 | Admin | Akun & Hak Akses: Tab 1 Registrasi & Verifikasi | `625:323` | `626:533` |
| 18 | Admin | Akun & Hak Akses: Tab 2 Profil | `625:871` | `626:1081` |
| 19 | Admin | Akun & Hak Akses: Tab 3 Reset Password | `625:1344` | `626:1554` |
| 20 | Admin | Akun & Hak Akses: Tab 4 Blokir Akun | `625:1877` | `626:2087` |
| 21 | Admin | Keanggotaan: Data Anggota (utama) | `713:1548` | `713:2468` |
| 22 | Admin | Kearsipan: Cari & Filter (utama) | `713:2019` | `713:2935` |
| 23 | Admin | Sistem: Log Aktivitas (utama) | `371:2624` | `371:3220` |
| 24 | Admin | Sistem: Tab 1 Backup & Restore | `625:2365` | `626:2575` |
| 25 | Admin | Sistem: Tab 2 Pengaturan Sistem & Periode | `625:2865` | `626:3075` |
| 26 | Admin | Sistem: Tab 4 Data Master | `1003:28479` | `1003:28903` |
| 27 | Admin | Sistem: Tab 5 Impor Ekspor | `1109:18990` | `1109:19715` |
| 28 | Admin | Sistem: Tab 6 Monitoring | `1111:19427` | `1111:20164` |
| 29 | Ketua | Dashboard | `238:491` | `238:2287` |
| 30 | Ketua | Keanggotaan: Data Anggota (utama) | `338:138` | `339:143` |
| 31 | Ketua | Keanggotaan: Tab 1 Struktur Organisasi | `625:3321` | `626:3531` |
| 32 | Ketua | Keanggotaan: Tab 2 Open Recruitment | `625:3766` | `626:3972` |
| 33 | Ketua | Keanggotaan: Tab 3 Periode & Serah Terima | `625:4275` | `626:4477` |
| 34 | Ketua | Keanggotaan: Tab 4 Data Alumni | `625:4732` | `626:4930` |
| 35 | Ketua | Manajemen Kegiatan: Proposal (utama) | `339:751` | `339:1328` |
| 36 | Ketua | Manajemen Kegiatan: Tab 1 Kalender | `625:5261` | `626:5455` |
| 37 | Ketua | Manajemen Kegiatan: Tab 2 Kepanitiaan & Tugas | `625:5730` | `626:5924` |
| 38 | Ketua | Manajemen Kegiatan: Tab 3 Peserta & Tiket QR | `625:6208` | `626:6402` |
| 39 | Ketua | Manajemen Kegiatan: Tab 4 Feedback | `625:6690` | `626:6884` |
| 40 | Ketua | Manajemen Kegiatan: Tab 5 LPJ | `625:7157` | `626:7351` |
| 41 | Ketua | Absensi & Rapat: Absen QR + Rekap (utama) | `339:1894` | `339:2485` |
| 42 | Ketua | Absensi & Rapat: Tab 1 Jadwal & Undangan | `625:7574` | `626:7768` |
| 43 | Ketua | Absensi & Rapat: Tab 2 Pengajuan Izin | `625:8048` | `626:8242` |
| 44 | Ketua | Absensi & Rapat: Tab 3 Notulensi | `625:8518` | `626:8712` |
| 45 | Ketua | Laporan Program Kerja: Progres Divisi (utama) | `371:208` | `371:808` |
| 46 | Ketua | Laporan Program Kerja: Tab 1 Ekspor PDF / Excel | `625:8981` | `626:9175` |
| 47 | Ketua | Absensi Saya: Absen QR (utama) | `997:19129` | `997:20581` |
| 48 | Ketua | Absensi Saya: Tab 1 Jadwal Rapat | `997:19503` | `997:20955` |
| 49 | Ketua | Absensi Saya: Tab 2 Ajukan Izin | `997:19875` | `997:21327` |
| 50 | Ketua | Absensi Saya: Tab 3 Riwayat Saya | `997:20201` | `997:21653` |
| 51 | Ketua | Iuran Saya (utama) | `997:22033` | `997:23170` |
| 52 | Ketua | Iuran Saya: Tab 1 Riwayat Pembayaran | `997:22432` | `997:23569` |
| 53 | Ketua | Iuran Saya: Tab 2 Transparansi Kas | `997:22813` | `997:23950` |
| 54 | Bendahara | Dashboard | `238:904` | `238:2446` |
| 55 | Bendahara | Keuangan: Buku Kas (utama) | `339:3065` | `339:3642` |
| 56 | Bendahara | Keuangan: Tab 1 Pengajuan Dana & RAB | `625:9361` | `626:9555` |
| 57 | Bendahara | Keuangan: Tab 2 Iuran Anggota | `625:9809` | `626:10003` |
| 58 | Bendahara | Keuangan: Tab 3 Realisasi Anggaran | `625:10298` | `626:10492` |
| 59 | Bendahara | Keuangan: Tab 4 Verifikasi LPJ | `625:10718` | `626:10912` |
| 60 | Bendahara | Keuangan: Tab 5 Laporan | `625:11160` | `626:11354` |
| 61 | Bendahara | Absensi Saya: Absen QR (utama) | `996:13468` | `996:14856` |
| 62 | Bendahara | Absensi Saya: Tab 1 Jadwal Rapat | `996:13826` | `996:15214` |
| 63 | Bendahara | Absensi Saya: Tab 2 Ajukan Izin | `996:14182` | `996:15570` |
| 64 | Bendahara | Absensi Saya: Tab 3 Riwayat Saya | `996:14492` | `996:15880` |
| 65 | Bendahara | Iuran Saya (utama) | `996:16244` | `996:17333` |
| 66 | Bendahara | Iuran Saya: Tab 1 Riwayat Pembayaran | `996:16627` | `996:17716` |
| 67 | Bendahara | Iuran Saya: Tab 2 Transparansi Kas | `996:16992` | `996:18081` |
| 68 | Sekretaris | Dashboard | `238:1293` | `238:2602` |
| 69 | Sekretaris | Persuratan: Surat Masuk (utama) | `340:1381` | `340:1961` |
| 70 | Sekretaris | Persuratan: Tab 1 Surat Keluar | `625:11582` | `626:11776` |
| 71 | Sekretaris | Persuratan: Tab 2 Rekap Bulanan | `625:12052` | `626:12246` |
| 72 | Sekretaris | Persuratan: Tab 3 Template Dokumen | `625:12485` | `626:12679` |
| 73 | Sekretaris | Absensi Saya: Absen QR (utama) | `997:25396` | `997:26784` |
| 74 | Sekretaris | Absensi Saya: Tab 1 Jadwal Rapat | `997:25754` | `997:27142` |
| 75 | Sekretaris | Absensi Saya: Tab 2 Ajukan Izin | `997:26110` | `997:27498` |
| 76 | Sekretaris | Absensi Saya: Tab 3 Riwayat Saya | `997:26420` | `997:27808` |
| 77 | Sekretaris | Iuran Saya (utama) | `997:28172` | `997:29261` |
| 78 | Sekretaris | Iuran Saya: Tab 1 Riwayat Pembayaran | `997:28555` | `997:29644` |
| 79 | Sekretaris | Iuran Saya: Tab 2 Transparansi Kas | `997:28920` | `997:30009` |
| 80 | Anggota | Dashboard | `238:1670` | `238:2752` |
| 81 | Anggota | Absensi Saya: Absen QR (utama) | `375:238` | `375:721` |
| 82 | Anggota | Absensi Saya: Tab 1 Jadwal Rapat | `625:12947` | `626:13141` |
| 83 | Anggota | Absensi Saya: Tab 2 Ajukan Izin | `625:13329` | `626:13523` |
| 84 | Anggota | Absensi Saya: Tab 3 Riwayat Saya | `625:13665` | `626:13859` |
| 85 | Anggota | Event & Pendaftaran: Event Mendatang (utama) | `380:268` | `380:759` |
| 86 | Anggota | Event & Pendaftaran: Tab 1 Pendaftaran Saya | `625:14055` | `626:14249` |
| 87 | Anggota | Event & Pendaftaran: Tab 2 Tiket & Check-in | `625:14425` | `626:14619` |
| 88 | Anggota | Event & Pendaftaran: Tab 3 Feedback | `625:14779` | `626:14973` |
| 89 | Anggota | Iuran Saya (utama) | `375:2240` | `375:2749` |
| 90 | Anggota | Iuran Saya: Tab 1 Riwayat Pembayaran | `625:15173` | `626:15367` |
| 91 | Anggota | Iuran Saya: Tab 2 Transparansi Kas | `625:15589` | `626:15783` |
| 92 | Semua role | Kearsipan: Cari & Filter (utama) | `340:178` | `340:785` |
| 93 | Semua role | Kearsipan: Tab 1 Unggah & Klasifikasi | `625:15981` | `626:16175` |
| 94 | Semua role | Kearsipan: Tab 2 Akses per Role | `625:16425` | `626:16619` |
| 95 | Semua role | Kearsipan: Tab 3 Masa Retensi | `625:16939` | `626:17133` |
| 96 | Semua role | Kearsipan: Tab 4 Log Akses | `625:17424` | `626:17618` |
| 97 | Semua role | Komunikasi: Task Board (utama) | `340:2530` | `340:3067` |
| 98 | Semua role | Komunikasi: Tab 1 Pengumuman & Notifikasi | `625:17900` | `626:18094` |
| 99 | Semua role | Komunikasi: Tab 2 Polling & Voting | `625:18280` | `626:18474` |
| 100 | Semua role | Komunikasi: Tab 3 Saran & Pengaduan | `625:18663` | `626:18857` |
| 101 | Semua role | Alur popup 1: Konfirmasi | `717:1710` | `717:2431` |
| 102 | Semua role | Alur popup 2: Loading | `717:1894` | `717:2615` |
| 103 | Semua role | Alur popup 3: Berhasil | `717:2066` | `717:2787` |
| 104 | Semua role | Alur popup 4: Gagal | `717:2247` | `717:2968` |
| 105 | Semua role | Overlay Notifikasi (lebar 1633) | `1113:19528` | `1113:19591` |
| 106 | Semua role | Overlay Menu Akun (1633, atas) | `1116:20132` | `1116:20158` |
| 107 | Semua role | Overlay Menu Akun (1633, bawah) | `1116:20145` | `1116:20171` |
| 108 | Mobile App | Publik: Masuk | `578:325` | `578:550` |
| 109 | Mobile App | Publik: Detail Event | `578:365` | `578:590` |
| 110 | Mobile App | Publik: Form Pendaftaran | `578:422` | `578:647` |
| 111 | Mobile App | Publik: Konfirmasi & Tiket | `578:504` | `578:729` |
| 112 | Mobile App | Anggota: Dashboard | `579:324` | `579:777` |
| 113 | Mobile App | Anggota: Absen QR | `579:449` | `579:902` |
| 114 | Mobile App | Anggota: Event | `579:506` | `579:959` |
| 115 | Mobile App | Anggota: Iuran Saya | `579:600` | `579:1053` |
| 116 | Mobile App | Anggota: Menu | `579:689` | `579:1142` |

## Sequence

Simpan di `design/sequence/` dengan penomoran berurutan: `NN-nama-alur.png`, misalnya `01-register.png` dan `73-impor-ekspor-data-massal.png`. Nomor `NN` adalah urutan 01 sampai 73, sedangkan nomor use case-nya (1.1 sampai 10.5) ada di kolom Alur.

Total ada 73 diagram, mengikuti halaman `SD` di file draw.io (Modul 1 sampai Modul 10).

| No | Alur | File |
| --- | --- | --- |
| 1 | 1.1 Register | `01-register.png` |
| 2 | 1.2 Login | `02-login.png` |
| 3 | 1.3 Logout | `03-logout.png` |
| 4 | 1.4 Lupa & Reset Password | `04-lupa-reset-password.png` |
| 5 | 1.5 Manajemen Profil | `05-manajemen-profil.png` |
| 6 | 1.6 Blokir Login | `06-blokir-login.png` |
| 7 | 1.7 Hak Akses Role | `07-hak-akses-role.png` |
| 8 | 1.8 Kelola Akun Pengguna | `08-kelola-akun-pengguna.png` |
| 9 | 2.1 Data Anggota | `09-data-anggota.png` |
| 10 | 2.2 Struktur Organisasi | `10-struktur-organisasi.png` |
| 11 | 2.3 Open Recruitment | `11-open-recruitment.png` |
| 12 | 2.4 Periode & Serah Terima | `12-periode-serah-terima.png` |
| 13 | 2.5 Data Alumni | `13-data-alumni.png` |
| 14 | 2.6 Kelola Data Master | `14-kelola-data-master.png` |
| 15 | 2.7 Pantau Status Pendaftaran & Daftar Ulang | `15-pantau-status-pendaftaran-daftar-ulang.png` |
| 16 | 2.8 Lihat Struktur & Direktori Pengurus | `16-lihat-struktur-direktori-pengurus.png` |
| 17 | 2.9 Kelola Profil Alumni | `17-kelola-profil-alumni.png` |
| 18 | 2.10 Lihat Direktori & Undangan Alumni | `18-lihat-direktori-undangan-alumni.png` |
| 19 | 3.1 Pengajuan Proposal | `19-pengajuan-proposal.png` |
| 20 | 3.2 Approval Berjenjang | `20-approval-berjenjang.png` |
| 21 | 3.3 Status Proposal | `21-status-proposal.png` |
| 22 | 3.4 Kalender Kegiatan | `22-kalender-kegiatan.png` |
| 23 | 3.5 Kepanitiaan | `23-kepanitiaan.png` |
| 24 | 3.6 Peserta, Tiket QR, Check-in | `24-peserta-tiket-qr-check-in.png` |
| 25 | 3.7 Feedback Peserta | `25-feedback-peserta.png` |
| 26 | 3.8 LPJ Kegiatan | `26-lpj-kegiatan.png` |
| 27 | 3.9 Setujui Proposal Tingkat Divisi | `27-setujui-proposal-tingkat-divisi.png` |
| 28 | 3.10 Beri Catatan Bimbingan | `28-beri-catatan-bimbingan.png` |
| 29 | 4.1 Jadwal & Undangan Rapat | `29-jadwal-undangan-rapat.png` |
| 30 | 4.2 QR Absensi Dinamis | `30-qr-absensi-dinamis.png` |
| 31 | 4.3 Pengajuan Izin | `31-pengajuan-izin.png` |
| 32 | 4.4 Rekap Kehadiran | `32-rekap-kehadiran.png` |
| 33 | 4.5 Notulensi Rapat | `33-notulensi-rapat.png` |
| 34 | 4.6 Lihat Rekap Kehadiran Pribadi | `34-lihat-rekap-kehadiran-pribadi.png` |
| 35 | 4.7 Koreksi Absensi Manual | `35-koreksi-absensi-manual.png` |
| 36 | 4.8 Konfirmasi Kehadiran Undangan Rapat | `36-konfirmasi-kehadiran-undangan-rapat.png` |
| 37 | 5.1 Kas Masuk & Keluar | `37-kas-masuk-keluar.png` |
| 38 | 5.2 Pengajuan Dana & RAB | `38-pengajuan-dana-rab.png` |
| 39 | 5.3 Iuran Anggota | `39-iuran-anggota.png` |
| 40 | 5.4 Realisasi vs Anggaran | `40-realisasi-vs-anggaran.png` |
| 41 | 5.5 Verifikasi LPJ | `41-verifikasi-lpj.png` |
| 42 | 5.6 Laporan Keuangan | `42-laporan-keuangan.png` |
| 43 | 5.7 Rekonsiliasi & Tutup Buku Periode | `43-rekonsiliasi-tutup-buku-periode.png` |
| 44 | 5.8 Kelola Sponsor & Donasi | `44-kelola-sponsor-donasi.png` |
| 45 | 5.9 Lihat Riwayat & Unggah Bukti Iuran | `45-lihat-riwayat-unggah-bukti-iuran.png` |
| 46 | 6.1 Upload Dokumen | `46-upload-dokumen.png` |
| 47 | 6.2 Pencarian Arsip | `47-pencarian-arsip.png` |
| 48 | 6.3 Pembatasan Akses | `48-pembatasan-akses.png` |
| 49 | 6.4 Masa Retensi | `49-masa-retensi.png` |
| 50 | 6.5 Log Akses Dokumen | `50-log-akses-dokumen.png` |
| 51 | 7.1 Surat Masuk | `51-surat-masuk.png` |
| 52 | 7.2 Surat Keluar | `52-surat-keluar.png` |
| 53 | 7.3 Rekap Surat | `53-rekap-surat.png` |
| 54 | 7.4 Template Dokumen | `54-template-dokumen.png` |
| 55 | 7.5 Beri Disposisi Surat Masuk | `55-beri-disposisi-surat-masuk.png` |
| 56 | 8.1 Pengumuman & Notifikasi | `56-pengumuman-notifikasi.png` |
| 57 | 8.2 Task Board | `57-task-board.png` |
| 58 | 8.3 Polling & Voting | `58-polling-voting.png` |
| 59 | 8.4 Saran & Pengaduan | `59-saran-pengaduan.png` |
| 60 | 8.5 Lihat Pusat Notifikasi | `60-lihat-pusat-notifikasi.png` |
| 61 | 8.6 Tanggapi Saran & Pengaduan | `61-tanggapi-saran-pengaduan.png` |
| 62 | 8.7 Kelola Penugasan Divisi | `62-kelola-penugasan-divisi.png` |
| 63 | 9.1 Dashboard per Role | `63-dashboard-per-role.png` |
| 64 | 9.2 Laporan Kinerja | `64-laporan-kinerja.png` |
| 65 | 9.3 Poin & Sertifikat | `65-poin-sertifikat.png` |
| 66 | 9.4 Ekspor Laporan | `66-ekspor-laporan.png` |
| 67 | 9.5 Tetapkan Program Kerja & Target Periode | `67-tetapkan-program-kerja-target-periode.png` |
| 68 | 9.6 Lihat Laporan Pembinaan | `68-lihat-laporan-pembinaan.png` |
| 69 | 10.1 Audit Trail | `69-audit-trail.png` |
| 70 | 10.2 Backup & Restore | `70-backup-restore.png` |
| 71 | 10.3 Pengaturan Sistem | `71-pengaturan-sistem.png` |
| 72 | 10.4 Pantau Kesehatan Sistem & Sesi Aktif | `72-pantau-kesehatan-sistem-sesi-aktif.png` |
| 73 | 10.5 Impor & Ekspor Data Massal | `73-impor-ekspor-data-massal.png` |

## Figma

File desain asli: <https://www.figma.com/design/NOSLrLMOtGJfpBhgWJFemg/RPL>

Mockup mengacu langsung ke frame di Figma, jadi tabel Mockup di atas ikut berlaku kalau desain berubah. Kalau sebuah frame diganti dengan salinan baru, node-id-nya berubah dan linknya harus diperbarui.
