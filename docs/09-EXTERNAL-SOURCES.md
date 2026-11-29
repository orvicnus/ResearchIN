# 09 — Verifikasi Sumber Eksternal

Diperiksa 24 November 2026 melalui dokumentasi resmi. Persyaratan provider dapat berubah; periksa kembali ketika tiket integrasi dimulai. Tidak ada live API request, instalasi runtime atau benchmark yang dilakukan dalam Phase 0.

## OpenAlex

- [Authentication](https://help.openalex.org/api/authentication/): basic queries bisa tanpa key. Key gratis dengan email terverifikasi tersedia; key dapat dikirim sebagai Bearer header. Batas saat diperiksa: 10 request/detik tanpa key, 30 dengan free key; `per_page` maksimum 100. Cursor setelah halaman pertama memerlukan key. Aplikasi memilih batas jauh lebih kecil; tidak mengasumsikan aturan lama 100 request/detik.
- [Search](https://help.openalex.org/api/searching/): parameter `search` mendukung pencarian works; pencarian provider dapat mencakup judul, abstrak, keywords dan full text. Itu bukan bukti aplikasi membaca PDF. MVP tidak memakai semantic search atau rerank.
- [Endpoints](https://help.openalex.org/api/endpoints/): base `https://api.openalex.org`, daftar karya melalui `/works`.
- [Paging](https://help.openalex.org/api/paging/): gunakan halaman hasil terbatas; latihan pertama `page=1`, `per_page=5`.
- [Work attributes](https://help.openalex.org/data/works/attributes/): `id`, `display_name`, metadata publikasi dan `abstract_inverted_index`; abstrak dipulihkan dari posisi kata, bukan diasumsikan tersedia sebagai plaintext. Nilai yang hilang ditangani eksplisit.

Kebijakan proyek: key tetap opsional pada latihan pertama, environment `OPENALEX_API_KEY`; tanpa logging credential. Tidak perlu membangun autentikasi pengguna OpenAlex sendiri atau meminta email melalui agen. Batas kuota bukan jaminan layanan gratis tanpa batas; hentikan run saat budget habis, tanpa upgrade otomatis.

## AI lokal

- [Ollama Qwen3 4B](https://ollama.com/library/qwen3:4b): halaman model yang diperiksa menunjukkan Q4_K_M sekitar 2,5GB. Angka tersebut ukuran model, bukan total VRAM saat inference. Catat digest aktual saat pengembang mengunduhnya.
- [Structured outputs](https://docs.ollama.com/capabilities/structured-outputs): schema dapat dikirim pada field `format`, lalu hasil divalidasi lagi dengan Pydantic. JSON sesuai schema tetap perlu pemeriksaan isi terhadap abstrak.

Kesimpulan desain, bukan klaim vendor: 4B quantized, context awal 4096 dan satu inference adalah titik awal yang masuk akal untuk diuji pada 6GB VRAM. Kelayakan dan latency belum terukur. Dukungan versi Nuxt, FastAPI, PyMongo, Windows-Toasts dan setup Windows diverifikasi kembali pada tiket fase masing-masing sebelum perintah instalasi diberikan.
