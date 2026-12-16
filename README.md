# Dokter Notebook

Aplikasi web untuk **service center laptop / notebook** (satu cabang): penerimaan servis, pelacakan status, sparepart & stok, pembayaran, garansi, laporan, notifikasi WhatsApp, serta **landing page + booking online** untuk pelanggan.

| | Alamat |
|---|---|
| Aplikasi (staf) | http://apps.dokternotebook.com/login |
| Booking pelanggan | http://apps.dokternotebook.com/booking |
| Cek status booking | http://apps.dokternotebook.com/booking/cek |
| Cek status servis | http://apps.dokternotebook.com/cek |
| Cek kesehatan server | http://apps.dokternotebook.com/api/health |

> Domain utama `dokternotebook.com` mengalihkan pengunjung ke halaman booking (lihat [Redirect domain utama](#redirect-domain-utama)).

---

## Daftar isi

- [Fitur](#fitur)
- [Teknologi & arsitektur](#teknologi--arsitektur)
- [Struktur folder](#struktur-folder)
- [Peran & hak akses](#peran--hak-akses)
- [Menjalankan di komputer sendiri](#menjalankan-di-komputer-sendiri)
- [Memasang di shared hosting (cPanel)](#memasang-di-shared-hosting-cpanel)
- [Redirect domain utama](#redirect-domain-utama)
- [Mengatasi masalah](#mengatasi-masalah)
- [Ringkasan API](#ringkasan-api)
- [Keamanan](#keamanan)
- [Riwayat versi](#riwayat-versi)

---

## Fitur

### Untuk pelanggan (tanpa login)

| Halaman | Isi |
|---|---|
| **Landing page + booking** `/booking` | Keunggulan, daftar layanan, cara booking, lalu form 3 langkah: jenis kerusakan & merk → **datang ke toko** atau **dijemput kurir**, tanggal & jam (hari tutup tidak bisa dipilih) → nama & WhatsApp. Pelanggan mendapat **kode booking** (mis. `BK261118003`). |
| **Mode sematan** `/booking?embed=1` | Hanya form booking, untuk ditanam di situs lain (WordPress) lewat `<iframe>`. |
| **Cek booking** `/booking/cek` | Kode booking + 4 digit terakhir no HP → status, jadwal, catatan toko, dan tombol ke progres servis bila unit sudah diterima. |
| **Cek servis** `/cek` | Nomor nota + 4 digit terakhir no HP → tahapan servis, hasil pengecekan, biaya, sisa bayar, masa garansi. |

### Untuk staf

| Modul | Isi |
|---|---|
| **Dashboard** | Servis aktif, siap diambil, pemasukan hari ini/bulan ini, stok menipis, ringkasan booking online. |
| **Terima Servis** | Data pelanggan (auto-isi dari no HP pelanggan lama), unit, SN, password, keluhan, kelengkapan, kondisi fisik, teknisi, estimasi, DP. |
| **Servis** | Daftar + filter/cari, detail, diagnosa, 8 status, riwayat, jasa & sparepart (stok otomatis berkurang/kembali), pembayaran DP/pelunasan/refund, diskon. Unit tidak bisa "Diambil" sebelum lunas (kecuali diizinkan). |
| **Booking Online** | Daftar booking per status; **konfirmasi** (bisa ubah tanggal/jam + catatan), **batal**, tombol **WhatsApp** dengan pesan siap kirim, dan **Terima unit → buat nota** (form nota terisi otomatis dari booking). |
| **Cetak** | Tanda terima (dengan QR cek status) & invoice, siap print A4. |
| **Pelanggan** | Daftar, riwayat servis, total belanja, edit data. |
| **Sparepart & Stok** | Master sparepart, harga beli/jual, stok minimum, barang masuk/keluar/stok opname, riwayat mutasi. |
| **Garansi** | Cek masa garansi (berlaku sejak unit diambil), buat klaim garansi yang tertaut ke nota asal. |
| **Laporan** | Pemasukan harian, per metode bayar, pendapatan jasa, laba kotor sparepart, kinerja teknisi, sparepart terlaris, piutang. |
| **Pengguna** | Tambah/ubah/nonaktifkan akun Pemilik, Admin/Kasir, Teknisi. |
| **Pengaturan** | Identitas toko, catatan nota, template WA, token Fonnte, pengaturan booking (buka/tutup, layanan jemput, jam, hari tutup, kalimat pembuka, template WA konfirmasi) + kode sematan WordPress. |

### WhatsApp

- Tanpa biaya: tombol **WhatsApp** membuka `wa.me` dengan pesan status/konfirmasi yang sudah terisi.
- Opsional otomatis: isi **token Fonnte** di Pengaturan → pesan status servis & konfirmasi booking terkirim otomatis, dan **WA toko mendapat notifikasi setiap booking baru**.

---

## Teknologi & arsitektur

| Bagian | Teknologi | Folder |
|---|---|---|
| Tampilan | SvelteKit 2 (Svelte 5) + Tailwind CSS 4, dibuild jadi **SPA statis** | [`frontend/`](frontend) |
| Backend / REST API | **PHP biasa 8.0+** (tanpa framework, tanpa Composer) · PDO | [`backend/`](backend) |
| Database | MySQL 5.7+ / MariaDB 10.4+ | [`backend/database/`](backend/database) |

```
Browser ──► backend/index.php
              ├─ /api/*                REST API (app/api/*.php) ──► MySQL
              ├─ /sanctum/csrf-cookie  kirim token CSRF
              └─ selain itu            spa.html + /_app  (hasil build SvelteKit)
```

- **Login:** cookie sesi PHP (`httpOnly`) + token CSRF (cookie `XSRF-TOKEN` ↔ header `X-XSRF-TOKEN`). Semua di satu domain.
- **Di server cukup PHP + MySQL**: cocok untuk shared hosting/cPanel. Node.js hanya dipakai di komputer pengembang untuk build tampilan.
- Hak akses dicek di backend, bukan hanya disembunyikan di tampilan.

---

## Struktur folder

```
DokterNotebook/
├─ backend/                      ← folder ini yang diupload ke hosting
│  ├─ index.php                  pintu masuk + daftar route API
│  ├─ .htaccess                  rewrite ke index.php, blokir folder internal
│  ├─ config.example.php         contoh konfigurasi (salin jadi config.php)
│  ├─ app/
│  │  ├─ bootstrap.php           koneksi DB, sesi, CSRF, helper JSON
│  │  ├─ validate.php            validasi input (pesan bahasa Indonesia)
│  │  ├─ domain.php              aturan bisnis: total biaya, garansi, nomor nota, WhatsApp
│  │  └─ api/                    endpoint per modul (auth, services, bookings, ...)
│  ├─ database/
│  │  ├─ schema.sql              struktur tabel lengkap
│  │  ├─ seed.php                buat ulang tabel + data awal (CLI)
│  │  └─ update-booking.sql      pembaruan untuk instalasi lama (tambah booking)
│  ├─ logs/                      error.log & file sesi (terkunci dari web)
│  └─ _app/, spa.html            hasil build tampilan (tidak masuk git)
├─ frontend/                     kode tampilan SvelteKit
│  ├─ src/routes/(app)/          halaman staf (dashboard, servis, booking-masuk, ...)
│  ├─ src/routes/booking/        landing page + form booking + cek booking
│  ├─ src/routes/cek/            cek status servis
│  ├─ src/routes/cetak/          tanda terima & invoice
│  ├─ src/lib/api.ts             klien API (sesi + CSRF, coba ulang otomatis)
│  └─ scripts/copy-to-backend.mjs  salin hasil build ke backend/
├─ deploy/
│  └─ redirect-dokternotebook.com/index.html   halaman redirect domain utama
└─ dist/                         zip siap upload (tidak masuk git)
```

---

## Peran & hak akses

| Menu / aksi | Pemilik | Admin/Kasir | Teknisi |
|---|:-:|:-:|:-:|
| Dashboard, Servis, Pelanggan, Sparepart (lihat) | ✅ | ✅ | ✅ |
| Ubah status, diagnosa, tambah jasa/sparepart | ✅ | ✅ | ✅ (servis miliknya / belum ditugaskan) |
| Terima servis, pembayaran, cetak invoice | ✅ | ✅ | — |
| Booking Online, Garansi, Laporan | ✅ | ✅ | — |
| Kelola stok & sparepart | ✅ | ✅ | — |
| Hapus pembayaran / sparepart | ✅ | — | — |
| Pengguna & Pengaturan | ✅ | — | — |

Teknisi tidak bisa menandai unit "Diambil" dan tidak melihat harga beli sparepart.

---

## Menjalankan di komputer sendiri

Kebutuhan: **PHP 8.0+** (`pdo_mysql`), **MySQL/MariaDB** (mis. XAMPP), **Node.js 20+**.

**1. Database** — buat database kosong (phpMyAdmin atau konsol MySQL):

```sql
CREATE DATABASE dokternotebook CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

**2. Backend**

```bash
cd backend
cp config.example.php config.php
```

Isi data database di `config.php` (untuk XAMPP: host `127.0.0.1`, user `root`, password kosong), lalu:

```bash
php database/seed.php --demo
```

```bash
php -S 127.0.0.1:8000 index.php
```

`--demo` mengisi data contoh (servis, sparepart, booking). Tanpa `--demo` hanya akun & pengaturan. **Perintah seed menghapus semua data yang ada.**

**3. Tampilan** (sekali saja, atau setiap ada perubahan di `frontend/`):

```bash
cd frontend
npm install
npm run build
```

Buka **http://127.0.0.1:8000** (staf) atau **http://127.0.0.1:8000/booking** (pelanggan). Cek: http://127.0.0.1:8000/api/health

**Mode pengembangan tampilan** (hot-reload di http://localhost:5300; `/api` diteruskan ke port 8000):

```bash
cd frontend
npm run dev
```

**Akun awal** (data seed — **ganti password setelah login**):

| Peran | Username | Password |
|---|---|---|
| Pemilik | `owner` | `owner123` |
| Admin/Kasir | `admin` | `admin123` |
| Teknisi | `budi` / `andi` | `teknisi123` |

---

## Memasang di shared hosting (cPanel)

Syarat: PHP 8.0+ dan MySQL. Tidak perlu Node.js, Composer, maupun SSH.

### Menyiapkan paket upload

1. `npm run build` di folder `frontend` (hasil disalin otomatis ke `backend/`).
2. Zip isi folder `backend/` **tanpa** `config.php`, `logs/*.log`, dan `logs/sessions/`.

Paket siap pakai beserta `PANDUAN.txt`, `database-baru.sql`, `database-demo.sql`, dan `update-booking.sql` dibuat di folder `dist/` (tidak masuk git).

### Pemasangan baru

1. cPanel > **MySQL Databases**: buat database + user, lalu *Add User To Database* (ALL PRIVILEGES).
2. phpMyAdmin > **Import** `database-baru.sql` (struktur + akun + pengaturan).
3. Upload & extract paket ke **document root** domain/subdomain (aktifkan *Show Hidden Files* agar `.htaccess` ikut).
4. Ganti nama `config.example.php` → `config.php`, isi nama database, user, dan password **persis** seperti di cPanel; `debug` = `false`.
5. Buka `/api/health` → harus `"database": "OK"`, `"tables": 10`, tanpa `"hint"`.
6. Login sebagai `owner`, **ganti semua password**, lalu isi menu **Pengaturan**.
7. **Hapus** file zip, `.sql`, dan panduan dari folder aplikasi (jangan biarkan bisa diunduh publik).

### Memperbarui instalasi yang sudah berjalan

1. Backup database (phpMyAdmin > Export).
2. Bila pembaruan menambah tabel, impor file `update-*.sql` yang menyertainya (mis. `update-booking.sql`). **Jangan** impor `database-baru.sql` — itu menghapus data.
3. Hapus folder `_app` lama, upload & extract paket baru, timpa file lama. `config.php` tidak ikut di paket, jadi pengaturan database tetap aman.
4. Hapus file zip, `.sql`, dan panduan dari folder aplikasi, lalu cek `/api/health`.

### HTTPS

cPanel > **SSL/TLS Status** > centang domain/subdomain > **Run AutoSSL**. Bila sertifikat sudah terbit tetapi domain tetap tidak memakainya, pasang lewat **SSL/TLS > Manage SSL sites** (*Autofill by Certificate* → *Install*) atau minta support hosting memasang SSL vhost-nya.

---

## Redirect domain utama

File [`deploy/redirect-dokternotebook.com/index.html`](deploy/redirect-dokternotebook.com/index.html) diletakkan di `public_html` domain `dokternotebook.com` untuk mengalihkan pengunjung ke halaman booking (meta refresh + JavaScript + tautan cadangan).

- Situs WordPress di folder yang sama tetap bisa diakses (`/wp-admin`, halaman lain); hanya beranda yang dialihkan karena `index.html` dibaca lebih dulu daripada `index.php`.
- Untuk membatalkan: hapus atau ganti nama `index.html`.
- Setelah SSL subdomain `apps` aktif, ganti `http://apps...` menjadi `https://apps...` di file tersebut.

Alternatif tanpa redirect penuh: arahkan tombol **"Book Now"** di WordPress ke `…/booking#booking`, atau tanam form dengan blok *Custom HTML*:

```html
<iframe src="https://apps.dokternotebook.com/booking?embed=1" style="width:100%;min-height:1100px;border:0" title="Booking servis laptop" loading="lazy"></iframe>
```

---

## Mengatasi masalah

| Gejala | Penyebab umum & solusi |
|---|---|
| `/api/health` → `"database": "GAGAL"` | Isi `config.php` salah (perhatikan awalan nama user cPanel) atau user belum ditambahkan ke database. |
| `"tables"` < 10 atau ada `"hint"` | Impor `database-baru.sql` (pasang baru) atau `update-booking.sql` (pembaruan). |
| `"logs_writable": false` | Ubah permission folder `logs` menjadi 755. |
| Halaman tampil tapi tidak bisa login / langsung keluar | Hapus cookie situs di browser; pastikan membuka alamat yang sama (http vs https). |
| Muncul "500 Server Error" tanpa keterangan | Lihat `logs/error.log`. Untuk sementara set `'debug' => true` di `config.php`, lalu kembalikan ke `false`. |
| Tampilan berantakan / halaman kosong | Folder `_app` atau `spa.html` belum terupload; upload ulang paket. |
| Browser tetap mengalihkan ke alamat lama | Chrome mengingat redirect 301: hapus *Gambar dan file dalam cache* (`Ctrl+Shift+Delete`) atau cek di jendela Incognito. |

---

## Ringkasan API

Semua endpoint di bawah `/api` dan mengembalikan JSON. Permintaan yang mengubah data wajib membawa header `X-XSRF-TOKEN` (ambil dulu `GET /sanctum/csrf-cookie`), **kecuali** `POST /public/booking`.

| Akses | Endpoint |
|---|---|
| Publik | `GET /health`, `POST /login`, `GET /public/settings`, `GET /public/cek?nota=&hp=`, `GET /public/booking-info`, `POST /public/booking`, `GET /public/booking?kode=&hp=` |
| Semua staf | `GET /me`, `POST /logout`, `POST /me/password`, `GET /dashboard`, `GET /technicians`, `GET /services`, `GET/PUT /services/{id}`, `POST /services/{id}/status`, `POST /services/{id}/items`, `DELETE /items/{id}`, `GET /customers`, `GET /customers/lookup`, `GET /customers/{id}`, `GET /spareparts`, `GET /stock-movements` |
| Pemilik & Admin | `POST /services`, `POST /services/{id}/payments`, `PUT /customers/{id}`, `POST /spareparts`, `PUT /spareparts/{id}`, `POST /spareparts/{id}/stock`, `GET /warranty`, `GET /reports`, `GET /bookings`, `GET/PUT /bookings/{id}` |
| Pemilik | `DELETE /payments/{id}`, `DELETE /spareparts/{id}`, `GET/POST /users`, `PUT /users/{id}`, `GET/PUT /settings` |

Kode status: `401` belum login, `403` tidak berhak / token CSRF kedaluwarsa (`errors.csrf`, tampilan otomatis mencoba ulang), `404` tidak ditemukan, `422` validasi gagal (`message` + `errors`), `429` terlalu banyak percobaan.

---

## Keamanan

- `config.php`, `app/`, `database/`, `logs/`, dan file berawalan titik **terkunci dari web** lewat `.htaccess` (kompatibel Apache 2.2/2.4 & LiteSpeed); `/.well-known` tetap terbuka untuk AutoSSL.
- Password disimpan dengan bcrypt; sesi `httpOnly` + `SameSite=Lax`; semua query memakai prepared statement.
- Login dibatasi 10 kali gagal per 10 menit; cek status dibatasi 30 kali per menit; booking dibatasi 5 per jam per IP, 3 booking aktif per no HP, plus jebakan bot (honeypot).
- Cek status publik hanya bisa dengan nomor nota/kode booking **dan** 4 digit terakhir no HP.
- Setelah memasang: **ganti semua password bawaan**, aktifkan HTTPS, dan backup database secara rutin.

---

## Riwayat versi

Pengembangan berjalan di branch `roy/2026-11-17`; `main` masih berisi versi awal.

| Commit | Perubahan |
|---|---|
| `90cbc7b` | Modul **Booking Online** + landing page `/booking`, cek booking, menu staf, pengaturan booking |
| `0f113b9` | Backend diganti **PHP biasa** (tanpa framework) agar ringan untuk shared hosting; `/api/health` |
| `34dd21d` | Tampilan jadi SPA statis yang dilayani backend (tanpa Node.js di server) |
| `ae47162` | Versi Laravel 12 + MySQL + SvelteKit |
| `7887178` | Versi awal Next.js + SQLite |
