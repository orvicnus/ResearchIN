# 04 — Data Model

MongoDB lokal, database `researchpilot`, driver PyMongo. Empat collections: `topics`, `works`, `runs`, `reports`. Definisi berikut adalah spesifikasi, belum schema/code yang dijalankan.

## Konvensi schema

Semua dokumen mempunyai `_id` UUID string yang dibuat aplikasi dan `schema_version:1` integer. API memetakan `_id` ke `id` dan tidak mengekspor schema_version. `datetime` berarti BSON Date UTC; `date` berarti string ISO date. Field bertanda `?` wajib hadir tetapi nilainya boleh null. Array kosong sah, bukan null. Unknown field respons provider diabaikan oleh adapter; field tidak dikenal pada input API ditolak.

### topics

| Field | Tipe / aturan |
|---|---|
| name, query | string; batas sesuai API |
| enabled | boolean |
| max_works, lookback_days | integer sesuai API |
| created_at, updated_at | datetime |

Snapshot topik pada report berisi `name`, `query`, `max_works`, `lookback_days`, `window_start`, `window_end` (dua date). Snapshot tidak berubah saat topik diedit.

### works

| Field | Tipe / aturan |
|---|---|
| openalex_id | canonical URL `https://openalex.org/W` diikuti digit; wajib |
| openalex_aliases | array canonical URL, memuat openalex_id dan alias hasil konflik DOI |
| doi | string?; URL DOI https ternormalisasi, lowercase, tanpa query/trailing whitespace |
| title | string?; simpan null jika kosong, label pengganti hanya di UI |
| publication_year | integer?; positif bila ada |
| publication_date | date?; format valid, tidak diturunkan dari perkiraan |
| authors | array `{name:string, openalex_id:string?}`; entri tanpa nama dilewati |
| authors_truncated | boolean; true jika provider menandai daftar tidak lengkap |
| source_url | URL http/https; DOI → landing page → openalex_id |
| abstract_text | string?; null jika missing/invalid |
| abstract_status | available / missing / invalid |
| retrieved_at | datetime pengambilan terakhir |

Normalisasi menjaga diakritik dan urutan penulis. Inverted index direkonstruksi berdasarkan posisi integer nonnegatif; posisi bentrok/gap/tipe salah → invalid. Kosong/null → missing. Jangan mengarang token yang hilang. Simpan teks lengkap yang dipakai untuk analisis; payload mentah bukan kebutuhan persistence MVP.

Dedup: cari alias OpenAlex dahulu; jika baru, cocokkan DOI non-null. DOI cocok → pakai work lama dan tambahkan alias, tanpa merge judul fuzzy. Concurrent duplicate-key ditangani dengan membaca ulang existing work. Metadata terbaru boleh memperbarui work, tetapi nilai null baru tidak menghapus field valid lama tanpa alasan eksplisit. Report memakai snapshot hasil run, bukan pembacaan work mutakhir.

### runs

| Field | Tipe / aturan |
|---|---|
| topic_id, report_date | UUID topic dan date Jakarta |
| attempt | integer ≥1, bertambah per topic/date ketika mencoba ulang kegagalan |
| status | running / succeeded / partial / failed |
| started_at, finished_at | datetime, datetime? |
| report_id | UUID?; null sebelum report ada |
| counts | Counts |
| errors | array `{stage:string, code:string, message:string, work_id:string?}`; pesan aman |
| export_status | pending / succeeded / failed / not_attempted |
| notification_status | pending / succeeded / failed / skipped |

Counts memiliki integer ≥0: `retrieved`, `rejected`, `duplicates`, `selected`, `summarized`, `skipped`, `failed`. `retrieved = rejected + duplicates + selected`; `selected = summarized + skipped + failed` pada run terminal yang sudah menyelesaikan klasifikasi kandidat. Jika pencarian/persistence gagal sebelum klasifikasi selesai, counts adalah progres parsial dan error menjelaskan tahapnya. Semua counters diawali 0.

### reports

