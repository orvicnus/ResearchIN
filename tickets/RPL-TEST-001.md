# RPL-TEST-001 — Acceptance MVP lintas komponen

## Identitas

- Ticket ID: RPL-TEST-001
- Title: Acceptance MVP lintas komponen
- Type: Testing
- Priority: P1
- Status: Backlog
- Phase: 5

## Objective

Membuktikan alur pengguna dan batas keandalan.

## Background

Unit test saja tidak membuktikan pipeline nyata bekerja.

## Technical requirements

Jalankan AT-01 sampai AT-08; benchmark hardware aktual; pisahkan DB test/real; review manusia. AT-08 memeriksa NFR-08: bahasa Inggris saja pada teks buatan aplikasi, sedangkan metadata/abstrak sumber dan input pengguna tetap asli.

## Dependencies

RPL-FEAT-009; semua unit/integration checks tiap tiket sudah dilakukan.

## Implementation tasks

Kumpulkan bukti tiap fase → uji end-to-end → audit sumber/secret → catat residual limitations.

## Acceptance criteria

Semua acceptance relevan lulus atau scope direvisi eksplisit; laporan tidak mengklaim membaca PDF; seluruh teks buatan aplikasi berbahasa Inggris dan 10 ringkasan direview bahasa serta kesetiaannya terhadap abstrak.

## Test scenarios

Run normal/empty/partial/failure, restart/retry, dashboard, scheduler tiga hari, toast dan provenance.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

