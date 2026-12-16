# Pengujian LokerLens

LokerLens diuji dengan dua cara:

| Jenis test | Jumlah | Lokasi | Perintah (dari `web/`) |
|---|---|---|---|
| PHPUnit (unit + feature) | 300 test | `web/tests/` | `php artisan test` |
| BDD (Behat + Mink) | 55 skenario | `web/bdd/features/` | `composer test-bdd` (dari `web/bdd/`) |

Jumlah di atas dicek pada 16 Desember 2026 dari branch `main` (commit `6f6a684`): 300 test PHPUnit lulus semua (1.976 assertion), dan ada 55 `Scenario` di `web/bdd/features/`.

---

## 1. PHPUnit

Test PHPUnit memakai SQLite di memori, jadi tidak perlu menyiapkan database MySQL.

```bash
cd web
php artisan test
```

---

## 2. Test BDD (Behat)

55 skenario ada di `web/bdd/features/`, satu file per fitur:
- **15 skenario Sprint 1** dari SRS Appendix B (Table B.2–B.5);
- **32 skenario Sprint 2** dari user story baru US-05 s.d. US-12 (Table B.6–B.13), yang perlu ditambahkan ke SRS. Daftarnya ada di [laporan_kondisi_bdd.md bagian 8](laporan_kondisi_bdd.md);
- **6 skenario US-04 tambahan** (issue #8): 4 untuk halaman Surat dan 2 untuk Surat Teguran, juga perlu ditambahkan ke SRS. Daftarnya ada di [laporan_kondisi_bdd.md bagian 9 dan 10](laporan_kondisi_bdd.md);
- **2 skenario alur lintas aktor** (`alur_pengaduan.feature`): skor 85% berjalan Masyarakat → Analis → Kepala Bidang → Masyarakat; skor 55% langsung *Selesai - Risiko Rendah* dan tidak masuk ke Analis (BR-05).

Behat dipasang sebagai project Composer terpisah di `web/bdd/`, supaya paket aplikasi Laravel tidak berubah. Perbedaan kalimat skenario dengan SRS dijelaskan di [laporan_kondisi_bdd.md bagian 6](laporan_kondisi_bdd.md).

### Persiapan (sekali saja)

1. Nyalakan MySQL (Laragon: Start All, XAMPP: Start MySQL), lalu buat database kosong **`lokerlens_testing`** dengan collation `utf8mb4_unicode_ci` (HeidiSQL/phpMyAdmin). Isinya **dihapus dan diisi seeder** sebelum setiap skenario, jadi jangan pakai database lain.
2. Dari dalam `web/`:
   ```bash
   composer install --working-dir=bdd
   copy .env.behat.example .env.behat          # macOS/Linux: cp
   php artisan key:generate --env=behat
   ```
   Kalau user/password MySQL Anda bukan `root`/kosong, ubah di `web/.env.behat`.

**Setelah `git pull`:** paket BDD bisa bertambah (misalnya `symfony/mime`, dibutuhkan saat Behat mengirim form). Jalankan lagi dari dalam `web/`:

```bash
composer install --working-dir=bdd
```

Kalau langkah ini terlewat, skenario yang login atau mengirim form gagal dengan pesan *"Mime component is not installed"*.

**Catatan untuk pengguna XAMPP (phpMyAdmin):**

- *Membuat database:* buka XAMPP Control Panel, tekan **Start** pada Apache dan MySQL, lalu buka `http://localhost/phpmyadmin`. Klik **New** (Baru) di panel kiri, isi nama database `lokerlens_testing`, pilih collation **`utf8mb4_unicode_ci`**, lalu klik **Create** (Buat). Database cukup dibuat kosong. Tabel dan datanya diisi otomatis oleh test.
- *MySQL memakai password:* isi di `web/.env.behat` (bukan `web/.env`), lalu simpan:
  ```dotenv
  DB_USERNAME=root
  DB_PASSWORD=password_mysql_anda
  ```
  Kalau password mengandung spasi atau `#`, beri tanda kutip, misalnya `DB_PASSWORD="kata sandi#1"`. File `.env.behat` tidak ikut ter-commit, jadi password Anda tidak tersebar.

### Menjalankan (buka terminal terpisah)

```powershell
# Terminal 1 (dari web/): server Laravel khusus test, memakai .env.behat
$env:APP_ENV="behat"; php artisan serve --port=8010
#   macOS/Linux: APP_ENV=behat php artisan serve --port=8010

# Terminal 2 (dari ml/, venv aktif): hanya untuk skenario @ml
uvicorn api.app:app --port 8001

# Terminal 3: hanya untuk skenario @javascript (Chrome tanpa jendela)
& "C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --headless=new --remote-debugging-port=9222 --user-data-dir="$env:TEMP\chrome-behat"
#   Sesuaikan lokasi chrome.exe. macOS: "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" ...

# Terminal 4 (dari web/bdd/): cara yang disarankan
composer test-bdd                                        # semua 55 skenario + laporan HTML
composer test-bdd -- --tags="~@javascript&&~@ml"         # 51 skenario: hanya butuh Terminal 1
composer test-bdd -- --tags="@javascript"                # 3 skenario: butuh Terminal 1 + 3
composer test-bdd -- --tags="@ml"                        # 1 skenario: butuh Terminal 1 + 2
composer test-bdd -- features/buat_surat.feature         # satu fitur saja
```

Argumen setelah `--` diteruskan ke Behat. **Jalankan lewat `composer test-bdd`, jangan memanggil `behat` langsung**, supaya laporan HTML diberi nama yang jelas dan laporan lama dibersihkan otomatis.

### Laporan HTML

Selain hasil di terminal, setiap run membuat laporan HTML (paket `emuse/behat-html-formatter`, sudah ikut terpasang lewat `composer install --working-dir=bdd`).

- Lokasi: `web/bdd/laporan/hasil-test-bdd_<tanggal>_<jam>.html`, misalnya `hasil-test-bdd_2026-10-28_15-38.html`. Setiap run membuat file baru. Kalau ada dua run di menit yang sama, detiknya ikut ditambahkan ke nama file.
- Isi: ringkasan jumlah Feature, skenario, dan langkah yang lulus/gagal (dengan grafik), lalu daftar per Feature dan per skenario beserta langkah-langkahnya.
- Buka file tersebut di browser (klik dua kali di File Explorer). Tampilan laporan memuat Bootstrap dan Chart.js dari internet, jadi butuh koneksi supaya rapi.
- `composer test-bdd` menjalankan `web/bdd/ganti_nama_laporan.php`, yang menjalankan Behat lalu mengganti nama laporan terbaru. Laporan tetap diganti nama walaupun ada skenario yang gagal.
- **Laporan tidak menumpuk:** setelah ganti nama, hanya **5 laporan terbaru** yang disimpan. Laporan yang lebih lama dan sisa file `Twig_*.html` dihapus otomatis. Laporan final yang di-track Git tidak pernah dihapus.
- Kalau terlanjur menjalankan Behat langsung, laporannya bernama `Twig_<tanggaljam>.html`. Ganti namanya dengan `php ganti_nama_laporan.php` dari `web/bdd/`.
- Folder `web/bdd/laporan/` tidak ikut di-commit (lihat `.gitignore`), kecuali `assets/` dan laporan final sprint `hasil-test-bdd_2026-10-28_15-38.html`.
- Pengaturannya ada di bagian `formatters` dan `extensions` di `web/bdd/behat.yml`.

### Mode demo (menonton skenario berjalan)

Untuk presentasi atau mencari penyebab skenario gagal, semua skenario bisa dijalankan di Chrome yang **terlihat**, dengan jeda antar langkah. Profilnya `demo` di `web/bdd/behat.yml`. Profil biasa (`composer test-bdd`) tetap cepat dan tanpa jendela.

1. Nyalakan server test (Terminal 1) dan API ML (Terminal 2) seperti biasa.
2. Kalau Chrome headless dari Terminal 3 masih menyala, tutup dulu (keduanya memakai port 9222).
3. Buka Chrome yang **terlihat**, yaitu **tanpa** `--headless`, dengan remote debugging port 9222:
   ```powershell
   & "C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="$env:TEMP\chrome-behat-demo" --no-first-run --password-store=basic --disable-features=PasswordLeakDetection,PasswordManagerOnboarding,AutofillServerCommunication
   #   Sesuaikan lokasi chrome.exe (kadang di "C:\Program Files\Google\Chrome\Application\chrome.exe").
   #   macOS: "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-behat-demo --no-first-run --password-store=basic --disable-features=PasswordLeakDetection,PasswordManagerOnboarding,AutofillServerCommunication
   ```
   - `--user-data-dir` membuat profil Chrome terpisah, jadi Chrome pribadi Anda tidak terganggu.
   - `--password-store=basic` dan `--disable-features=...` mematikan pengelola kata sandi Chrome, supaya tidak ada pop-up "Simpan sandi?" atau isian otomatis yang mengganggu form login saat demo.
   - Kalau ketikan tidak masuk ke isian (bisa terjadi di Chrome yang terlihat), test mengisinya lewat JavaScript lalu memeriksanya lagi. Kalau tetap kosong, langkah gagal dengan pesan *"Isian ... tetap kosong setelah diisi"*.
   - Biarkan jendela Chrome itu terbuka sampai test selesai. Kalau ditutup, skenario berikutnya gagal dengan pesan *"Connection has unexpectedly closed"*.
4. Dari `web/bdd/`:
   ```powershell
   composer test-bdd-demo                                  # semua skenario, jeda 1 detik per langkah (±11 menit)
   $env:BDD_JEDA="0"; composer test-bdd-demo               # tanpa jeda, untuk cek cepat (±7 menit)
   $env:BDD_JEDA="2"; composer test-bdd-demo               # jeda 2 detik (boleh pecahan, mis. 0.5)
   composer test-bdd-demo -- features/beranda.feature      # satu fitur saja
   #   macOS/Linux: BDD_JEDA=2 composer test-bdd-demo
   ```
   Laporan HTML tetap dibuat dan diganti namanya seperti `composer test-bdd`.

Kalau Chrome di port 9222 ternyata headless, mode demo berhenti dengan pesan yang menjelaskan cara membuka Chrome yang terlihat.

### Screenshot saat gagal

Kalau ada langkah yang gagal, tampilan halaman disimpan otomatis ke `web/bdd/laporan/screenshot/` (tidak ikut di-commit). Nama filenya berisi tanggal-jam, nama fitur, dan baris langkah, misalnya `2026-11-10_13-37-04_beranda_baris-11.png`.
- Di mode demo dan skenario `@javascript`, hasilnya gambar `.png`.
- Di mode biasa (tanpa browser), hasilnya file `.html` yang bisa dibuka di browser.

### Pengaman

Test berhenti sebelum menyentuh data jika `DB_DATABASE` di `.env.behat` tidak diakhiri `_testing`, atau jika server di port 8010 tidak memakai `.env.behat`. Pengecekannya memakai `APP_KEY`: cookie dari server harus sah menurut `APP_KEY` di `.env.behat`, jadi `APP_KEY` di `.env.behat` wajib berbeda dari `.env` (buat dengan `php artisan key:generate --env=behat`). Skenario `@ml` berhenti dengan pesan jelas jika API ML belum menyala.
