# Sistem Penilaian Kinerja PKWT — Biznet

## Description

**Sistem Penilaian Kinerja PKWT — Biznet** adalah aplikasi berbasis web untuk mendigitalisasi, menstandarisasi, dan mendokumentasikan proses evaluasi kinerja karyawan Perjanjian Kerja Waktu Tertentu (PKWT) di lingkungan Biznet. 

Sistem ini dirancang dengan arsitektur monolitik modular berbasis **MVC (Model-View-Controller)** menggunakan **PHP 8.2+ (Laravel)**, **Bootstrap 5**, **JavaScript**, dan **MySQL 8**. Aplikasi ini mendukung alur persetujuan berjenjang (*multi-level approval*), pemantauan sisa masa berlaku kontrak secara otomatis, serta pelaporan hasil evaluasi guna membantu tim Human Capital (HC) mengambil keputusan yang objektif terkait perpanjangan kontrak PKWT, pengangkatan menjadi karyawan tetap (PKWTT), maupun penyelesaian hubungan kerja.

---

## Features

* **Manajemen Data PKWT & Pemantauan Kontrak:** Pengelolaan data master karyawan kontrak (NIK, Nama, Jabatan, Divisi/Cabang, Tanggal Mulai & Berakhir Kontrak) yang dilengkapi indikator status peringatan dini (*H-60*, *H-30*, *H-14*, dan *Expired*).
* **Konfigurasi Periode & Kriteria Penilaian:** Pengaturan siklus evaluasi (Evaluasi 3 Bulanan, 6 Bulanan, atau Akhir Kontrak), pembobotan aspek penilaian (KPI, Kedisiplinan, Sikap Kerja, Kerja Sama Tim, Inisiatif), serta skala penilaian terstandar (1–5).
* **Multi-Level Approval Workflow:** Alur penilaian terstruktur dalam 4 tahap:
  1. Pembuatan sesi otomatis pada *H-45* sebelum kontrak berakhir.
  2. Penilaian dan rekomendasi awal oleh Atasan Langsung (*Penilai 1*).
  3. Peninjauan, catatan tambahan, dan persetujuan/revisi oleh Manager/Head (*Penilai 2*).
  4. Validasi akhir dan penetapan status kontrak resmi oleh HR Manager (*Finalisasi HC*).
* **Kalkulasi Skor Real-Time:** Perhitungan nilai terbobot secara otomatis pada sisi klien menggunakan JavaScript saat formulir penilaian diisi.
* **Notifikasi & Pengingat Otomatis:** Pengiriman notifikasi via email dan *in-app* kepada penilai saat sesi evaluasi dibuka serta pengingat berkala (*reminder*) mendekati tenggat waktu.
* **Dashboard Monitoring & Ekspor Laporan:** Ringkasan jumlah kontrak yang akan berakhir, status progres penilaian (*Draft*, *Submitted*, *Reviewed*, *Approved*), distribusi nilai, serta fitur unduh Berita Acara (PDF) dan rekapitulasi data (Excel/CSV).
* **Audit Trail & Keamanan:** Pencatatan riwayat setiap perubahan skor, revisi, dan persetujuan lengkap dengan informasi pengguna dan *timestamp*, didukung RBAC (*Role-Based Access Control*).

---

## Requirements

Pastikan lingkungan server atau komputer lokal memenuhi prasyarat perangkat lunak berikut:

* **PHP:** Versi `8.2` atau lebih baru (dengan ekstensi aktif: `BCMath`, `Ctype`, `Fileinfo`, `JSON`, `Mbstring`, `OpenSSL`, `PDO`, `Tokenizer`, `XML`, `GD` atau `Imagick`)
* **Composer:** Versi `2.x`
* **Database:** `MySQL 8.0+`
* **Frontend / Asset Bundler (Opsional):** `Node.js` (v18+) & `NPM`
* **Web Server:** `Nginx` atau `Apache` (untuk lingkungan produksi)


## Configuration

