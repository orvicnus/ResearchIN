# RPL-FEAT-004 — Render laporan Markdown dari snapshot

## Identitas

- Ticket ID: RPL-FEAT-004
- Title: Render laporan Markdown dari snapshot
- Type: Feature
- Priority: P1
- Status: Backlog
- Phase: 2

## Objective

Membuat laporan berbahasa Inggris yang bisa dibaca dan ditelusuri.

## Background

Hasil AI perlu digabung dengan sumber secara deterministik.

## Technical requirements

Template judul, heading, label, keterangan status dan disclaimer laporan berbahasa Inggris saja (NFR-08). Metadata/snapshot sumber dan nama topik pengguna tetap asli. Disclaimer wajib: “Analysis is based on abstracts only; full texts were not analyzed.”

Report/ReportEntry sesuai data model; abstract_only; sumber dari metadata; status skipped/failed tampil; renderer dapat bekerja tanpa DB pada fase latihan.

## Dependencies

RPL-FEAT-003.

## Implementation tasks

Rancang report builder → renderer pure → fixture report kosong/parsial/normal; ekspor manual lokal untuk latihan.

## Acceptance criteria

Semua sumber ditautkan; label batas abstrak Inggris selalu tampil; seluruh teks buatan renderer berbahasa Inggris; tidak ada link ciptaan AI.

## Test scenarios

Snapshot berubah vs work baru, karakter Markdown, empty/partial report, batas ukuran.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

