# RPL-FEAT-005 — Persistence MongoDB dan integritas laporan

## Identitas

- Ticket ID: RPL-FEAT-005
- Title: Persistence MongoDB dan integritas laporan
- Type: Feature
- Priority: P1
- Status: Backlog
- Phase: 3

## Objective

Menyimpan metadata dan laporan secara konsisten.

## Background

Hasil lokal perlu tetap tersedia setelah proses berhenti.

## Technical requirements

PyMongo sinkron; empat collections/indexes; run/report recovery; topic/date unique; DTO sesuai 04-DATA-MODEL.

## Dependencies

RPL-FEAT-004.

## Implementation tasks

Pecah latihan koneksi → index → upsert work → simpan report/run → readback → backup/restore test; jangan bangun HTTP dulu.

## Acceptance criteria

Restart mempertahankan data; null DOI tidak konflik; rerun tidak menggandakan laporan; crash recovery lulus.

## Test scenarios

DB down, duplicate race, report tersimpan lalu crash, restore ke database test.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