Buka file `.env` pada direktori utama proyek dan sesuaikan parameter konfigurasi aplikasi, koneksi database MySQL 8, serta layanan SMTP untuk notifikasi email:

```env
APP_NAME="Sistem Penilaian PKWT Biznet"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

# Konfigurasi Database MySQL 8
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=biznet_pkwt_eval
DB_USERNAME=root
DB_PASSWORD=

# Konfigurasi Email (Notifikasi & Reminder H-45)
MAIL_MAILER=smtp
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_USERNAME=your_smtp_username
MAIL_PASSWORD=your_smtp_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS="hc-system@biznetnetworks.com"
MAIL_FROM_NAME="${APP_NAME}"
```

Setelah database dikonfigurasi, jalankan migrasi tabel dan *seeder* data master (termasuk data *roles* default: Admin HC, Penilai 1, Penilai 2, HR Manager, dan Karyawan PKWT):

```bash
php artisan migrate --seed
```

---

## How to Run

1. **Menjalankan Server Pengembangan Lokal**
   Jalankan perintah berikut untuk memulai server lokal Laravel:
   ```bash
   php artisan serve
   ```
   Buka browser dan akses alamat `http://localhost:8000`.

2. **Menjalankan Task Scheduler (Notifikasi & Sesi Evaluasi Otomatis)**
   Sistem menggunakan *Laravel Task Scheduling* untuk memicu pembuatan sesi evaluasi pada **H-45** dan mengirimkan email pengingat berkala.
   * **Untuk pengujian lokal:**
     ```bash
     php artisan schedule:work
     ```
   * **Untuk lingkungan server produksi (Linux Cron Job):**
     Tambahkan entri berikut ke dalam `crontab -e`:
     ```bash
     * * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
     ```

---

## Project Structure

Struktur direktori utama aplikasi mengikuti standar arsitektur MVC Laravel:

```text
pkwt-evaluation-biznet/
├── app/
│   ├── Console/Commands/       # Command Artisan terjadwal (cek kontrak H-45 & reminder email)
│   ├── Exports/                # Class untuk ekspor laporan ke Excel/CSV
│   ├── Http/
│   │   ├── Controllers/        # Controller untuk Dashboard, Karyawan, Kontrak, Evaluasi, & Laporan
│   │   ├── Middleware/         # Middleware RBAC & pembatasan hak akses struktur organisasi
│   │   └── Requests/           # Form Request untuk validasi input sisi server
│   ├── Models/                 # Eloquent Models (User, Employee, Contract, Evaluation, ApprovalLog)
│   ├── Notifications/          # Template notifikasi email & in-app
│   └── Policies/               # Otorisasi akses per jenjang penilai
├── database/
│   ├── migrations/             # Skema tabel database (users, employees, contracts, evaluations, dll.)
│   └── seeders/                # Data awal roles, kriteria penilaian, dan akun default
├── public/
│   ├── css/                    # Custom stylesheet pendamping Bootstrap 5
│   └── js/                     # Script kalkulasi skor real-time & interaktivitas AJAX/fetch
├── resources/
│   └── views/                  # Template Blade (Layouts, Auth, Dashboard, Forms, PDF Berita Acara)
├── routes/
│   ├── web.php                 # Definisi routing aplikasi web
│   └── console.php             # Penjadwalan tugas otomatis (Task Scheduling)
├── .env.example                # Contoh konfigurasi environment
├── composer.json               # Daftar dependensi PHP & Laravel
└── README.md                   # Dokumentasi proyek
```

---

## Contributors

Proyek ini dikembangkan dan dikelola oleh tim pengembang sistem informasi internal **Biznet**:

* **Human Capital Systems Team — Biznet** (*Product Owner & Domain Expert*)
* **Full-Stack Web Developer** (*Arsitektur Backend Laravel, Database MySQL, & Integrasi Frontend Bootstrap 5*)
* **Quality Assurance & DevOps** (*Pengujian Alur Approval, Keamanan RBAC, & Konfigurasi Server*)

---
© 2026 Human Capital Information System — **Biznet**.