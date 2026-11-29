# 00 — Project Charter

Baseline v0.1 • 24 November 2026 • Pemilik: pengembang solo.

## Masalah dan visi

Menemukan publikasi, memeriksa relevansi, dan membaca banyak abstrak secara manual memakan waktu. ResearchPilot AI membantu mengumpulkan kandidat publikasi dan membuat ringkasan berbahasa Inggris yang bisa ditelusuri ke sumbernya. Sistem membantu peninjauan awal; tidak menggantikan pembacaan artikel atau systematic review.

## Tujuan

1. Menjalankan alur pencarian hingga laporan harian pada laptop lokal.
2. Mempertahankan metadata, tautan dan abstrak sumber untuk setiap ringkasan.
3. Membangun kemampuan Python, HTTP, AI lokal, persistence, API, frontend, pengujian dan operasi secara bertahap.
4. Meminimalkan biaya; tidak mengaktifkan paket layanan berbayar secara otomatis.

## Non-goals MVP

Unduh/analisis PDF, RAG, embeddings, multi-user, hosting publik, mobile app, bibliometrik mendalam, analisis validitas ilmiah otomatis, dan jaminan cakupan semua publikasi. Phase 6 bukan syarat MVP.

## Kendala dan stakeholder

- Pengembang sekaligus pengguna: menentukan topik, menulis kode, memverifikasi laporan dan menyetujui perubahan penting.
- Mentor: merancang, mendokumentasikan, memecah tiket dan melakukan review sesuai permintaan.
- Dependensi eksternal: OpenAlex untuk metadata; tidak tersedia saat offline.
- Windows 11, PowerShell, VS Code; RTX 3050 6GB VRAM; RAM, ruang disk, driver dan versi runtime belum diinventarisasi.
- Satu pengguna, satu mesin, satu pipeline aktif; layanan bind loopback. Anggaran layanan berulang ditargetkan nol, tidak termasuk perangkat, listrik dan internet.

## Kriteria keberhasilan

- Phase 0: PRD, arsitektur, API, model data, test plan, ADR dan tiket pertama konsisten dan dapat direview.
- MVP: pencarian satu topik menghasilkan metadata, ringkasan abstrak dan laporan berbahasa Inggris yang bisa dibuka ulang dari dashboard. Seluruh teks buatan aplikasi memakai bahasa Inggris saja; metadata/abstrak sumber dan input pengguna tidak diterjemahkan otomatis.
- Seluruh ringkasan memiliki OpenAlex ID, sumber abstrak dan label `abstract_only`; abstrak kosong tidak diringkas.
- Pengulangan run tidak menggandakan work atau laporan harian; kegagalan parsial terlihat.
- Tiga hari uji scheduler saat laptop aktif menghasilkan status yang jelas; toast diuji pada sesi Windows pengguna.
- Benchmark Phase 2 pada 10 abstrak: tidak crash/OOM, ukur waktu, RAM dan VRAM. Target awal ≤15 menit per run 10 abstrak adalah hipotesis pengujian, bukan janji performa.

## Tata kelola

Dokumentasi merupakan baseline desain yang dapat direvisi sebelum implementasi. Perubahan kontrak memperbarui dokumen terkait dan tiket; perubahan struktur/teknologi disertai ADR. Mentor tidak menulis fitur tanpa permintaan eksplisit dan tidak melakukan commit/push tanpa persetujuan.
