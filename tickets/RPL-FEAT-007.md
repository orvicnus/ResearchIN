# RPL-FEAT-007 — Dashboard Nuxt 4 dan riwayat laporan

## Identitas

- Ticket ID: RPL-FEAT-007
- Title: Dashboard Nuxt 4 dan riwayat laporan
- Type: Feature
- Priority: P1
- Status: Backlog
- Phase: 4

## Objective

Memudahkan pengguna mengelola topik dan membaca laporan.

## Background

API stabil menjadi batas integrasi UI.

## Technical requirements

Seluruh label, navigasi, validasi form dan pesan loading/empty/error buatan dashboard berbahasa Inggris saja (NFR-08). Tidak perlu language selector. Metadata dan input pengguna ditampilkan dalam bahasa aslinya.

Nuxt 4/Vue 3; form topics, report list/detail; API composable; sumber aman; tidak ada key di frontend.

## Dependencies

RPL-FEAT-006.

## Implementation tasks

Pecah page layout → fetch composable → list/detail → topic form → empty/loading/error; verifikasi setup versi resmi.

## Acceptance criteria

Riwayat dan sumber tampil; seluruh teks buatan UI berbahasa Inggris; topik dapat diubah/nonaktif; backend error bukan empty palsu; HTML tidak dieksekusi.

## Test scenarios

API down, kosong, metadata null, Markdown berbahaya, form invalid, refresh detail.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

