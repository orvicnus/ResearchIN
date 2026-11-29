# RPL-FEAT-006 — REST API lokal dan pengelolaan topik

## Identitas

- Ticket ID: RPL-FEAT-006
- Title: REST API lokal dan pengelolaan topik
- Type: Feature
- Priority: P1
- Status: Backlog
- Phase: 3

## Objective

Menyediakan kontrak dashboard yang tervalidasi.

## Background

Persistence diakses melalui service yang bisa diuji.

## Technical requirements

Seluruh pesan error buatan API berbahasa Inggris saja (NFR-08); contoh validation error: `Query must not be empty.` Input pengguna dan metadata sumber tidak diterjemahkan otomatis.

Seluruh endpoint 03-API-SPEC; satu worker; loopback; CORS allowlist; Origin/Host guards; error envelope.

## Dependencies

RPL-FEAT-005.

## Implementation tasks

Pecah health → topics → works/report detail → pagination/markdown → errors/guards; dokumentasikan OpenAPI aktual.

## Acceptance criteria

Endpoint/status/schema sesuai spesifikasi; pesan buatan API berbahasa Inggris pada semua jalur error; batas 3 topik aktif; tidak menjalankan inference dalam HTTP request.

## Test scenarios

Strict validation, 404/409/415/422/503, concurrent topic changes, pagination dan database outage.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

