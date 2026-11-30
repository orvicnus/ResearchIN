# RPL-CH-001 — Persiapan repository dan environment Python

## Identitas

- Ticket ID: RPL-CH-001
- Title: Persiapan repository dan environment Python
- Type: Chore
- Priority: P0
- Status: In Review
- Phase: 0

## Objective

Menyiapkan alat belajar tanpa memasang seluruh stack.

## Background

Pada baseline awal workspace kosong. Inspeksi 30 November 2026 menemukan repository Git yang sudah ada pada branch `main`; repository dan history dipertahankan.

## Technical requirements

Instruksi terbaru: seluruh operasi Git/GitHub dikelola pengguna secara manual. Agen tidak menjalankan command Git, mengubah remote/branch/index/history, atau mengelola Issue/PR. Command Git di bagian bukti awal adalah catatan eksekusi sebelumnya, bukan aksi pada verifikasi ulang di bawah. Tidak menghapus file proyek yang sudah ada.

Inventaris Python/Git/PowerShell; verifikasi kompatibilitas melalui dokumentasi resmi; gunakan virtual environment `apps/api/.venv/`; pasang hanya httpx dan pytest sebagai direct dependencies. Instruksi eksplisit pengguna pada 30 November 2026 mengizinkan agen menjalankan setup dan verifikasi tiket ini. Tidak mengimplementasikan fitur, mengubah sistem global, commit, push, atau berpindah branch.

## Dependencies

README dan konvensi telah tersedia; review pengguna diperlukan.

## Implementation tasks

Review dokumen dan .gitignore; pertahankan Git yang sudah tersedia; buat environment; catat versi terpilih dan dependency lock; pastikan secret terabaikan. Jika repository belum ada, git init memerlukan persetujuan tersendiri.

## Acceptance criteria

Python dan Git dapat dijalankan; httpx dapat diimpor; .env tidak masuk staging; tidak ada dependency AI/web yang dipasang.

## Test scenarios

Periksa interpreter environment, impor httpx, dan git status/ignore menggunakan file dummy tanpa secret asli.

## Definition of Done

Acceptance criteria diperiksa, skenario relevan lulus, bukti dicatat dan review selesai. Dokumen diperbarui jika kontrak berubah. Pengembang menulis implementasi dan menjalankan tes; mentor tidak menyelesaikan kode otomatis. Tidak commit/push tanpa persetujuan. Tiket besar dipecah menjadi sub-tiket dengan 13 bagian wajib sebelum dipindah Ready; daftar latihan di atas menjadi urutan pemecahan.

## Bukti

### Verifikasi ulang — 30 November 2026, Git manual oleh pengguna

Environment dan kedua requirements file sudah ada sehingga dipertahankan tanpa membuat ulang venv, menginstal ulang atau memperbarui paket. Lima dokumen/konfigurasi yang diminta telah dibaca. Tidak ada command Git/GitHub, request OpenAlex, implementasi fitur atau penghapusan file pada eksekusi ulang ini.

