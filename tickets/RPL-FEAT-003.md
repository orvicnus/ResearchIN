# RPL-FEAT-003 — Ringkasan abstrak melalui AI lokal

## Identitas

- Ticket ID: RPL-FEAT-003
- Title: Ringkasan abstrak melalui AI lokal
- Type: Feature
- Priority: P1
- Status: Backlog
- Phase: 2

## Objective

Menghasilkan Summary berbahasa Inggris saja yang didukung abstrak.

## Background

Metadata/abstrak tervalidasi menjadi input terbatas bagi LLM.

## Technical requirements

Prompt mewajibkan seluruh field prosa Summary berbahasa Inggris (NFR-08); abstrak input dipertahankan dalam bahasa asli. Validasi schema tidak membuktikan bahasa; review acceptance memeriksanya tanpa menambah language detector wajib.

Ollama Qwen3 4B; satu inference; context awal 4096; schema Summary; timeout 180s; model digest dan prompt version; satu repair maksimal.

## Dependencies

RPL-FEAT-002; inventaris RAM/disk/driver dan runtime oleh pengguna.

## Implementation tasks

Pisahkan latihan setup/benchmark → satu request → prompt → schema validation → failure handling; ukur VRAM/RAM.

## Acceptance criteria

10 abstrak direview terhadap sumber dan bahasa Inggris pada summary_text/methods/findings/limitations; tidak OOM pada konfigurasi yang diterima; abstrak missing/terlalu panjang dilewati; referensi bukan dari model.

## Test scenarios

JSON invalid, keluaran non-Inggris gagal acceptance bahasa saat review, fixture abstrak non-Inggris tetap asli dengan ringkasan Inggris, hallucination review, prompt injection, timeout, OOM, input terlalu panjang.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

Belum ada bukti implementasi atau test aplikasi. Untuk tiket dokumentasi, gunakan audit Phase 0; persetujuan pengguna tetap belum tercatat.

