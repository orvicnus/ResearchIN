# 07 — Glosarium

| Istilah | Penjelasan sederhana |
|---|---|
| MVP | Versi minimum yang memberi manfaat nyata; proyek ini menganalisis abstrak |
| PRD | Dokumen tentang kebutuhan pengguna, batas scope dan syarat keberhasilan |
| ADR | Catatan keputusan arsitektur, alternatif dan trade-off |
| API / endpoint | Cara program berkomunikasi; endpoint adalah alamat untuk satu operasi |
| HTTP GET / POST / PATCH | Membaca / membuat / memperbarui sebagian data |
| Status code | Angka hasil HTTP; 2xx sukses, 4xx request ditolak, 5xx server gagal |
| JSON | Format pertukaran data berupa object, array dan nilai sederhana |
| Schema / validation | Aturan bentuk data dan proses memeriksa kepatuhannya |
| Nullable | Nilai boleh null karena tidak tersedia; berbeda dari string kosong |
| Timeout / retry | Batas menunggu / mencoba ulang kegagalan tertentu secara terbatas |
| Rate limit | Batas laju atau kuota request yang ditetapkan provider |
| Pagination | Mengambil daftar dalam halaman kecil |
| DOI / OpenAlex ID | Pengenal publikasi; DOI dapat tidak tersedia, OpenAlex ID dipakai melacak sumber |
| Abstract / full text | Ringkasan artikel / isi lengkap; membaca yang pertama tidak berarti membaca yang kedua |
| Inverted index | Peta kata ke posisi kemunculannya; posisi digunakan menyusun abstrak |
| Normalization / deduplication | Menyeragamkan data / mencegah data identik tercatat berulang |
| Collection / document | Kelompok record / satu record MongoDB |
| Index / unique index | Struktur mempercepat pencarian / sekaligus melarang nilai identitas ganda |
| Upsert | Memperbarui jika ada, membuat jika belum ada |
| Snapshot | Salinan data pada waktu tertentu agar sejarah tidak berubah |
| Idempotency | Pengulangan operasi tidak menambah efek yang sama berulang kali |
| LLM / inference | Model bahasa besar / proses model menghasilkan jawaban |
| Quantization | Representasi bobot model lebih ringkas; hemat memori dengan trade-off kualitas |
| VRAM / context window | Memori GPU / batas token yang dapat ditangani model pada satu permintaan |
| Token / KV cache | Unit teks bagi model / memori kerja model selama pemrosesan |
| Hallucination | Pernyataan model yang tidak didukung sumber; schema valid tidak mencegah semuanya |
| Attribution / provenance | Menyebut sumber / mencatat asal data dan proses pembentukannya |
| Mock / fixture | Pengganti dependensi untuk tes / data contoh yang terkontrol |
| Unit / integration / acceptance test | Tes bagian kecil / kerja antarbagian / kebutuhan pengguna |
| Branch / conventional commit | Jalur kerja Git / pesan commit dengan prefix seperti feat atau docs |
| Loopback / CORS | Akses hanya mesin sendiri / aturan browser untuk request lintas origin |
| Definition of Done | Checklist bukti yang wajib ada sebelum tiket dianggap selesai |