| Pemeriksaan aktual | Status | Hasil |
|---|---|---|
| Python/launcher/base pip/PowerShell | PASS | Python 3.14.0; py -0p menemukan C:\Python314\python.exe; pip 25.2; PowerShell 5.1.26100.9818 |
| Interpreter proyek dan isolasi pip | PASS | sys.executable dan module pip/httpx/pytest berada di apps/api/.venv; prefix berbeda dari base; user site disabled |
| Kompatibilitas Python | PASS | Requires-Python semua dependency terpasang menerima 3.14.0; impor aktual berhasil; sumber resmi sudah tercatat pada bukti awal |
| httpx import | PASS | 0.29.0 |
| pytest executable | PASS | python -m pytest --version → pytest 9.2.0 |
| Integritas/minimalitas dependency | PASS | pip check: No broken requirements found.; dua direct + 11 transitif; tidak ada paket tambahan selain pip |
| Requirements dan lock | PASS | Seluruh 13 pin cocok dengan metadata instalasi; dry-run --no-index menunjukkan already satisfied |
| Review statis .gitignore | PASS | .env, .env.*, !.env.example, .venv/, __pycache__/, *.py[cod], .pytest_cache/, node_modules/, data/* tersedia |
| Verifikasi Git saat ini | BLOCKED | Didelegasikan kepada pengguna sesuai batas otorisasi; hasil Git sebelumnya tetap bukti historis, bukan pemeriksaan ulang |

Command aktual: `py -0p`, `python --version`, `python -m pip --version`, pembacaan `$PSVersionTable.PSVersion`, serta interpreter `.\apps\api\.venv\Scripts\python.exe` dengan `--version`, `-m pip --version`, `-m pytest --version`, `-m pip check`, dan `-m pip install --dry-run --no-index --disable-pip-version-check -r apps/api/requirements.lock.txt`. Pemeriksaan inline melalui stdin memvalidasi sys.prefix/sys.executable, lokasi module, Requires-Python, dependency closure beserta markers, kesamaan lock dan pola .gitignore. Semua assertion lulus. Tidak ada unit test fitur yang dijalankan.

Tidak ada error baru. Tidak ada berkas baru; hanya tiket ini dan BACKLOG diperbarui. Status In Review yang sudah ada dipertahankan berdasarkan bukti setup awal dan verifikasi Python ulang; tidak mengklaim verifikasi Git terbaru telah lulus. Penutupan tiket menunggu pemeriksaan Git manual dan persetujuan pengguna.

Jalankan manual dari root workspace (perintah read-only, tidak memerlukan dummy file):

```powershell
git --version
git status --short --untracked-files=all
git check-ignore -v --no-index -- .env apps/api/.env apps/api/.venv/Scripts/python.exe apps/api/__pycache__/probe.pyc apps/api/.pytest_cache/probe apps/web/node_modules/probe data/probe reports/probe
git check-ignore --no-index --quiet -- .env.example
$LASTEXITCODE  # Harapan: 1, template tidak ignored
git ls-files --error-unmatch -- .env.example
git ls-files -- .env '.env.*' ':(glob)**/.env' ':(glob)**/.env.*' ':(glob)**/.venv/**' ':(glob)**/__pycache__/**'
git diff --check
git diff -- tickets/RPL-CH-001.md tickets/BACKLOG.md apps/api/requirements.txt apps/api/requirements.lock.txt
```

Harapan: path contoh pertama ignored, .env.example tracked dan tidak ignored, tidak ada secret/venv/cache tracked. Daftar file sensitif boleh menampilkan `.env.example` saja. `--no-index` memeriksa aturan ignore, bukan membuktikan file belum tracked, sehingga pemeriksaan `git ls-files` juga diperlukan. Jangan kirim isi secret; bila ada file sensitif tracked, laporkan nama file saja dan jangan ubah index/history sebelum ditinjau.

### Bukti eksekusi awal (sebelum pembatasan Git terbaru)

Eksekusi 30 November 2026, atas instruksi eksplisit pengguna. Transisi: Ready → In Progress saat setup dimulai → In Review setelah pemeriksaan teknis lulus. Belum Done; menunggu review dan persetujuan pengguna. RPL-DOC-001 tetap In Review.

### Environment dan kompatibilitas

| Item | Hasil aktual |
|---|---|
| Workspace | `C:\Users\binta\Documents\ResearchIN` |
| Python tersedia/dipilih | CPython 3.14.0, `C:\Python314\python.exe` |
| Python launcher | `C:\Windows\py.exe`; `py -0p` menemukan Python 3.14 |
| Python3 alias | WindowsApps alias terdeteksi; tidak dipakai untuk setup |
| Git | 2.53.0.windows.2 |
| PowerShell | Windows PowerShell 5.1.26100.9818, Desktop |
| pip | 25.2 (base dan virtual environment) |
| Virtual environment | `apps/api/.venv/` |
| Interpreter proyek | `apps/api/.venv/Scripts/python.exe` |
| Isolasi | `sys.prefix != sys.base_prefix`, user site disabled, `include-system-site-packages = false` |
| Direct dependencies | httpx 0.29.0; pytest 9.2.0 |
| Dependency transitif | 11 paket; versi lengkap di `apps/api/requirements.lock.txt` |

[Dokumentasi resmi Python untuk Windows](https://docs.python.org/3.14/using/windows.html) dan [venv](https://docs.python.org/3.14/library/venv.html) diperiksa. Metadata publisher [httpx](https://pypi.org/pypi/httpx/json) dan [pytest](https://pypi.org/pypi/pytest/json) mencantumkan Python 3.14. Pemeriksaan `Requires-Python` seluruh dependency terpasang lulus untuk 3.14.0; impor dan command lokal lulus. Instalasi yang tersedia cocok untuk scope tiket ini sehingga tidak memasang Python lain. Ini tidak menetapkan kompatibilitas framework fase berikutnya atau mengklaim 3.14.0 patch terbaru.

### Perintah yang dijalankan

Perintah berikut dijalankan dari root workspace; activation tidak digunakan.

```powershell
Get-Location
Get-Command python,python3,py,pip,git -ErrorAction SilentlyContinue
$PSVersionTable
py -0p
python --version
python -m pip --version
git --version
git rev-parse --show-toplevel
git branch --show-current
git status --short
git remote -v
git ls-files
git rev-parse HEAD
Get-ExecutionPolicy -List
& 'C:\Python314\python.exe' -m venv apps/api/.venv
& .\apps\api\.venv\Scripts\python.exe -m pip install --disable-pip-version-check --no-cache-dir --index-url https://pypi.org/simple httpx pytest
& .\apps\api\.venv\Scripts\python.exe --version
& .\apps\api\.venv\Scripts\python.exe -m pip --version
& .\apps\api\.venv\Scripts\python.exe -m pytest --version
& .\apps\api\.venv\Scripts\python.exe -m pip check
Get-Content apps/api/.venv/pyvenv.cfg
& .\apps\api\.venv\Scripts\python.exe -m pip freeze
& .\apps\api\.venv\Scripts\python.exe -m pip install --dry-run --no-index --disable-pip-version-check -r apps/api/requirements.lock.txt
git check-ignore -v -- .env
git check-ignore --no-index --quiet -- .env.example
git ls-files --error-unmatch -- .env.example
git -c core.safecrlf=false diff --check
```

Tambahan pemeriksaan inline (tanpa file kode aplikasi):

- PowerShell membaca delapan dokumen/konfigurasi yang diminta, mencari AGENTS.md pada workspace (tidak ditemukan), memeriksa tracked filename sensitif dan pola private key/token umum memakai `git grep -l`; hanya nama file/jumlah kecocokan yang dilaporkan, bukan nilai secret. Tidak ditemukan kecocokan. Ini pemeriksaan terbatas pada tracked files saat ini, bukan audit seluruh history.
- Python melalui stdin mengimpor httpx/pytest/pip; memeriksa lokasi module dan interpreter di `.venv`, `site.ENABLE_USER_SITE`, metadata `Requires-Python`, serta dependency closure dengan marker environment. Hasil: `unexpected_packages: []`; paket di luar closure hanya pip sebagai alat instalasi.
- Python melalui stdin membandingkan seluruh pin lock dengan metadata paket terpasang dan dua direct requirements: `PASS: 2 direct requirements; 13 exact lock entries match installed packages`.
- PowerShell membuat sembilan dummy tanpa credential: `.env`, `.env.rpl-ch-001-probe`, `apps/api/.env.rpl-ch-001-probe`, serta probe di `.venv`, `__pycache__`, `.pytest_cache`, `node_modules`, `data` dan `reports`. Setiap file diuji dengan `git check-ignore -v`; seluruhnya ignored. File dan folder probe kosong yang dibuat untuk tes dibersihkan tanpa menghapus file pengguna. Tidak ada probe tersisa.

### Hasil acceptance dan pemeriksaan

| Pemeriksaan | Status | Bukti |
|---|---|---|
| Python dan Git dapat dijalankan | PASS | Versi aktual tercantum di atas |
| Interpreter dan pip terisolasi | PASS | Path di apps/api/.venv; base_prefix C:\Python314; user site false |
| httpx dapat diimpor | PASS | Import berhasil; metadata 0.29.0; lokasi module di venv |
| pytest terpasang dan executable | PASS | `python -m pytest --version` → pytest 9.2.0 |
| Dependency konsisten dan minimal | PASS | `No broken requirements found.`; dua direct + 11 transitif + pip; tanpa framework tambahan |
| Pin sesuai environment | PASS | 13 entri lock persis sama; dry-run offline seluruhnya already satisfied |
| Secret/cache/venv/data diabaikan | PASS | Sembilan dummy ignored dan dibersihkan; tidak masuk index |
| .env.example dipertahankan | PASS | Tracked dan tidak ignored; .gitignore tidak perlu diubah |
| Repository/history/branch dipertahankan | PASS | Branch main, HEAD tidak berubah; tidak init/checkout/reset/commit/push |
| Review pengguna | BLOCKED | Menunggu persetujuan untuk Done; bukan kegagalan teknis |

Ini pemeriksaan environment, bukan unit test aplikasi: tidak ada test suite fitur yang dibuat atau dijalankan. Dry-run lock memvalidasi environment saat ini, bukan percobaan instalasi ulang pada mesin baru. Lock ditargetkan Windows/Python 3.14, tanpa hash artifact atau jaminan lintas platform. pip 25.2 dicatat sebagai tooling dan tidak termasuk lock dependency proyek.

### Git dan berkas hasil

Working tree awal bersih. Branch tetap `main`; HEAD `cd207cea41618a78ec18a5a42c3e195741092c74`. Remote `origin` fetch/push: `https://github.com/orvicnus/ResearchIN.git`. Tidak ada remote network operation.

- Dibuat: `apps/api/.venv/` (ignored), `apps/api/requirements.txt`, `apps/api/requirements.lock.txt`.
- Diperbarui: tiket ini dan `tickets/BACKLOG.md` saja.
- Tidak ada staging, commit, push, perubahan execution policy, instalasi global, kode fitur atau pemanggilan OpenAlex.

### Kegagalan awal dan sisa pekerjaan

Percobaan pip pertama gagal karena sandbox menolak socket (`WinError 10013`), diikuti pesan `No matching distribution found` akibat indeks tidak dapat dijangkau. Command yang sama diulang melalui eskalasi akses jaringan dan berhasil. Masalah ini terselesaikan; bukan ketidakcocokan Python/paket. Execution policy sebelum/sesudah tetap Undefined pada semua scope.

Tidak ada blocker teknis tersisa untuk tiket ini. Pengguna perlu meninjau evidence dan menyetujui Done. Review RPL-DOC-001 tetap diperlukan sebelum FEAT-001; tiket fitur belum dimulai. Di VS Code, pilih interpreter `apps/api/.venv/Scripts/python.exe` saat mulai coding; pilihan interpreter IDE belum diubah atau diverifikasi dalam tiket ini.

