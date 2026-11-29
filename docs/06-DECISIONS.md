# 06 — Architecture Decision Records

Tanggal baseline: 24 November 2026. Status **Baseline** berarti pilihan mengikuti permintaan pengguna atau asumsi kerja yang terdokumentasi; **Provisional** memerlukan bukti sebelum implementasi terkait. Perubahan dicatat sebagai ADR baru yang menggantikan keputusan lama.

| ADR | Keputusan / status | Alternatif | Rationale dan konsekuensi |
|---|---|---|---|
| ADR-001 | Modular monolith Python; Baseline | microservices, queue workers | Lebih mudah dipahami dan dijalankan solo; satu pipeline membatasi throughput dengan sengaja |
| ADR-002 | Root tetap ResearchIN; Baseline | subfolder researchpilot-ai | Workspace kosong sudah menjadi lokasi kerja; hindari nested root. Nama produk tetap ResearchPilot AI |
| ADR-003 | FastAPI + Pydantic v2 + PyMongo sinkron; Baseline | Flask, ORM/ODM, driver async | Mengikuti stack dan memudahkan validasi. Route DB sinkron memakai handler sync; jangan memblokir event loop async. Satu worker API untuk MVP |
| ADR-004 | MongoDB lokal empat collections; Baseline | SQLite, cloud DB | Mengikuti baseline pengguna dan data semi-terstruktur; perlu menjalankan service lokal, indexes dan backup. SQLite lebih ringan tetapi bukan stack yang dipilih |
| ADR-005 | OpenAlex via httpx; Baseline | scraping penerbit, banyak provider | Satu adapter teruji lebih sederhana; missing abstract dan kuota provider harus terlihat |
| ADR-006 | Ollama Qwen3 4B quantized, satu inference; Provisional | model lebih besar, cloud API | Mempertahankan AI lokal dan biaya minimal. 6GB VRAM belum membuktikan runtime muat; benchmark sebelum menetapkan konfigurasi final |
| ADR-007 | Windows Task Scheduler + CLI; Baseline | cron Linux, scheduler dalam web app, Celery | Cocok Windows dan tidak memerlukan web server hidup. Laptop tidur/mati dan sesi toast perlu diuji |
| ADR-008 | Nuxt 4 + Vue 3; Baseline | template server, React | Sesuai kurikulum full-stack; frontend ditunda sampai kontrak backend stabil |
| ADR-009 | Snapshot report + unique topic/date; Baseline | report selalu dihitung ulang | Riwayat stabil dan rerun aman. Work dapat muncul pada hari berbeda; regenerasi laporan yang sudah terbit ditunda |
| ADR-010 | Loopback tanpa akun pengguna; Baseline | auth penuh/public deployment | Cukup untuk satu mesin tepercaya. Host/Origin guard dan CORS wajib; akses remote membutuhkan desain auth |
| ADR-011 | Batas 3 topik ×10 kandidat, window 30 hari; Provisional | seluruh hasil, hanya satu hari | Dataset kecil untuk belajar dan laptop; bukan surveillance komprehensif, late indexing mungkin terlewat |
| ADR-012 | Dokumen tambahan 08–10; Baseline | gabungkan semua ke README | Pisahkan konvensi, sumber berubah-ubah dan audit Phase 0 agar mudah direview; tidak menambah infrastruktur |

## ADR-013 — Bahasa keluaran produk

Tanggal: 29 November 2026. Status: **Baseline — revisi eksplisit pengguna**. Menggantikan requirement keluaran berbahasa Indonesia pada baseline 24 November.

Keputusan: bahasa Inggris saja untuk teks yang dihasilkan aplikasi, termasuk Summary, laporan, CLI, API, UI dan toast. Alternatif keluaran Indonesia atau multibahasa tidak diperlukan. Metadata, abstrak sumber dan input pengguna tetap asli; tidak menambahkan filter bahasa pencarian. Dokumentasi dan mentoring tetap berbahasa Indonesia. Konsekuensi: selaraskan prompt, template, contoh pesan dan acceptance tests; tidak menambah dependency, parameter bahasa atau perubahan schema. Traceability: NFR-08 dan AT-08.

## Hal yang harus diputuskan kemudian

- Versi Python/Node/dependency dan lock file: ditentukan serta diverifikasi ketika fasenya dimulai; tidak mengklaim versi latest tanpa pemeriksaan.
- RAM/disk/driver/GPU availability dan model digest: inventaris Phase 2; target context 4096 dapat direvisi lewat pengukuran.
- Jam scheduler 19:00 Jakarta adalah usulan, bukan konfigurasi aktif.
- Key OpenAlex gratis opsional untuk latihan awal; pengguna mengelolanya sendiri. Tidak membeli kredit atau menyalakan pembayaran.
- Konten teknis di sini adalah kontrak rancangan, belum bukti sistem berhasil berjalan.
