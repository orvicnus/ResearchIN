# 05 — Test Plan

Dokumen ini adalah rencana; belum ada kode aplikasi atau tes yang dijalankan. Pengembang menjalankan tes, mentor menilai bukti dan acceptance criteria. Default pytest offline, memakai fixture sintetis berlabel, tidak membutuhkan API key/GPU.

## Unit tests

| Area | Skenario dan hasil yang diharapkan |
|---|---|
| Query | trim; kosong ditolak sebelum request; Unicode dan karakter URL dikodekan lewat params; limit 1/10 diterima, 0/11 ditolak |
| HTTP client | sukses, results kosong, null judul/DOI/tahun, ID tidak valid, struktur results salah, JSON rusak, timeout, 400/401/403/429/5xx; tidak ada key dalam output |
| Normalizer | nested null; repeated token; posisi acak, gap, bentrok, negatif; abstract null/kosong; tidak mengubah urutan penulis |
| Dedup | ID sama, DOI sama beda ID, DOI null berulang, judul sama DOI berbeda; tidak fuzzy merge |
| Summary | JSON valid tetapi field hilang/berlebih, output non-Inggris sebagai kasus gagal acceptance bahasa saat review, temuan tak didukung, prompt injection dalam abstrak, timeout, input panjang |
| Report | source dari metadata; abstract_only selalu ada; empty/partial report; Markdown khusus dan HTML tidak menjadi script |
| Run | transisi status, counter conservation, pengulangan tanggal sama, report tersimpan sebelum crash, lock antarproses |

## Mocking strategy

httpx MockTransport untuk respons provider dan Ollama; injected clock untuk tanggal UTC/Jakarta; fixture JSON kecil dan sintetis, tanpa key/referensi palsu yang dianggap nyata. Mock repository pada unit test service. Jangan mock MongoDB untuk membuktikan unique/partial indexes: gunakan database test sungguhan terpisah. Tidak menambah library mock database wajib.

## Integration tests bertahap

1. Phase 1: satu smoke request OpenAlex opt-in, maksimal 5 hasil, tanpa assert judul/jumlah persis karena data berubah. Catat status dan ID, bukan key. Tidak dijalankan otomatis pada setiap pytest.
2. Phase 2: Ollama lokal, satu abstrak pendek dahulu; 10 abstrak benchmark setelah lolos. Catat model digest, context, versi runtime, durasi, RAM/VRAM, timeout/OOM. Review manusia membandingkan setiap klaim dengan abstrak.
3. Phase 3: database `researchpilot_test` dengan data fixture; uji restart/readback, index DOI null, duplicate race, report/run crash recovery dan backup/restore. Cleanup hanya database test setelah pemeriksaan nama.
4. Phase 3: FastAPI test client, seluruh endpoint/status/error envelope, strict validation, UUID/date, pagination stabil, batas topik aktif dan guard Origin/Host.
5. Phase 4: dashboard loading/empty/error/success, navigasi report, metadata null, escape Markdown, nonaktifkan topik tanpa kehilangan report.
6. Phase 5: Task Scheduler dengan interpreter/working directory absolut, dua pemicu bersamaan, sleep/missed run, sesi login/logout, database mati, toast gagal. Jadwal tiga hari aktif memberi bukti operasi.

## Acceptance tests dan traceability

| Test | Requirements | Bukti lulus |
|---|---|---|
| AT-01 | FR-01 | terminal menampilkan ≤limit hasil dan sumber; failure pesan aman |
| AT-02 | FR-02–03 | fixtures normalisasi/dedup dan indexes lulus |
| AT-03 | FR-04, NFR-03–04 | 10 ringkasan direview, tanpa sumber ciptaan; no OOM pada konfigurasi terukur |
| AT-04 | FR-05–06 | report kosong/parsial/normal persisten, sama setelah restart dan tidak ganda saat rerun |
| AT-05 | FR-07–08 | contract tests dan alur dashboard berhasil |
| AT-06 | FR-09–10 | tiga hari terjadwal, lock bekerja, toast failure tidak merusak report |
| AT-07 | NFR-01–02, NFR-05–07 | secret scan/review, timeout/retry bounded, test offline, benchmark pembacaan |
| AT-08 | NFR-08, FR-01, FR-04–05, FR-07–08, FR-10 | seluruh teks buatan CLI/API/report/UI/toast berbahasa Inggris; 10 ringkasan direview bahasa Inggrisnya; metadata dan abstrak asli tetap utuh |

AT-08 mencakup pesan `No results found.`, fallback `Not available`, API error Inggris, dan disclaimer `Analysis is based on abstracts only; full texts were not analyzed.` Uji fixture sumber non-Inggris untuk memastikan sumber tidak diterjemahkan/ditolak hanya karena bahasa. Review manusia memeriksa bahasa seluruh field Summary, termasuk methods/findings/limitations, selain kesetiaan isi. Tidak perlu dependency language detector atau localization framework untuk MVP.

## Exit criteria

Tiket selesai jika acceptance criteria dan skenario relevan lulus, bukti ditulis di tiket, review selesai, dan dokumentasi sesuai perilaku. Sukses struktur JSON tidak cukup untuk membuktikan faithful summarization. Target waktu yang tidak tercapai dicatat dan baseline diubah melalui ADR bila trade-off diterima, bukan hasil benchmark direkayasa.
