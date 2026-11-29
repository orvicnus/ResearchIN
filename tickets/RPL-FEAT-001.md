# RPL-FEAT-001 — Search Scholarly Works via OpenAlex

## Identitas

- Ticket ID: RPL-FEAT-001
- Title: Search Scholarly Works via OpenAlex
- Type: Feature
- Priority: P1
- Status: Backlog (spesifikasi siap; menunggu setup RPL-CH-001)
- Phase: 1 — Research Data Collection
- Branch yang digunakan nanti: `feat/RPL-FEAT-001-openalex-client`

## Objective

Menulis program Python kecil yang menerima kata pencarian, mengambil satu halaman scholarly works dari OpenAlex dan menampilkan hasil di terminal. Anda menulis implementasinya sendiri.

## Background

Ini latihan pertama menghubungkan input, request HTTP, parsing JSON dan output. Belum ada FastAPI, database, abstrak extraction, dedup persistence, AI, dashboard atau scheduler. Tujuan utamanya memahami aliran data dan kegagalan jaringan.

## Technical requirements

- Python dan httpx sinkron; input terminal interaktif berupa query. Default limit 5; parameter fungsi limit boleh 1–10. Query setelah trim panjang 1–200, input invalid tidak membuat request.
- `GET /works` memakai `params` berisi search, per_page dan page=1. Base URL resmi; timeout 20 detik; tidak melakukan pagination, auto-retry atau live API loop.
- Key opsional dari environment proses `OPENALEX_API_KEY`, dikirim Bearer header hanya jika tidak kosong. `.env.example` tidak otomatis dibaca.
- Periksa HTTP status, JSON object, dan `results` array sebelum iterasi. `results:[]` adalah sukses tanpa hasil; `results` hilang/bukan array adalah provider_invalid_response.
- Tampilkan maksimum limit entri: nomor, OpenAlex ID, judul, tahun, tautan sumber. DOI boleh ditampilkan jika ada. Judul/tahun null menjadi “Not available”, bukan nilai buatan. Semua prompt input, label, pesan error dan pesan hasil buatan CLI berbahasa Inggris; metadata sumber tetap asli (NFR-08).
- Source URL dipilih dari DOI http/https valid, kemudian landing_page_url valid, kemudian OpenAlex ID URL valid. ID OpenAlex invalid membuat record dilewati dengan peringatan; nested null tidak crash.
- Pesan pengguna membedakan timeout/network, 400, 401/403, 429, 5xx, JSON rusak dan format tidak valid. Jangan mencetak request header/key atau traceback pada kegagalan yang diantisipasi.
- Exit 0 untuk respons valid termasuk nol hasil; exit 1 untuk input/request/struktur respons gagal. Record invalid dilewati dengan peringatan, bukan mengubah sukses HTTP menjadi error seluruh batch.

Rujukan: [kontrak OpenAlex](../docs/03-API-SPEC.md), [sumber resmi](../docs/09-EXTERNAL-SOURCES.md). Filter tanggal, abstract reconstruction dan dedup ada di tiket berikutnya.

## Dependencies

RPL-CH-001 selesai: Python dapat dijalankan, virtual environment tersedia, httpx dipasang oleh pengembang, Git disiapkan setelah review. RPL-DOC-001 direview. Internet diperlukan hanya untuk smoke test, bukan tes fixture.

## Implementation tasks

1. Jelaskan sendiri perbedaan Python dictionary dan JSON sebelum mulai.
2. Buat `apps/api/exercises/search_works.py`.
3. Rancang fungsi `validate_query`, `fetch_works`, `display_works` dan `main`; pahami input/output tiap fungsi sebelum menulis body.
4. Baca environment, validasi input, kirim satu request dengan httpx, cek status dan respons.
5. Tangani field optional dan tampilkan hasil; jangan menyimpan response ke database/file.
6. Uji skenario di bawah. Untuk automated test buat `apps/api/tests/test_search_works.py` bila sudah memahami pytest dan MockTransport; tidak perlu membuat framework testing sendiri.
7. Kirim kode dan hasil tes untuk review; perbaiki berdasarkan akar masalah.

## Acceptance criteria

- [ ] Query valid menghasilkan maksimal 5 hasil secara default, dengan sumber yang dapat dibuka.
- [ ] Query kosong atau limit di luar 1–10 ditolak tanpa request.
- [ ] Tidak ada hasil menampilkan pesan informatif dan exit 0.
- [ ] Judul/tahun/DOI/primary_location null tidak menyebabkan crash.
- [ ] Network, HTTP dan JSON error menghasilkan pesan aman dan exit 1.
- [ ] ID rusak dilewati dengan peringatan; referensi tidak dikarang.
- [ ] API key tidak ada di source, log, fixture atau diff Git.
- [ ] Hanya satu request; belum ada fitur fase berikutnya.
- [ ] Pengembang dapat menjelaskan request → response → results → display.
- [ ] Teks buatan CLI berbahasa Inggris saja, termasuk “No results found.” dan “Not available”; judul sumber tidak diterjemahkan.

## Test scenarios

| Kasus | Harapan |
|---|---|
| Query normal, 2 results fixture | 2 entri ditampilkan dengan metadata tepat |
| Query spasi/Unicode/& | trim/params benar, bukan URL concatenation |
| Kosong/limit 0/11 | tidak ada HTTP request |
| Results [] | pesan “No results found.”, exit 0 |
| DOI dan primary_location null | fallback OpenAlex URL |
| display_name/year null | label “Not available” |
| ID invalid | warning dan skip, tidak membuat ID |
| Timeout/401/403/429/503 | pesan spesifik, tidak retry, exit 1 |
| HTML sebagai response / results salah tipe | error struktur/JSON aman |
| Key dummy dalam fixture transport | dipakai pada header, tidak tercetak |

Smoke test opsional satu query nyata setelah fixture lulus. Jangan menguji status 429 dengan membanjiri provider. Catat bukti tanpa key; jangan menuntut jumlah hasil pasti dari API live.

## Definition of Done

Seluruh acceptance criteria diperiksa, skenario relevan lulus, kode direview, pengembang memahami fungsi/exception/JSON yang dipakai, dan tidak ada implementasi di luar scope. Status In Review sebelum persetujuan Done. Commit hanya setelah review dan persetujuan; usulan `feat(RPL-FEAT-001): retrieve and display OpenAlex works`.

## Bekal belajar dan pseudocode

Pelajari berurutan: variabel dan tipe → list/dict → loop dan function → None/nested data → import dan virtual environment → environment variable → HTTP GET/query/status → JSON parsing → try/except → timeout → mock test. httpx menangani HTTP; standard library menangani input dan environment. Pydantic diperkenalkan saat schema domain dibutuhkan, bukan syarat latihan pertama.

```text
baca query pengguna
validasi query dan limit
baca key opsional dari environment
ambil satu halaman hasil dengan timeout
jika jaringan/status/JSON gagal: tampilkan pesan aman dan akhiri gagal
untuk setiap hasil sampai limit:
    validasi ID dan ambil metadata dengan fallback
    tampilkan judul, tahun dan tautan sumber
jika daftar kosong: tampilkan pesan tanpa hasil
```

Belum ada kode implementasi atau bukti test. Langkah berikutnya: selesaikan setup, lalu jelaskan rancangan fungsi kepada mentor sebelum mulai menulis.
