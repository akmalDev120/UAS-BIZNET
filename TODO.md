# Development Roadmap & Task Checklist (`TODO.md`)

## Sistem Penilaian Kinerja PKWT — Biznet

> **Panduan Penggunaan untuk Vibe Coding:**
> Kerjakan tugas secara berurutan dari **Fase 1** hingga **Fase 6**. Tandai `[x]` setelah fitur selesai dibuat dan diuji. Pastikan setiap logika bisnis mengikuti spesifikasi di `PRD.md` dan `ARCHITECTURE.md`.

---

## Fase 1: Project Setup, Database & RBAC Foundation

### 1.1 Inisialisasi Proyek & Konfigurasi Dasar
- [ ] Inisialisasi proyek **Laravel (PHP 8.2+)** dan konfigurasi `.env` untuk database **MySQL 8** dan SMTP.
- [ ] Instal paket pendukung utama:
  - [ ] `barryvdh/laravel-dompdf` (untuk ekspor Berita Acara PDF).
  - [ ] `maatwebsite/excel` (untuk impor data PKWT & ekspor rekap Excel/CSV).
- [ ] Setup layout utama **Bootstrap 5** (`resources/views/layouts/app.blade.php`) lengkap dengan Sidebar navigasi dinamis berdasarkan *role*, Top Navbar, komponen notifikasi *in-app*, dan wadah *alert/toast*.

### 1.2 Migrasi Database & Indexing
- [ ] Buat migrasi tabel `users` (tambahkan kolom `role` ENUM: `admin_hc`, `penilai_1`, `penilai_2`, `hr_manager`, `employee`, serta `is_active`).
- [ ] Buat migrasi tabel `employees` (`user_id`, `nik` [unique, indexed], `name`, `position`, `department`, `branch`, `supervisor_id` [indexed], `manager_id` [indexed]).
- [ ] Buat migrasi tabel `contracts` (`employee_id`, `contract_number`, `start_date`, `end_date` [indexed], `status` ENUM: `active`, `extended`, `promoted`, `terminated`, `expired`).
- [ ] Buat migrasi tabel `evaluation_periods` (`name`, `type` ENUM: `3_months`, `6_months`, `end_of_contract`, `is_active`) dan tabel `evaluation_criteria` (`period_id`, `name`, `description`, `weight`, `score_guide_json`).
- [ ] Buat migrasi tabel `evaluations` (`employee_id`, `contract_id`, `period_id`, `evaluator_1_id`, `evaluator_2_id`, `hr_manager_id`, `total_score`, `predicate`, `initial_recommendation`, `final_decision`, `strength_notes`, `improvement_notes`, `reviewer_notes`, `self_assessment_notes`, `status` ENUM: `draft`, `submitted`, `revised`, `reviewed`, `approved`).
- [ ] Buat migrasi tabel `evaluation_details` (`evaluation_id`, `criteria_id`, `score` [1-5], `weighted_score`, `notes`).
- [ ] Buat migrasi tabel `approval_logs` (`evaluation_id`, `actor_id`, `actor_role`, `action`, `from_status`, `to_status`, `notes`, `created_at`).
- [ ] Aktifkan tabel bawaan Laravel `notifications` dan `jobs` (untuk antrean email).

### 1.3 Autentikasi, Middleware & Seeder Awal
- [ ] Buat sistem autentikasi (Login, Logout, Ganti Password) dengan proteksi CSRF dan rate limiting.
- [ ] Buat `RoleMiddleware` (`app/Http/Middleware/CheckRole.php`) untuk membatasi akses rute berdasarkan peran pengguna.
- [ ] Buat `DatabaseSeeder` berisi akun *dummy* untuk ke-5 *role* (`Admin HC`, `Penilai 1`, `Penilai 2`, `HR Manager`, `Karyawan PKWT`), data contoh karyawan PKWT beserta kontraknya, serta template kriteria penilaian default (total bobot = $100\%$).

---

## Fase 2: Manajemen Data Master & Kontrak (Admin HC)

### 2.1 Manajemen Karyawan PKWT (`employees`)
- [ ] Buat `EmployeeController`, `StoreEmployeeRequest`, dan `UpdateEmployeeRequest`.
- [ ] Bangun halaman daftar karyawan PKWT dengan fitur pencarian (NIK/Nama), filter (Divisi/Cabang), dan *pagination* (optimasi query dengan *eager loading* untuk performa $< 2$ detik pada 5.000 data).
- [ ] Bangun formulir tambah/ubah data karyawan termasuk pemetaan relasi Atasan Langsung (`supervisor_id`) dan Manager/Head (`manager_id`).
- [ ] Implementasikan fitur **Impor Data Karyawan PKWT dari Excel/CSV** lengkap dengan validasi baris dan laporan error.

