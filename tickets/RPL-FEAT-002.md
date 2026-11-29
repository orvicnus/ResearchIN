# RPL-FEAT-002 — Normalisasi metadata, abstrak dan deduplikasi

## Identitas

- Ticket ID: RPL-FEAT-002
- Title: Normalisasi metadata, abstrak dan deduplikasi
- Type: Feature
- Priority: P1
- Status: Backlog
- Phase: 1

## Objective

Mengubah hasil provider menjadi kandidat analisis terpercaya.

## Background

Data provider memiliki null, inverted index dan duplikasi.

## Technical requirements

Pydantic v2 untuk Work; window tanggal sesuai topik; max 10; normalisasi DOI; rekonstruksi posisi; missing/invalid eksplisit.

## Dependencies

RPL-FEAT-001.

## Implementation tasks

Pecah latihan: nullable schema → normalizer → inverted index → dedup ID/DOI → filter window; siapkan fixture sintetis.

## Acceptance criteria

Hasil deterministic; tidak ada kata/metadata ciptaan; ID/DOI berulang tidak menambah kandidat; field optional aman.

## Test scenarios

Null, posisi acak/gap/bentrok, duplicate DOI, judul sama ID berbeda, boundary tanggal.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

