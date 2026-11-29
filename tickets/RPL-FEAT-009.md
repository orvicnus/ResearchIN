# RPL-FEAT-009 — Notifikasi Windows setelah report tersimpan

## Identitas

- Ticket ID: RPL-FEAT-009
- Title: Notifikasi Windows setelah report tersimpan
- Type: Feature
- Priority: P1
- Status: Backlog
- Phase: 5

## Objective

Memberi tahu laporan siap tanpa mengorbankan hasil tersimpan.

## Background

Toast merupakan efek tambahan yang bisa gagal karena sesi Windows.

## Technical requirements

Judul dan isi toast buatan aplikasi berbahasa Inggris saja (NFR-08); nama topik pengguna tetap asli. Contoh judul sukses: `Research report ready`.

Windows-Toasts; verifikasi API/setup resmi saat implementasi; sesi interaktif; status notification terpisah.

## Dependencies

RPL-FEAT-008.

## Implementation tasks

Pelajari toast minimal → adapter notifier → integrasi post-save → uji login/logout; tanpa action membuka URL arbitrer.

## Acceptance criteria

Toast sukses/parsial sesuai report dan teks buatan aplikasi berbahasa Inggris; notifikasi gagal tidak mengubah report menjadi failed; error tercatat.

## Test scenarios

Sesi aktif, sesi noninteraktif, library gagal, database save gagal tidak menghasilkan toast sukses.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