### 2.2 Manajemen Kontrak PKWT (`contracts`)
- [ ] Buat `ContractController` untuk mengelola riwayat kontrak per karyawan.
- [ ] Tambahkan *accessor* / *helper* pada model `Contract` untuk menghitung sisa hari (`days_remaining`) dan badge status peringatan dini:
  - [ ] `H-60` (Badge Info)
  - [ ] `H-30` (Badge Warning)
  - [ ] `H-14` (Badge Danger)
  - [ ] `Expired` (Badge Dark/Secondary)

### 2.3 Konfigurasi Periode & Kriteria Penilaian
- [ ] Buat `EvaluationPeriodController` untuk CRUD siklus evaluasi (3 Bulanan, 6 Bulanan, Akhir Kontrak).
- [ ] Bangun antarmuka pengaturan kriteria penilaian & bobot dengan validasi sisi klien (JS) dan sisi server (*FormRequest*) yang memastikan **total bobot wajib tepat $100\%$** sebelum dapat diaktifkan.
- [ ] Sediakan input deskripsi panduan skala skor `1` hingga `5` untuk setiap indikator.

---

## Fase 3: Engine Penilaian & Multi-Level Approval Workflow

### 3.1 Policy & Keamanan Akses Data
- [ ] Buat `EvaluationPolicy` (`app/Policies/EvaluationPolicy.php`) untuk mengatur otorisasi:
  - [ ] `view`: Admin HC, HR Manager, Penilai 1 bawahan terkait, Penilai 2 departemen terkait, atau Karyawan ybs (jika status `approved`).
  - [ ] `submitByEvaluator1`: Hanya `penilai_1` yang ditugaskan saat status `draft` atau `revised`.
  - [ ] `reviewByEvaluator2`: Hanya `penilai_2` yang ditugaskan saat status `submitted`.
  - [ ] `finalizeByHr`: Hanya `hr_manager` saat status `reviewed`.

### 3.2 Service Layer & Audit Trail
- [ ] Buat `EvaluationCalculationService` untuk menghitung skor terbobot tiap indikator $\left(\frac{S_i}{5} \times W_i\right)$, total skor akhir ($0 - 100$), dan penentuan predikat otomatis (*Sangat Baik*, *Baik*, *Cukup*, *Kurang*).
- [ ] Buat `EvaluationWorkflowService` untuk menangani seluruh transisi status (`draft` $\rightarrow$ `submitted` $\rightarrow$ `reviewed` $\rightarrow$ `approved`, serta alur `revised`) di dalam `DB::transaction()`.
- [ ] Pastikan setiap aksi di `EvaluationWorkflowService` otomatis mencatat rekam jejak ke tabel `approval_logs` beserta *timestamp* dan aktor.

### 3.3 Antarmuka Formulir Penilaian & Persetujuan
- [ ] Bangun halaman **Formulir Penilaian (Penilai 1)** dengan Bootstrap 5:
  - [ ] Tampilkan panduan deskripsi skor (1–5) pada tiap kriteria.
  - [ ] Buat script **Vanilla JS** untuk kalkulasi skor terbobot dan predikat nilai secara *real-time* saat radio button/dropdown skor dipilih.
  - [ ] Input catatan kekuatan, area pengembangan, dan rekomendasi awal (*Perpanjang PKWT*, *Angkat PKWTT*, *Tidak Diperpanjang*).
- [ ] Bangun halaman **Tinjauan & Persetujuan (Penilai 2)**:
  - [ ] Tampilkan skor dan catatan dari Penilai 1 secara *read-only*.
  - [ ] Sediakan tombol **Setujui & Teruskan ke HR** (`reviewed`) serta tombol **Kembalikan untuk Revisi** (`revised`) dengan modal catatan revisi wajib.
- [ ] Bangun halaman **Finalisasi Keputusan Kontrak (HR Manager)**:
  - [ ] Tampilkan ringkasan penilaian dan riwayat `approval_logs`.
  - [ ] Form penetapan keputusan resmi kontrak (`approved`) yang otomatis memperbarui status pada tabel `contracts`.
