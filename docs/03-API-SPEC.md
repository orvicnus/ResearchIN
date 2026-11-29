# 03 — API Specification v1

Kontrak desain Phase 3; belum ada server. Base URL `http://127.0.0.1:8000/api/v1`. JSON UTF-8, field snake_case, datetime RFC3339 UTC dengan `Z`, date `YYYY-MM-DD`. ID internal UUID string; OpenAlex ID disimpan terpisah. Daftar selalu memakai envelope, objek tunggal langsung. Pydantic menolak field input tak dikenal.

## Endpoints

| Method/path | Request | Success | Errors |
|---|---|---|---|
| GET /health | tidak ada | 200 Health | 503 |
| POST /topics | TopicCreate | 201 Topic + Location | 409, 415, 422, 503 |
| GET /topics | page, page_size | 200 Page<Topic> | 422, 503 |
| GET /topics/{topic_id} | UUID | 200 Topic | 404, 422, 503 |
| PATCH /topics/{topic_id} | TopicPatch | 200 Topic | 404, 409, 415, 422, 503 |
| GET /works/{work_id} | UUID lokal | 200 Work | 404, 422, 503 |
| GET /reports | page, page_size; topic_id?, report_date? | 200 Page<ReportListItem> | 422, 503 |
| GET /reports/{report_id} | UUID | 200 Report | 404, 422, 503 |
| GET /reports/{report_id}/markdown | UUID | 200 text/markdown; charset=utf-8 | 404, 422, 503 |
| GET /runs/{run_id} | UUID | 200 Run | 404, 422, 503 |

Error umum semua endpoint: 500 internal_error dengan pesan aman dan request_id. Guard Host/Origin menolak request tidak diizinkan (400/403). Endpoint delete, live OpenAlex proxy, trigger pipeline HTTP dan streaming AI berada di luar MVP. Menonaktifkan topik melalui PATCH `enabled:false` mempertahankan riwayat.

## Input topik

Bahasa pesan buatan API dan laporan adalah Inggris saja (NFR-08). Nilai input pengguna dan metadata/abstrak sumber dipertahankan dalam bahasa aslinya. API tidak menyediakan parameter pemilihan bahasa pada MVP.

`TopicCreate`: `name` string 1–100 setelah trim; `query` string 1–200 setelah trim; `enabled` boolean default true; `max_works` integer 1–10 default 10; `lookback_days` integer 1–365 default 30. Nilai string angka tidak diterima untuk integer. Null tidak diterima untuk kelima field. Query dikirim sebagai parameter HTTP, bukan interpolasi URL. Maksimal 3 topik enabled; pelanggaran → 409 active_topic_limit. Pembatasan ini dijalankan dengan satu worker API dan serialisasi operasi perubahan topik; multiple worker di luar MVP.

`TopicPatch`: field sama, seluruhnya optional tetapi minimal satu field harus hadir; null tetap ditolak. `id`, timestamps dan field hasil tidak boleh ditulis pengguna.

Contoh request POST:

```json
{"name":"AI in education","query":"artificial intelligence education","max_works":5,"lookback_days":30,"enabled":true}
```

Contoh response 201 (ID dan tanggal ilustratif, bukan hasil eksekusi):

```json
{"id":"11111111-1111-4111-8111-111111111111","name":"AI in education","query":"artificial intelligence education","max_works":5,"lookback_days":30,"enabled":true,"created_at":"2026-11-24T10:00:00Z","updated_at":"2026-11-24T10:00:00Z"}
```

## Schema response

Definisi domain lengkap dan nullability ada pada [04-DATA-MODEL](04-DATA-MODEL.md); nama field sama untuk API dan persistence kecuali `_id` diproyeksikan menjadi `id`.

- `Topic`: id + semua field TopicCreate + created_at, updated_at.
- `Work`: id, openalex_id, openalex_aliases, doi, title, publication_year, publication_date, authors, authors_truncated, source_url, abstract_text, abstract_status, retrieved_at. Seluruh field ini hadir, nilai optional berupa null.
- `ReportListItem`: id, run_id, topic_id, report_date, title, status, counts, created_at.
- `Report`: ReportListItem + topic_snapshot, analysis_scope, entries, markdown. Snapshot entry menjaga tampilan riwayat meski Work kemudian berubah.
- `Run`: id, topic_id, report_date, attempt, status, started_at, finished_at, report_id, counts, errors, export_status, notification_status.
- `Health`: `status` = ok/degraded, `database` = up/down. 200 bila DB terjangkau, 503 bila tidak. Tidak memicu inference/OpenAlex. Ini readiness dashboard, bukan jaminan pipeline siap.

Pagination: page default 1, min 1, max 10000; page_size default 20, rentang 1–50. Sort reports `report_date DESC, id DESC`; topics `created_at DESC, id DESC`. Filter UUID/date malformed → 422. UUID valid tetapi tidak ada pada endpoint detail → 404; filter topic_id tidak ditemukan → daftar kosong.

```json
{"items":[],"page":1,"page_size":20,"total":0}
```

`total` menghitung dokumen yang cocok filter, bukan jumlah kandidat provider. Tidak ada pagination entry report karena maksimum 10. Markdown dibaca dari DB atau dirender kembali dari snapshot; tidak menerima path file dari client.

## Error contract

```json
{"error":{"code":"validation_error","message":"Query must not be empty.","details":[{"field":"query","reason":"blank"}],"request_id":"22222222-2222-4222-8222-222222222222"}}
```

`details` array `{field:string, reason:string}`, kosong untuk non-validation. `request_id` UUID per request. Pemetaan: 404 `not_found`; 409 `active_topic_limit`; 415 `unsupported_media_type`; 422 `validation_error`; 503 `database_unavailable`; 500 `internal_error`. Handler harus menormalkan error validasi bawaan FastAPI menjadi envelope ini, tanpa memantulkan input secret.

## Kontrak integrasi OpenAlex untuk latihan

`GET https://api.openalex.org/works`, parameter `search=<query>`, `per_page=<limit>` (default aplikasi 5, 1–10), `page=1`. Respons diharapkan object dengan `results` array; metadata provider boleh diabaikan. Key opsional dari environment dikirim sebagai Bearer header; jangan mencetaknya. Field minimum setiap hasil: id, display_name, publication_year, doi, primary_location.landing_page_url. Fallback sumber: DOI valid → landing page valid → OpenAlex URL. Jika ID tidak valid, lewati record dengan peringatan; tidak membuat referensi fiktif.

Ini HTTP ke provider, bukan endpoint FastAPI proyek. Pencarian provider mungkin memakai indeks full text; aplikasi tetap hanya menganalisis abstrak yang dikumpulkan. Kebijakan provider dan tanggal verifikasi tersedia di [09-EXTERNAL-SOURCES](09-EXTERNAL-SOURCES.md).
