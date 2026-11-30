# Backlog — ResearchPilot AI

Baseline 24 November 2026; pembaruan setup 30 November 2026. Status: `Backlog → Ready → In Progress → In Review → Done`. P0 = fondasi/penghalang; P1 = kebutuhan MVP. Implementasi fitur dikerjakan pengembang. Setup CH-001 dieksekusi agen atas instruksi eksplisit pengguna dan seluruh pemeriksaan teknis lulus; status In Review menunggu persetujuan. RPL-FEAT-001 tetap Backlog sampai review CH-001 dan DOC-001 selesai.

| Phase | Ticket | Pekerjaan | Prioritas | Status |
|---|---|---|---|---|
| 0 | [RPL-CH-001](RPL-CH-001.md) | Persiapan repository dan environment Python | P0 | Done |
| 0 | [RPL-DOC-001](RPL-DOC-001.md) | Review baseline spesifikasi Phase 0 | P0 | In Review |
| 1 | [RPL-FEAT-001](RPL-FEAT-001.md) | Search Scholarly Works via OpenAlex | P1 | Backlog |
| 1 | [RPL-FEAT-002](RPL-FEAT-002.md) | Normalisasi metadata, abstrak dan deduplikasi | P1 | Backlog |
| 2 | [RPL-FEAT-003](RPL-FEAT-003.md) | Ringkasan abstrak melalui AI lokal | P1 | Backlog |
| 2 | [RPL-FEAT-004](RPL-FEAT-004.md) | Render laporan Markdown dari snapshot | P1 | Backlog |
| 3 | [RPL-FEAT-005](RPL-FEAT-005.md) | Persistence MongoDB dan integritas laporan | P1 | Backlog |
| 3 | [RPL-FEAT-006](RPL-FEAT-006.md) | REST API lokal dan pengelolaan topik | P1 | Backlog |
| 4 | [RPL-FEAT-007](RPL-FEAT-007.md) | Dashboard Nuxt 4 dan riwayat laporan | P1 | Backlog |
| 5 | [RPL-FEAT-008](RPL-FEAT-008.md) | Orkestrasi pipeline harian dan recovery | P1 | Backlog |
| 5 | [RPL-FEAT-009](RPL-FEAT-009.md) | Notifikasi Windows setelah report tersimpan | P1 | Backlog |
| 5 | [RPL-TEST-001](RPL-TEST-001.md) | Acceptance MVP lintas komponen | P1 | Backlog |

## Urutan pengembangan

Verifikasi ulang CH-001 pada 30 November 2026: environment Python dan lock file kembali lulus pemeriksaan tanpa instalasi ulang. Status In Review yang sudah ada dipertahankan; seluruh operasi Git/GitHub kini dilakukan pengguna secara manual. Verifikasi Git terbaru dan persetujuan Done masih menunggu pengguna; command read-only disediakan di tiket. RPL-FEAT-001 belum dimulai.

Revisi requirement 29 November 2026: bahasa Inggris saja untuk seluruh teks buatan aplikasi (NFR-08, ADR-013), diuji melalui AT-08. Berlaku pada CLI FEAT-001/008, AI FEAT-003, report FEAT-004, API FEAT-006, UI FEAT-007 dan toast FEAT-009. Metadata/abstrak sumber dan input pengguna tetap asli. Tidak menambah fitur multibahasa; status tiket tidak berubah karena revisi dokumentasi ini.

0. Review spesifikasi dan setup Git/Python. Setup CH-001 melewati Ready → In Progress → In Review pada 30 November 2026; bukti tersedia di tiket. Persetujuan Done untuk CH-001 dan DOC-001 belum diberikan.
1. FEAT-001: HTTP/JSON/terminal. FEAT-002: schema, metadata, abstrak dan dedup.
2. FEAT-003: AI lokal dan benchmark. FEAT-004: laporan Markdown.
3. FEAT-005: MongoDB. FEAT-006: FastAPI. Laporan yang disimpan menjadi fondasi UI.
4. FEAT-007: Nuxt/Vue, daftar/detail dan pengaturan topik.
5. FEAT-008: scheduler/orchestration. FEAT-009: toast. TEST-001: acceptance menyeluruh; pengujian tiap fitur tetap dilakukan sejak fase awal.
6. Opsional, belum menjadi tiket Ready: Docker, performance lanjutan, testing tambahan, Redis/Celery/vector search hanya bila kebutuhan terukur dan ADR membenarkan. Tidak diperlukan untuk menyelesaikan MVP.

## Pengelolaan

Tiket Phase 2–5 adalah paket backlog yang harus dipecah menjadi latihan kecil sebelum Ready. Jangan mengerjakan seluruh roadmap sekaligus. Bug baru memakai `RPL-BUG-001` dan seterusnya setelah ada masalah nyata; tidak membuat bug fiktif. Nomor unik per type. Tidak ada deadline buatan. Bukti tes dan keputusan review ditulis di tiket, bukan hanya status di tabel.

