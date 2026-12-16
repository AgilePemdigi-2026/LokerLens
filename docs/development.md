# Catatan Pengembangan LokerLens

Dokumen ini untuk anggota tim yang mengembangkan LokerLens di laptop. Cara memasang dari nol ada di [README.md bagian "Instalasi dari Nol"](../README.md#instalasi-dari-nol). Cara menjalankan test ada di [testing.md](testing.md), dan Docker/deploy ada di [deploy.md](deploy.md).

---

## 1. Dokumen sumber

Dokumen sumber (SRS, Data Mockup, Sprint Planning) disimpan di `docs/referensi/` dan **tidak masuk git** karena berisi data pribadi anggota. Mintalah salinannya ke anggota tim.

---

## 2. Tampilan (Vite)

Saat mengubah tampilan, pakai `npm run dev` (dari `web/`) sebagai ganti `npm run build`, supaya perubahan CSS/JS langsung terlihat tanpa build ulang. Jalankan di terminal terpisah dari `php artisan serve`.

---

## 3. Seeder dan database

- `php artisan migrate --seed` **tidak** membuat data contoh. `DatabaseSeeder` hanya berisi data yang dibutuhkan server produksi (saat ini kosong).
- Data contoh (akun demo + kasus contoh) selalu lewat `DemoSeeder`:
  ```bash
  php artisan db:seed --class=DemoSeeder
  ```
  `DemoSeeder` dan `LokerLensSeeder` menolak berjalan jika `APP_ENV=production`.
- Untuk mengulang database dari awal (semua tabel dihapus lalu dibuat ulang):
  ```bash
  php artisan migrate:fresh --seeder=DemoSeeder
  ```

---

## 4. Mode preview `/dev` (khusus laptop)

Untuk mengecek tampilan dengan cepat:

1. Tambahkan `DEV_PREVIEW=true` di `web/.env` (pastikan `APP_ENV=local`).
2. Jalankan `php artisan migrate:fresh --seeder=DemoSeeder`.
3. Buka `http://localhost:8000/dev`.

Di sana ada tombol "Masuk sebagai Masyarakat/Analis/Kepala Bidang" (login dengan akun demo seeder) dan daftar tautan ke semua halaman per peran, memakai ID kasus dari seeder untuk setiap status. Aturan login dan hak akses tetap berlaku, jadi halaman peran lain tetap ditolak.

Jika `DEV_PREVIEW` bukan `true` atau `APP_ENV` bukan `local`, route `/dev` sama sekali tidak terdaftar. **Jangan aktifkan di server sungguhan.**

---

## 5. API ML

### Menjalankan bersama Laravel

Fitur **Periksa Lowongan Kerja** memanggil API ML. Buka **dua terminal**:

```bash
# Terminal 1: API ML (dari dalam ml/, venv aktif)
cd ml
.venv\Scripts\activate                  # macOS/Linux: source .venv/bin/activate
uvicorn api.app:app --port 8001
# tunggu sampai muncul "Uvicorn running on http://127.0.0.1:8001"

# Terminal 2: Laravel (dari dalam web/)
cd web
php artisan serve
```

Pastikan `web/.env` berisi `ML_API_URL=http://localhost:8001` (sudah ada di `.env.example`). Format request/response API ada di [architecture.md §5](architecture.md#5-rencana-integrasi-laravel--api-ml).

### Mengecek API

Dari dalam `ml/`:

```bash
curl http://localhost:8001/health       # {"status":"ok", ...}
python api/uji_contoh.py                # uji 3 lowongan asli + 3 palsu
```

### Jika API ML mati atau timeout

Pengaduan tetap tersimpan dengan tampilan *Menunggu klasifikasi*. Setelah API menyala lagi, jalankan dari dalam `web/`:

```bash
php artisan lokerlens:klasifikasi-ulang
```

### Ambang prioritas tinggi

Ambang prioritas tinggi (default 70) diatur di `LOKERLENS_AMBANG_PRIORITAS` (`web/.env`). Skor yang **sama dengan atau di atas** ambang masuk antrean Analis. Kalau ambang diubah, samakan juga `ambang_prioritas_tinggi` di `ml/models/model_lokerlens_meta.json`.

---

## 6. Paket Python dan model

Ada dua daftar paket di `ml/`:

| File | Isi | Dipakai untuk |
|---|---|---|
| `requirements-api.txt` | Hanya paket API ML (FastAPI, Uvicorn, scikit-learn, dll.) | Menjalankan API, dan dipakai `ml/Dockerfile` |
| `requirements.txt` | Lengkap: termasuk scraping/OCR (`easyocr`) dan `pandas` | Melatih model, notebook, scraping |

```bash
cd ml
python -m venv .venv
.venv\Scripts\activate                  # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

**Jangan memasang `Sastrawi`.** Model dilatih tanpa Sastrawi, dan API akan menolak menyala kalau Sastrawi terpasang.

### Melatih ulang model

- Model produksi dilatih di `ml/notebooks/LokerLens_Training_Model.ipynb`. Notebook ini membandingkan Naive Bayes, Logistic Regression, SVM, dan Random Forest (semuanya dengan TF-IDF); model terpilih adalah Logistic Regression. Hasilnya `ml/models/model_lokerlens.joblib` (beserta `model_lokerlens_meta.json`). File inilah yang dimuat API.
- Evaluasi model ada di `ml/notebooks/LokerLens_Evaluasi_Model.ipynb`. Ringkasan analisisnya di `Laporan_Analisis_Evaluasi_LokerLens.txt` (root repo).
- Skrip `retrain_model_lokerlens.py` (jalankan dari root repo: `python retrain_model_lokerlens.py`) melatih **model kandidat** dari `ml/data/processed/dataset_lokerlens_bersih.csv`, menyimpannya sebagai `ml/models/model_lokerlens_candidate.joblib`, lalu membandingkannya dengan model lama (hasil di `ml/reports/`). Model produksi tidak ditimpa otomatis.