- [ ] Bangun halaman **Portal Karyawan PKWT (`employee`)**:
  - [ ] Fitur pengisian *self-assessment* (opsional) sebelum penilaian difinalisasi.
  - [ ] Tampilan ringkasan hasil evaluasi akhir setelah status berubah menjadi `approved`.

---

## Fase 4: Otomatisasi Penjadwalan & Sistem Notifikasi

### 4.1 Laravel Task Scheduling (H-45 & Pengingat)
- [ ] Buat Artisan Command `app/Console/Commands/CheckContractEvaluations.php` (`contracts:check-status`):
  - [ ] Deteksi kontrak aktif dengan `end_date` tepat **H-45** $\rightarrow$ otomatis buat sesi `evaluations` berstatus `draft` dan kirim notifikasi pembukaan evaluasi ke Penilai 1 & Karyawan.
  - [ ] Deteksi kontrak **H-30** dengan evaluasi belum `approved` $\rightarrow$ kirim *reminder* tahap 1 ke penilai terkait.
  - [ ] Deteksi kontrak **H-14** dengan evaluasi belum `approved` $\rightarrow$ kirim *reminder* eskalasi kritis ke Penilai 1, Penilai 2, dan Admin HC.
  - [ ] Deteksi kontrak lewat tanggal berakhir (`< today`) $\rightarrow$ tandai kontrak sebagai `expired`.
- [ ] Daftarkan jadwal harian (`07:00 WIB`) pada `routes/console.php`.

### 4.2 Notifikasi Email & In-App
- [ ] Buat kelas Notification (`EvaluationOpenedNotification`, `EvaluationSubmittedNotification`, `EvaluationRevisedNotification`, `EvaluationFinalizedNotification`, `ContractReminderNotification`) menggunakan channel `['database', 'mail']`.
- [ ] Implementasikan komponen dropdown lonceng notifikasi di Navbar Bootstrap 5 lengkap dengan fitur *Mark as Read* via AJAX/`fetch`.

---

## Fase 5: Dashboard Monitoring & Pelaporan

### 5.1 Dashboard Dinamis Berdasarkan Role
- [ ] **Dashboard Admin HC & HR Manager:**
  - [ ] Kartu KPI ringkasan: Total PKWT Aktif, Kontrak Habis dalam H-60 / H-30 / H-14, dan Progres Evaluasi (*Draft*, *Submitted*, *Reviewed*, *Approved*).
  - [ ] Grafik distribusi predikat nilai kinerja & status tindak lanjut kontrak (menggunakan Chart.js).
  - [ ] Tabel daftar prioritas evaluasi yang mendekati tenggat waktu H-14.
- [ ] **Dashboard Penilai 1 & Penilai 2:**
  - [ ] Daftar tugas penilaian yang menunggu aksi (*Pending Action*) dan riwayat penilaian bawahan.

### 5.2 Ekspor Laporan PDF & Excel
- [ ] Buat template Blade cetak (`resources/views/exports/evaluation_pdf.blade.php`) untuk **Berita Acara Hasil Penilaian Kinerja PKWT** yang memuat identitas karyawan, rincian skor per kriteria, catatan penilai, keputusan kontrak, serta tabel stempel waktu *audit trail* digital.
- [ ] Buat kelas ekspor `EvaluationsExport` (`app/Exports/EvaluationsExport.php`) untuk mengunduh rekapitulasi seluruh hasil evaluasi ke format **Excel (`.xlsx`)** dan **CSV** dengan filter periode/divisi.

---

## Fase 6: Testing, Optimasi Performa & Deployment Readiness

- [ ] **Feature & Unit Testing:**
  - [ ] Uji rumus kalkulasi skor berbobot dan validasi total bobot $100\%$.
  - [ ] Uji seluruh transisi *state machine* dan pencatatan `approval_logs`.
  - [ ] Uji pembatasan akses RBAC & Policy (pastikan penilai tidak bisa mengakses data divisi lain via manipulasi URL/ID).
- [ ] **Uji Performa (5.000 Data):**
  - [ ] Buat `DatabaseFactory` untuk men-generate 5.000 data karyawan & kontrak *dummy*.
  - [ ] Verifikasi waktu muat halaman dashboard & daftar evaluasi tetap berada di bawah **2 detik** dan bebas dari *N+1 query*.
- [ ] **Dokumentasi & Finalisasi:**
  - [ ] Perbarui `README.md` jika terdapat perubahan konfigurasi environment atau perintah Artisan baru.