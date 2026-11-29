# RPL-FEAT-008 — Orkestrasi pipeline harian dan recovery

## Identitas

- Ticket ID: RPL-FEAT-008
- Title: Orkestrasi pipeline harian dan recovery
- Type: Feature
- Priority: P1
- Status: Backlog
- Phase: 5

## Objective

Menjalankan service yang sudah diuji melalui CLI dan Task Scheduler.

## Background

Automation dirakit setelah komponen data/AI/persistence stabil.

## Technical requirements

Pesan status/error buatan CLI pipeline dan prosa log aplikasi berbahasa Inggris saja (NFR-08). Kode status dan error tetap mengikuti kontrak yang ada.

Exclusive OS file lock; retry terbatas; tanggal Jakarta; run lifecycle; logging aman; Scheduler tanpa overlap.

## Dependencies

RPL-FEAT-005, RPL-FEAT-006, RPL-FEAT-007.

## Implementation tasks

Pecah CLI manual → lock/recovery → bounded retry → atomic export → konfigurasi Task Scheduler oleh pengguna.

## Acceptance criteria

Rerun report yang sudah ada tidak inference; dua proses tidak overlap; tiga hari aktif teruji; semua failure terlacak.

## Test scenarios

Crash, sleep/missed schedule, dua trigger, budget habis, DB/Ollama down, ekspor gagal.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

