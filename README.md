# ResearchPilot AI

Asisten riset pribadi, local-first, dengan MVP **Level 1 — Abstract Analyzer**. Laporan berbahasa Inggris hanya didasarkan pada abstrak yang tersedia, bukan pembacaan PDF.

Revisi requirement 29 November 2026: seluruh teks yang dihasilkan aplikasi menggunakan bahasa Inggris saja, termasuk ringkasan, laporan, UI, pesan CLI/API dan notifikasi. Metadata, abstrak sumber dan input pengguna dipertahankan apa adanya. Dokumentasi dan komunikasi mentoring tetap berbahasa Indonesia.

Status 24 November 2026: spesifikasi Phase 0 tersedia; aplikasi belum diimplementasikan. Pengembang utama menulis kode, menjalankan aplikasi dan tes, serta melakukan commit/push. Mentor membantu desain, pembelajaran, dan review.

## Navigasi

- [Charter](docs/00-PROJECT-CHARTER.md), [PRD](docs/01-PRD.md), [arsitektur](docs/02-ARCHITECTURE.md).
- [API](docs/03-API-SPEC.md), [data model](docs/04-DATA-MODEL.md), [test plan](docs/05-TEST-PLAN.md).
- [ADR](docs/06-DECISIONS.md), [glosarium](docs/07-GLOSSARY.md), [konvensi](docs/08-ENGINEERING-CONVENTIONS.md).
- [Verifikasi sumber](docs/09-EXTERNAL-SOURCES.md), [audit Phase 0](docs/10-PHASE-0-REVIEW.md).
- [Backlog](tickets/BACKLOG.md), [latihan pertama](tickets/RPL-FEAT-001.md).

## Struktur

```text
ResearchIN/                 # root proyek ResearchPilot AI yang sudah tersedia
├── README.md
├── .gitignore
├── .env.example
├── apps/
│   ├── api/                # placeholder; belum ada kode
│   └── web/                # placeholder; belum ada kode
├── data/                   # data lokal, diabaikan Git
├── reports/                # ekspor lokal, diabaikan Git
├── docs/                   # spesifikasi dan keputusan
└── tickets/                # pekerjaan dan acceptance criteria
```

## Stack dan urutan belajar

Python → httpx + OpenAlex → normalisasi/abstrak → Ollama + Qwen3 4B → PyMongo + MongoDB + FastAPI/Pydantic v2 → Nuxt 4/Vue 3 → Windows Task Scheduler + Windows-Toasts. pytest untuk verifikasi. Docker ditunda ke Phase 6; tidak ada Redis, Celery, vector database atau microservices dalam MVP.

Mulai dari [RPL-CH-001](tickets/RPL-CH-001.md) untuk persiapan lokal dan [RPL-FEAT-001](tickets/RPL-FEAT-001.md) untuk satu pencarian terminal. Belum perlu memasang MongoDB, Ollama atau Node.js untuk latihan pertama. `.env.example` adalah rancangan konfigurasi, bukan loader: Python tidak membaca `.env` secara otomatis.

Prinsip: **No Code Without Specification**. Tidak ada perintah instalasi, Git initialization, commit atau push yang dijalankan pada Phase 0 ini.
