# RPL-CH-001 — Persiapan repository dan environment Python

## Identitas

- Ticket ID: RPL-CH-001
- Title: Persiapan repository dan environment Python
- Type: Chore
- Priority: P0
- Status: Ready
- Phase: 0

## Objective

Menyiapkan alat belajar tanpa memasang seluruh stack.

## Background

Workspace kosong dan belum memiliki Git.

## Technical requirements

Inventaris Python/Git/PowerShell; tentukan versi Python dari dokumentasi resmi saat setup; gunakan virtual environment; pasang hanya httpx dan pytest; pengguna menjalankan semua perintah.

## Dependencies

README dan konvensi telah tersedia; review pengguna diperlukan.

## Implementation tasks

Review dokumen dan .gitignore; inisialisasi Git oleh pengguna; buat environment; catat versi terpilih dan dependency lock; pastikan secret terabaikan.

## Acceptance criteria

Python dan Git dapat dijalankan; httpx dapat diimpor; .env tidak masuk staging; tidak ada dependency AI/web yang dipasang.

## Test scenarios

Periksa interpreter environment, impor httpx, dan git status/ignore menggunakan file dummy tanpa secret asli.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

