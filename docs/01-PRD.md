# 01 — Product Requirements Document

## Pengguna dan scope

Pengguna tunggal adalah peneliti/pelajar yang ingin memindai abstrak terkait topik. MVP selesai pada akhir Phase 5. Phase 0 hanya spesifikasi; tiket pertama hanya pencarian terminal. Relevansi memakai pencarian teks OpenAlex, bukan penilaian kualitas ilmiah oleh LLM.

## Kebijakan bahasa produk — revisi 29 November 2026

Bahasa produk adalah **bahasa Inggris saja**: seluruh prosa ringkasan AI, template/judul laporan, label dashboard, pesan CLI, pesan error API dan notifikasi buatan aplikasi. Tidak ada kebutuhan keluaran bahasa Indonesia, pilihan bahasa atau fitur penerjemahan antarmuka dalam MVP. Metadata publikasi, abstrak sumber, nama topik dan query dari pengguna dipertahankan dalam bahasa aslinya untuk menjaga provenance; kebijakan ini tidak menambah filter bahasa publikasi. Dokumentasi dan komunikasi mentoring tetap berbahasa Indonesia.

## Functional requirements dan acceptance criteria

| ID | Kebutuhan | Acceptance criteria | Tiket |
|---|---|---|---|
| FR-01 | Cari scholarly works | Query nonkosong menampilkan maksimal 5 hasil default, ID, judul, tahun dan tautan; hasil kosong valid | FEAT-001 |
| FR-02 | Normalisasi dan abstrak | Metadata opsional menjadi null/array kosong; posisi inverted index dipulihkan sesuai urutan; data rusak ditandai | FEAT-002 |
| FR-03 | Batasi kandidat dan duplikasi | Maksimal 10 kandidat per run, ID sama hanya sekali; DOI identik tidak membuat entri baru | FEAT-002, FEAT-005 |
| FR-04 | Ringkasan lokal berbahasa Inggris | Hanya abstrak valid; seluruh field prosa Summary berbahasa Inggris; schema output diperiksa; referensi disisipkan program dari sumber | FEAT-003 |
| FR-05 | Laporan Markdown | Identitas topik/tanggal, cakupan, ringkasan, sumber dan alasan skip/gagal tersedia; laporan kosong tetap informatif | FEAT-004 |
| FR-06 | Persistence dan riwayat | Works, topics, runs dan reports tersimpan; restart tetap bisa membaca laporan; run ulang aman | FEAT-005 |
| FR-07 | REST API | CRUD terbatas topik dan read-only laporan sesuai 03-API-SPEC; error konsisten | FEAT-006 |
| FR-08 | Dashboard | Buat/ubah topik, daftar/detail laporan, loading/empty/error state; tautan sumber tersedia | FEAT-007 |
| FR-09 | Eksekusi harian | Scheduler memanggil CLI bersama, satu run aktif, status terminal dan recovery tercatat | FEAT-008 |
| FR-10 | Notifikasi | Toast setelah laporan tersimpan; kegagalan toast tidak menggagalkan laporan | FEAT-009 |

Prefix tiket pada tabel adalah `RPL-`. Topik dikonfigurasi manual pada latihan awal; penyimpanan melalui API hadir pada Phase 3.

## User stories dan use cases

- US-01: Sebagai pengguna, saya memasukkan query supaya bisa melihat kandidat beserta sumber asli (FR-01–03).
- US-02: Saya membaca ringkasan berbahasa Inggris dan keterbatasannya agar tahu kapan perlu membuka artikel (FR-04–05).
- US-03: Saya membuka kembali laporan lama agar hasil riset tidak hilang (FR-06–08).
- US-04: Saya mendapat status harian agar tahu apakah proses selesai, parsial atau gagal (FR-09–10).

Alur UC-01: query → validasi → OpenAlex → daftar terminal. Alternatif: kosong, jaringan putus, provider menolak, JSON rusak → pesan yang bisa ditindaklanjuti, tanpa secret.

Alur UC-02: topik aktif → snapshot konfigurasi → cari kandidat 30 hari terakhir → normalisasi/deduplikasi → simpan work → ringkas satu per satu → simpan report → ekspor Markdown → notifikasi. Window ditentukan dari tanggal laporan Jakarta, inklusif 30 hari; ini laporan hasil pencarian harian, bukan janji hanya artikel yang baru terindeks hari ini. Work boleh muncul kembali pada tanggal laporan berbeda.

Alur UC-03: dashboard → daftar laporan terbaru → detail → tautan sumber. Gangguan database menampilkan error, bukan daftar kosong palsu.

## Batas operasional MVP

Maksimal 3 topik aktif, `max_works` 1–10 (default 10), `lookback_days` 1–365 (default 30). Satu halaman kandidat per topik, tanpa crawling semua hasil. Jumlah hasil bukan ukuran kelengkapan literatur. Filter tanggal mulai/akhir ditetapkan sebelum request, bukan disimpulkan LLM.

## Non-functional requirements

| ID | Aturan yang dapat diverifikasi |
|---|---|
| NFR-01 | Tidak ada secret pada Git/log/response; layanan lokal tidak bind publik; CORS origin eksplisit |
| NFR-02 | Timeout HTTP 20 detik; inference 180 detik; retry terbatas; tidak menunggu tanpa batas |
| NFR-03 | Setiap summary menyimpan input abstrak, hash, model dan prompt version; tidak ada referensi dari LLM |
| NFR-04 | Satu inference sekaligus; context awal 4096; abstrak melebihi budget ditandai `input_too_long` tanpa pemotongan diam-diam |
| NFR-05 | JSON sumber divalidasi; error satu work tidak menghilangkan seluruh run; database gagal menghentikan publikasi sukses |
| NFR-06 | Unit test default offline; integrasi live opt-in; commit dependency lock setelah versi diverifikasi |
| NFR-07 | API list membaca maksimal 50 item per halaman; target p95 <1 detik untuk pembacaan lokal pada dataset 1.000 laporan, dibuktikan Phase 3 |
| NFR-08 | Semua teks buatan aplikasi berbahasa Inggris sesuai kebijakan bahasa produk; review output AI dan pemeriksaan teks CLI/API/report/UI/toast menjadi bagian acceptance |

## Selesai dan batas klaim

Semua acceptance criteria tiket MVP terpenuhi, acceptance test lulus, dan pengembang mereview minimal 10 ringkasan terhadap abstraknya, termasuk kepatuhan bahasa Inggris. Schema yang valid tidak membuktikan kebenaran isi atau bahasa keluaran. Jika informasi metode/temuan tidak ada, pertahankan null/array kosong sesuai schema dan gunakan “Not stated in the abstract.” bila perlu label tampilan; tidak menebak. Semua laporan menyatakan “Analysis is based on abstracts only; full texts were not analyzed.”