| Field | Tipe / aturan |
|---|---|
| topic_id, run_id | UUID relasi |
| report_date, created_at | date Jakarta, datetime UTC |
| title | string; template Inggris `Research report: {topic_name} — {report_date}`; nama topik asli dipertahankan |
| status | succeeded / partial; report bukan run yang masih berjalan |
| analysis_scope | literal abstract_only |
| topic_snapshot | object sesuai definisi di atas |
| counts | Counts final, sama dengan run pembuat report |
| entries | array ReportEntry, maksimal 10, satu per work terpilih |
| markdown | string; hasil renderer dari snapshot |

ReportEntry:

- `work_id` UUID; `source` snapshot `{openalex_id, doi, title, publication_year, source_url}` dengan tipe sesuai Work.
- `abstract_text:string?`, `abstract_sha256:string?` (hash UTF-8 input tepat yang dianalisis).
- `status`: summarized / skipped / failed; `reason:string?` (misalnya missing_abstract, invalid_abstract, input_too_long, inference_timeout, invalid_output).
- `summary:Summary?`, `model:string?`, `model_digest:string?`, `prompt_version:string?`, `generated_at:datetime?`.
- Summary memiliki `summary_text:string` 1–2000 karakter, `methods:string?` ≤1000, `findings:string[]` maksimal 5 item masing-masing ≤500, `limitations:string?` ≤1000. Seluruh field prosa yang terisi wajib berbahasa Inggris; null/array kosong tetap diperbolehkan sesuai schema. Tidak ada field citation atau URL dari model.

Metadata, `abstract_text`, snapshot sumber dan input topik tetap dalam bahasa aslinya. Teks buatan aplikasi pada `markdown` dan `errors[].message` berbahasa Inggris. Bahasa output ditetapkan oleh kontrak MVP; tidak menambah field bahasa, collection atau migrasi schema untuk revisi ini. Review bahasa melengkapi validasi struktur Pydantic.

Entry summarized wajib memiliki summary, abstract_text/hash, model/digest, prompt_version dan generated_at; reason null. Entry skipped/failed memiliki summary null dan alasan wajib; metadata inference nullable. Analisis abstrak tidak menjamin metode, temuan, atau keterbatasan tersedia; null/array kosong berarti tidak disebutkan sumber.

## Relationships dan indexes

```mermaid
erDiagram
    TOPICS ||--o{ RUNS : memiliki
    TOPICS ||--o{ REPORTS : menghasilkan
    RUNS ||--o| REPORTS : menyimpan
    WORKS ||--o{ REPORT_ENTRIES : dirujuk
    REPORTS ||--o{ REPORT_ENTRIES : embeds
```

REPORT_ENTRIES adalah embedded array, bukan collection. MongoDB tidak menjamin foreign key; service memeriksa keberadaan relasi. Tidak ada delete API MVP.

| Collection | Index | Tujuan |
|---|---|---|
| semua | `_id` unique bawaan | identitas |
| topics | created_at DESC, _id DESC | pagination |
| works | openalex_id unique | canonical identity |
| works | openalex_aliases unique multikey | alias hanya milik satu work |
| works | doi unique dengan partial filter `doi: {$type: "string"}` | banyak null diperbolehkan |
| runs | topic_id + report_date + attempt unique | attempt tidak ganda |
| reports | topic_id + report_date unique | satu laporan harian per topik |
| reports | run_id unique | satu report per run |
| reports | report_date DESC + _id DESC | urutan riwayat |
| reports | topic_id + report_date DESC + _id DESC | filter topik |

Create index menjadi bagian Phase 3, bukan aksi Phase 0. Hindari unique sparse DOI ketika null disimpan eksplisit; partial index dipilih dengan sengaja.

## Retensi dan batas ukuran

Topics, works, runs dan reports disimpan sampai pengguna meminta penghapusan; tidak ada TTL diam-diam. Log operasional diputar, target retensi 30 hari. Data lokal dan ekspor tidak masuk Git. Snapshot dapat menambah ukuran; batasi dokumen report 4 MiB di aplikasi, termasuk Markdown. Jika melewati batas, run gagal dengan `report_too_large`, tanpa pemotongan diam-diam. Ukuran abstrak kandidat >64 KiB ditandai invalid oleh normalizer. Backup/restore manual diuji di Phase 3 sebelum mengandalkan persistence; jangan menghapus database produksi untuk tes.
