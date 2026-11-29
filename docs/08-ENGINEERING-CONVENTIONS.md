# 08 — Konvensi Engineering dan Mentoring

## Pembagian peran

Pengembang menulis kode, menjalankan perintah aplikasi/tes, dan melakukan commit/push. Mentor boleh membuat spesifikasi dan melakukan inspeksi/review; implementasi fitur hanya atas permintaan eksplisit. Jangan menghapus atau menimpa file penting tanpa persetujuan. Dokumen dibuat terutama dalam bahasa Indonesia.

## Siklus tiket

Konvensi bahasa produk (revisi 29 November 2026): seluruh teks buatan aplikasi menggunakan bahasa Inggris saja, sesuai NFR-08 dan ADR-013. Dokumentasi/penjelasan mentor tetap Indonesia; contoh literal pesan aplikasi menggunakan Inggris. Metadata/abstrak sumber dan input pengguna tidak diterjemahkan otomatis.

`Backlog → Ready → In Progress → In Review → Done`.

Ready berarti scope, acceptance criteria dan dependensi sudah jelas/terpenuhi. Saat dipilih, mentor menjelaskan tujuan, konsep dasar, library, alur, file/fungsi dan pseudocode seperlunya. Pengembang mengimplementasikan. Review memeriksa perilaku, error handling dan pemahaman, lalu merekomendasikan tes relevan. Done membutuhkan bukti, bukan sekadar file sudah dibuat.

## Git

Repository belum diinisialisasi. Pengembang melakukan setup dalam RPL-CH-001 setelah meninjau berkas. Branch dokumentasi: `docs/RPL-DOC-001-phase-0`. Branch coding pertama: `feat/RPL-FEAT-001-openalex-client`. Bug memakai `fix/RPL-BUG-NNN-description`. Branch utama `main`.

Sebelum commit: periksa diff, secret, acceptance criteria, test evidence dan dokumen terdampak. Pesan usulan Phase 0: `docs(RPL-DOC-001): define Phase 0 specifications and learning backlog`. Pesan usulan tiket pertama: `feat(RPL-FEAT-001): retrieve and display OpenAlex works`. Mentor menunggu persetujuan sebelum commit dan tidak push otomatis.

## Kode dan konfigurasi

- Python snake_case, class PascalCase; nama fungsi menjelaskan aksi; type hints di batas modul. Vue component PascalCase, JavaScript camelCase; kontrak JSON snake_case.
- Fungsi HTTP, normalisasi, domain dan presentation dipisahkan ketika kompleksitas muncul; latihan awal boleh satu file berisi fungsi kecil.
- Jangan menambah framework hanya untuk menyembunyikan konsep dasar. Mulai sinkron, pahami exception dan resource cleanup.
- `.env.example` hanya contoh. Phase 1 baca environment proses lewat standard library. Jangan menganggap `.env` dimuat otomatis; loader akan diputuskan saat konfigurasi terpusat dibutuhkan.
- Jangan mencetak key, header, credential URI atau response mentah yang sensitif. Tidak menyimpan secret dalam fixture, screenshot atau chat.
- Dependency minimal, versi dipilih saat setup lalu dicatat/dikunci. Tidak memasang seluruh stack untuk tiket pertama.
- README menyatakan status aktual. Perubahan field/status/default harus diperbarui pada PRD, API, data model, tests dan tiket terkait bersama-sama.

## Template tiket wajib

ID, title, type, priority, status, objective, background, technical requirements, dependencies, implementation tasks, acceptance criteria, test scenarios, Definition of Done. Tambahkan bukti review/test ketika tersedia. Prioritas P0 = penghalang dasar, P1 = MVP, P2 = opsional. Estimasi waktu bukan janji; pecah pekerjaan yang terlalu besar sebelum Ready.
