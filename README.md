# LokerLens

Sistem web untuk membantu instansi pemerintah mendeteksi dan menindaklanjuti lowongan kerja yang mencurigakan.

![Laravel 13](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white) ![PHP 8.4](https://img.shields.io/badge/PHP-8.4-777BB4?logo=php&logoColor=white) ![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MySQL 8.4](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

**Live Demo:** https://lokerlens.caiis.ai.id

<!-- TODO: tambahkan screenshot di docs/assets/ -->

## Overview

LokerLens adalah aplikasi web untuk mendeteksi lowongan kerja yang mencurigakan. Aplikasi ini menggabungkan sistem pengaduan masyarakat dengan model *machine learning* yang menilai teks lowongan, lalu meneruskan hasilnya kepada petugas instansi pemerintah untuk ditindaklanjuti.

Tujuan LokerLens adalah membantu petugas menyaring laporan lowongan kerja, sehingga mereka tidak perlu memeriksa setiap laporan satu per satu dan bisa fokus pada laporan yang paling berisiko.

Masyarakat cukup menempelkan teks lowongan, lalu LokerLens langsung memberi **skor kecurigaan 0–100%** beserta **kata pemicu**, yaitu kata-kata yang membuat lowongan terlihat mencurigakan. Lowongan dengan skor ≥70% diteruskan ke Analis untuk ditinjau, lalu Kepala Bidang memutuskan tindak lanjutnya, hingga penerbitan Surat Teguran atau Laporan Polisi. Skor dari model bersifat rekomendasi, dan keputusan akhir tetap berada di tangan petugas.

## Fitur Utama

| Peran | Fitur |
|---|---|
| Masyarakat | Periksa lowongan (skor kecurigaan + kata pemicu), pantau status dan riwayat pengaduan |
| Analis | Dashboard, antrean prioritas tinggi (cari/filter/urutkan), tinjau lowongan, riwayat tinjauan |
| Kepala Bidang | Dashboard, keputusan tindak lanjut, terbitkan Surat Teguran/Laporan Polisi, arsip kasus |

## Cara Kerja

1. **Masyarakat** memeriksa lowongan dan langsung melihat skor kecurigaan serta kata pemicu.
2. Skor **≥70%** masuk antrean **Analis**. Di bawah itu, kasus selesai sebagai *Selesai - Risiko Rendah*.
3. **Analis** menandai lowongan *Terkonfirmasi Mencurigakan* (diteruskan ke Kepala Bidang) atau *Tidak Terbukti* (kasus ditutup).
4. **Kepala Bidang** memutuskan *Tindaklanjuti* atau *Tidak Ditindaklanjuti*.
5. Untuk kasus yang ditindaklanjuti, Kepala Bidang menerbitkan **Surat Teguran/Laporan Polisi**, lalu kasus *Selesai*.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Web | Laravel 13 (PHP 8.4), Blade, Laravel Breeze, Tailwind CSS, Alpine.js, Vite |
| Basis data | MySQL 8.4 |
| Machine learning | Python 3.13, scikit-learn (TF-IDF + Logistic Regression) |
| API ML | FastAPI + Uvicorn (port 8001) |
| Deploy | Docker Compose, dijalankan dengan Coolify |

## Instalasi dari Nol

| Alat | Versi | Dipakai di |
|---|---|---|
| Git | terbaru | Cara 1 & 2 |
| Docker Desktop | terbaru | Cara 1 |
| PHP + Composer | PHP 8.4, Composer 2 | Cara 2 |
| Node.js + npm | Node.js 24 | Cara 2 |
| MySQL | 8.x (mis. dari Laragon/XAMPP) | Cara 2 |
| Python | 3.13 | Cara 2 |

```bash
git clone https://github.com/AgilePemdigi-2026/LokerLens.git
cd LokerLens
```

LokerLens bisa dijalankan dengan dua cara. Pilih salah satu saja:
- **Cara 1 – Docker**: web, API ML, dan database dijalankan sekaligus di dalam container. Cocok jika laptop sudah memiliki Docker Desktop, karena tidak perlu memasang PHP, MySQL, dan Python satu per satu.
- **Cara 2 – Manual**: setiap bagian dipasang dan dijalankan langsung di laptop. Cocok jika sudah terbiasa memakai Laragon/XAMPP atau ingin mengubah kode.

### Cara 1 – Docker

1. Nyalakan Docker Desktop, lalu salin pengaturan contoh (dari root repo):
   ```bash
   cp .env.docker-lokal.example .env       # Windows PowerShell: copy .env.docker-lokal.example .env
   ```
2. Buka `.env`, lalu isi `DB_PASSWORD` dan `DB_ROOT_PASSWORD` (bebas, mis. `lokal123`) serta `APP_KEY`. Buat `APP_KEY` dengan perintah ini, lalu salin hasilnya (diawali `base64:`):
   ```bash
   docker run --rm php:8.4-cli php -r "echo 'base64:'.base64_encode(random_bytes(32)).PHP_EOL;"
   ```
3. Bangun dan jalankan container `web`, `ml`, `db` (build pertama ±5–10 menit), lalu isi akun demo:
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.local.yml up --build -d
   docker compose -f docker-compose.yml -f docker-compose.local.yml exec web php artisan db:seed --class=DemoSeeder --force
   ```
4. Buka **http://localhost:8080**. Panduan lengkap dan solusi masalah ada di [docs/deploy.md](docs/deploy.md).

### Cara 2 – Manual

**a. API ML** (terminal 1, dari root repo):
```bash
cd ml
python -m venv .venv
.venv\Scripts\activate                  # macOS/Linux: source .venv/bin/activate
pip install -r requirements-api.txt
uvicorn api.app:app --port 8001         # biarkan terminal ini tetap terbuka
```

**b. Aplikasi web** (terminal 2, dari root repo):
```bash
cd web
composer install
npm install
cp .env.example .env                    # Windows PowerShell: copy .env.example .env
php artisan key:generate
```

**c. Database.** Nyalakan MySQL, lalu buat database kosong bernama `lokerlens` (collation `utf8mb4_unicode_ci`) lewat HeidiSQL/phpMyAdmin. Lalu sesuaikan `DB_DATABASE` (`lokerlens`), `DB_USERNAME` (bawaan `root`), dan `DB_PASSWORD` (bawaan kosong) di `web/.env` dengan MySQL Anda.

**d–f. Isi database, lalu jalankan** (masih dari `web/`):
```bash
php artisan migrate
php artisan db:seed --class=DemoSeeder  # akun demo + kasus contoh
php artisan storage:link                # tautan public/storage, sama seperti di server
npm run build
php artisan serve
```

Buka **http://localhost:8000**. `web/.env` sudah berisi `ML_API_URL=http://localhost:8001`, jadi web langsung terhubung ke API ML dari langkah a.

## Akun Demo

| Peran | Email | Kata sandi |
|---|---|---|
| Masyarakat | `masyarakat@lokerlens.test` | `password123` |
| Analis | `budi.analis@lokerlens.go.id` | `password123` |
| Kepala Bidang | `rizky.kb@lokerlens.go.id` | `password123` |

Akun ini **hanya ada di laptop** setelah menjalankan `DemoSeeder`. Akun demo **tidak ada di server produksi**, dan seeder memang menolak berjalan jika `APP_ENV=production`.

## Struktur Folder

```
LokerLens/
├── web/                       aplikasi Laravel (jalankan composer/artisan/npm dari sini)
├── ml/                        machine learning (Python)
│   ├── models/                model terlatih .joblib + meta .json (ikut di git)
│   └── data/                  dataset (data/raw/ tidak masuk git)
├── docs/                      dokumentasi proyek
├── docker-compose.yml         Docker untuk server (Coolify)
└── docker-compose.local.yml   tambahan Docker untuk laptop
```

## Dokumentasi

| Dokumen | Isi |
|---|---|
| [docs/prd.md](docs/prd.md) | Masalah, tujuan, aktor, fitur, dan alur kasus |
| [docs/requirements.md](docs/requirements.md) | Kebutuhan fungsional & non-fungsional sesuai SRS beserta pelacakannya ke kode |
| [docs/architecture.md](docs/architecture.md) | Hubungan web, ML, dan database, termasuk format API ML |
| [docs/design.md](docs/design.md) | Halaman per peran, teks tombol/pesan, warna, dan font |
| [docs/deploy.md](docs/deploy.md) | Menjalankan dengan Docker di laptop dan deploy ke Coolify |
| [docs/testing.md](docs/testing.md) | Menjalankan test PHPUnit (300 test) dan BDD Behat (55 skenario) |
| [docs/development.md](docs/development.md) | Catatan pengembang: seeder, mode preview `/dev`, API ML, melatih ulang model |
| [docs/laporan_kondisi_bdd.md](docs/laporan_kondisi_bdd.md) | Asal-usul skenario BDD dan perbedaannya dengan SRS |
| [docs/ui-*.md](docs/) | Catatan tampilan halaman: dashboard Analis, dashboard Kepala Bidang, riwayat pengaduan, arsip kasus |

## Tim

**Kelompok 4** – mata kuliah Pembangunan Perangkat Lunak, Kelas I4, Program Studi S1 Sistem Informasi, Fakultas Sains dan Teknologi, Universitas Airlangga, 2026.

| Nama | NIM |
|---|---|
| Adela Ulin Nadhroh | 187241021 |
| Tan Steven Manuel | 187241052 |
| Gendhis Putri Hatmanti | 187241076 |
| Reyhan Fachrizky Pasha | 187241113 |
