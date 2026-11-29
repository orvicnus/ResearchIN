# 02 — Arsitektur

## Context dan komponen

Modular monolith Python dengan dua entry point: HTTP untuk dashboard dan CLI untuk pipeline. CLI memanggil service layer langsung; tidak bergantung pada FastAPI yang sedang berjalan. Modul baru dibuat hanya ketika tiketnya dikerjakan.

```mermaid
flowchart LR
    U[Pengguna] --> W[Nuxt 4 / Vue 3]
    W --> A[FastAPI REST]
    A --> S[Services Python]
    T[Windows Task Scheduler] --> C[CLI pipeline]
    C --> S
    S --> O[httpx / OpenAlex]
    S --> L[httpx / Ollama Qwen3 4B]
    S --> R[Repository PyMongo]
    R --> D[(MongoDB lokal)]
    S --> M[Markdown exporter]
    S --> N[Windows-Toasts]
```

| Batas | Tanggung jawab |
|---|---|
| clients | Timeout, HTTP, respons provider dan pemetaan error; tidak membuat laporan |
| services | Aturan query, normalisasi, deduplikasi, summarization dan orchestration |
| schemas | Pydantic v2 untuk input/output internal dan API |
| repositories | Query/index/upsert MongoDB; tidak memanggil AI |
| reporting | Render Markdown deterministik dari sumber dan summary tervalidasi |
| API routes | Validasi request, HTTP status, panggil service; tidak menjalankan pipeline panjang |
| CLI | Eksekusi sinkron, exit status, logging dan pemulihan |
| web | Presentasi data, input topik, state UI; tidak mengakses key, MongoDB atau Ollama langsung |

Rencana layout setelah berkembang: `apps/api/researchpilot/{clients,services,schemas,repositories,reporting,api}` serta `cli.py`; `apps/api/tests/`; UI di `apps/web/`. Pada tiket pertama cukup `apps/api/exercises/search_works.py` tanpa package besar.

## Alur dan integritas

1. Ambil snapshot topik aktif dan tanggal laporan Asia/Jakarta. Acquire lock proses tunggal Windows menggunakan exclusive file handle pada `data/pipeline.lock`; file keberadaan saja bukan lock. Handle OS dilepas ketika proses mati. Tes dua proses wajib pada Phase 5.
2. Cari maksimal 10 work sesuai window; metadata tidak lengkap bukan alasan mengarang nilai. Adapter API mengikuti [sumber resmi](09-EXTERNAL-SOURCES.md).
3. Dedup OpenAlex ID dahulu, DOI ternormalisasi kemudian. Tidak fuzzy match judul. Simpan metadata dengan upsert, pertahankan alias ID yang diketahui.
4. Abstrak kosong/rusak → skip dengan alasan; tanpa ID valid → rejected source record, tidak masuk ringkasan. LLM menerima abstrak sebagai data tidak tepercaya, bukan instruksi.
5. Satu inference per work, output berbahasa Inggris berupa JSON yang divalidasi. Prompt mewajibkan bahasa Inggris untuk seluruh field prosa Summary; kepatuhan bahasa juga diperiksa dalam review acceptance karena schema JSON tidak membuktikannya. Program melekatkan source ID/URL, bukan LLM. Jika gagal validasi, satu percobaan perbaikan; gagal lagi dicatat.
6. Simpan report dahulu, lalu tandai run terminal. Jika crash di antara keduanya, recovery membaca report dengan run_id yang sama untuk menyelesaikan status. Tidak membutuhkan multi-document transaction atau replica set.
7. Ekspor `reports/{report_id}.md` melalui file sementara dan atomic replace. DB menjadi sumber kebenaran; ekspor bisa dibuat ulang. Toast hanya setelah report tersimpan; status ekspor/toast terpisah.

## Status run dan recovery

`running → succeeded | partial | failed`. `succeeded`: pencarian berhasil dan semua kandidat layak berhasil diringkas; missing abstract bukan error sehingga zero-summary report boleh sukses. `partial`: report tersimpan tetapi ada kegagalan work/inference atau record sumber ditolak. `failed`: pencarian/persistence gagal sehingga tidak ada report baru yang dapat dipercaya.

Satu report per `(topic_id, report_date)`. Run ulang untuk pasangan yang sudah memiliki report mengembalikan report yang ada tanpa inference. Run gagal tanpa report dapat dicoba lagi dengan run_id baru dan `attempt` bertambah. Run tertinggal `running` hanya ditandai failed setelah lock eksklusif didapat, membuktikan tidak ada pipeline aktif; report yang sudah tersimpan direkonsiliasi lebih dahulu. Retry sebagian report bukan fitur MVP; desain ulang membutuhkan ADR.

## Error handling

- Latihan pertama: satu request, timeout 20 detik, tanpa auto-retry; pesan 400/401/403/429/5xx, network dan JSON terpisah.
- Pipeline: maksimal 3 attempt total untuk timeout, network, 502/503/504 dan rate-per-second 429; delay 1 lalu 2 detik + jitter, hormati Retry-After. Jika penundaan >60 detik atau daily budget habis, stop topik dan tandai gagal; jangan loop sampai kuota pulih.
- 400/401/403 tidak diulang otomatis. Database timeout → gagal cepat; jangan menampilkan laporan sukses yang belum tersimpan.
- OOM: hentikan inference tersebut dan catat; turunkan context/budget setelah pengukuran. Tidak otomatis pindah layanan AI berbayar.
- Log terstruktur memuat run_id, stage, durasi, error code; header Authorization, query api_key, URI berkredensial dan isi abstrak tidak dicatat.

## Resource dan keamanan

Bahasa teks buatan aplikasi pada renderer, CLI, API, dashboard dan toast adalah bahasa Inggris saja (NFR-08). Teks sumber dan input pengguna dipertahankan tanpa penerjemahan otomatis; tidak ada language selector atau lapisan localization dalam MVP.

Target awal Qwen3 4B quantized, context 4096 dan konkurensi 1. Ukuran file model bukan kebutuhan VRAM total; KV cache, runtime, driver dan aplikasi lain memakan memori. Benchmark Phase 2 menentukan kelayakan. Abstrak yang tidak muat termasuk output reserve ditolak dengan alasan; jangan klaim cakupan penuh input terpotong. Context budget diverifikasi terhadap runtime, bukan hanya perkiraan karakter.

HTTP, parsing, MongoDB dan rendering memakai CPU. Tidak menjanjikan GPU-only; offload CPU mungkin diperlukan setelah pengukuran RAM. Layanan bind loopback. API tanpa autentikasi hanya untuk satu mesin tepercaya; validasi Host dan Origin untuk perubahan data, JSON-only, serta CORS allowlist. CORS bukan autentikasi. Akses jaringan lain memerlukan ADR dan autentikasi.

Task Scheduler memakai working directory dan interpreter absolut, “Do not start a new instance”, serta sesi pengguna untuk toast. Laptop mati/tidur tidak dijanjikan menjalankan job; opsi menjalankan setelah jadwal terlewat menghasilkan laporan tanggal eksekusi, tanpa backfill otomatis. Jadwal awal usulan 19:00 Jakarta, dikonfirmasi pada Phase 5, belum dipasang.
