# System Architecture & Workflow Specification
## Sistem Penilaian Kinerja PKWT — Biznet

---

## 1. Gambaran Arsitektur Sistem (High-Level Architecture)

Sistem ini dibangun menggunakan pola arsitektur **Monolitik Modular berbasis MVC (Model-View-Controller)** di atas framework **Laravel (PHP 8.2+)** dengan **MySQL 8** sebagai penyimpanan data relasional dan **Bootstrap 5 + Vanilla JavaScript** pada lapisan antarmuka (*presentation layer*).

### 1.1 Pemisahan Tanggung Jawab (*Separation of Concerns*)
Untuk menjaga kode tetap bersih, mudah diuji, dan konsisten saat pengembangan (*vibe coding*), alur permintaan (*request lifecycle*) dibagi ke dalam lapisan berikut:

1. **Routing & Middleware (`routes/web.php`, `app/Http/Middleware/`)**
   * Menangani autentikasi sesi (`auth`) dan pengecekan peran global (`role:admin_hc`, `role:penilai_1`, dll.).
2. **Validation Layer (`app/Http/Requests/`)**
   * Seluruh validasi input *form* dan aturan bisnis dasar wajib dipisahkan ke dalam *Form Request classes* (dilarang menaruh validasi kompleks di dalam *Controller*).
3. **Authorization Layer (`app/Policies/`)**
   * Menggunakan Laravel Policy untuk memastikan isolasi data (*row-level security*), misalnya: *Penilai 1* hanya bisa menilai karyawan yang memiliki `supervisor_id == auth()->id()`.
4. **Controller Layer (`app/Http/Controllers/`)**
   * Berfungsi sebagai *thin controller* yang menerima *request*, memanggil *Service*, dan mengembalikan *Blade View* atau *JSON response* (untuk AJAX/fetch).
5. **Business Logic / Service Layer (`app/Services/`)**
   * Menyimpan logika inti aplikasi: kalkulasi skor berbobot, transisi status *approval*, pencatatan *audit trail*, dan pembuatan sesi evaluasi otomatis.
6. **Data Access Layer (`app/Models/`)**
   * Menggunakan Eloquent ORM dengan *eager loading* (`with()`) untuk mencegah masalah *N+1 query* dan menjaga waktu muat halaman `< 2 detik` untuk 5.000 data.

---

## 2. Role-Based Access Control (RBAC) & Isolasi Data

Sistem memiliki **5 peran utama (*roles*)** yang disimpan pada tabel `users` (kolom `role` bertipe `ENUM` atau terintegrasi dengan tabel peran):

| Kode Role | Nama Peran | Cakupan Akses Data (*Data Scope*) | Hak Aksi Utama |
| :--- | :--- | :--- | :--- |
| `admin_hc` | **Admin HC** | Seluruh karyawan & kontrak lintas divisi/cabang. | CRUD karyawan, kontrak, periode & bobot; memicu sesi manual; ekspor laporan. |
| `penilai_1` | **Atasan Langsung** | Hanya karyawan dengan `employees.supervisor_id == user.id`. | Mengisi skor indikator, catatan kekuatan/pengembangan, dan rekomendasi awal. |
| `penilai_2` | **Manager / Head** | Hanya karyawan dengan `employees.manager_id == user.id`. | Meninjau penilaian Penilai 1, memberi catatan tambahan, menyetujui (`Approve`) atau mengembalikan (`Revise`). |
| `hr_manager` | **HR Manager** | Seluruh penilaian berstatus `reviewed` (menunggu finalisasi). | Validasi akhir & menetapkan keputusan resmi kontrak (`extend_pkwt`, `promote_pkwtt`, `terminate`). |
| `employee` | **Karyawan PKWT** | Hanya data milik dirinya sendiri (`employees.user_id == user.id`). | Melihat jadwal evaluasi, mengisi *self-assessment* (opsional), dan melihat ringkasan hasil yang telah `approved`. |

---

## 3. State Machine: Alur Persetujuan (*Approval Workflow*)

Setiap dokumen evaluasi (`evaluations`) memiliki siklus hidup status yang ketat. Transisi status hanya boleh dilakukan melalui `EvaluationWorkflowService` dan setiap perubahan status **wajib** menyisipkan baris baru ke tabel `approval_logs`.

### 3.1 Daftar Status Evaluasi (`evaluations.status`)
1. `draft` : Sesi evaluasi baru dibuat (otomatis oleh sistem pada H-45 atau manual oleh Admin HC). Menunggu pengisian oleh **Penilai 1**.
2. `submitted` : Penilai 1 telah mengisi seluruh skor dan rekomendasi, lalu mengirimkan formulir ke **Penilai 2**.
3. `revised` : Penilai 2 (atau HR Manager) mengembalikan formulir kepada Penilai 1 beserta catatan perbaikan wajib.
4. `reviewed` : Penilai 2 menyetujui hasil penilaian dan meneruskannya ke **HR Manager**.
5. `approved` : HR Manager telah melakukan validasi akhir dan menetapkan keputusan status kontrak. Dokumen terkunci (*read-only*).

### 3.2 Matriks Transisi Status

| Status Awal | Aktor | Aksi | Status Tujuan | Syarat & Efek Sistem |
| :--- | :--- | :--- | :--- | :--- |
| *(None)* | System / `admin_hc` | `create_session` | `draft` | Kontrak aktif memasuki `H-45`. Sistem mengirim notifikasi ke `penilai_1` dan `employee`. |
| `draft` / `revised` | `penilai_1` | `submit_evaluation` | `submitted` | Semua indikator wajib terisi (skor 1–5) & rekomendasi awal dipilih. Notifikasi dikirim ke `penilai_2`. |
| `submitted` | `penilai_2` | `request_revision` | `revised` | Kolom `revision_note` wajib diisi. Notifikasi revisi dikirim kembali ke `penilai_1`. |
| `submitted` | `penilai_2` | `approve_review` | `reviewed` | Penilai 2 menambahkan catatan review (opsional). Notifikasi dikirim ke `hr_manager`. |
| `reviewed` | `hr_manager` | `request_revision` | `revised` | Kolom `revision_note` wajib diisi jika ditemukan ketidaksesuaian administratif. |
| `reviewed` | `hr_manager` | `finalize_decision` | `approved` | HR Manager memilih keputusan final kontrak. Status kontrak diperbarui & hasil dapat dilihat oleh `employee`. |

---

## 4. Logika Kalkulasi Skor & Rekomendasi

### 4.1 Rumus Penilaian Terbobot
Setiap periode evaluasi (`evaluation_periods`) memiliki sejumlah kriteria penilaian dengan total bobot **harus sama dengan $100\%$** ($\sum W_i = 100$). Skala skor tiap indikator adalah bilangan bulat $S_i \in \{1, 2, 3, 4, 5\}$.

Nilai kontribusi tiap kriteria dihitung dengan rumus:
$$\text{Nilai Kriteria}_i = \left(\frac{S_i}{5}\right) \times W_i$$

Total Skor Akhir ($T$) pada skala $0 - 100$ dihitung dengan menjumlahkan seluruh nilai kriteria:
$$T = \sum_{i=1}^{n} \left(\frac{S_i}{5} \times W_i\right)$$

*(Catatan: Kalkulasi ini dijalankan secara real-time di sisi klien menggunakan JavaScript untuk UX, namun **wajib dihitung ulang di sisi server** saat form disubmit untuk mencegah manipulasi payload).*

### 4.2 Kategori Predikat Nilai
Berdasarkan Total Skor Akhir ($T$), sistem secara otomatis menampilkan predikat kinerja:
* **$90.00 - 100.00$** : Sangat Baik (*Outstanding*) — Sangat direkomendasikan untuk pengangkatan PKWTT / perpanjangan.
* **$75.00 - 89.99$** : Baik (*Exceeds / Meets Expectations*) — Direkomendasikan perpanjangan PKWT / pertimbangan PKWTT.
* **$60.00 - 74.99$** : Cukup (*Needs Improvement*) — Perpanjangan bersyarat / pembinaan khusus.
* **$< 60.00$** : Kurang (*Unsatisfactory*) — Tidak direkomendasikan untuk diperpanjang.

---

## 5. Penjadwalan Otomatis & Notifikasi (Task Scheduling)

Sistem mengandalkan **Laravel Task Scheduler** (`routes/console.php`) yang dieksekusi setiap hari pada pukul `07:00 WIB` melalui Cron Job server.

### 5.1 Pemantauan Status Sisa Masa Kontrak
Setiap hari, *command* `contracts:check-status` memindai tabel `contracts` yang berstatus `active` dan menghitung selisih hari (`days_remaining = end_date - today`):
* `days_remaining == 60` $\rightarrow$ Tandai indikator UI `H-60` (Info).
* `days_remaining == 45` $\rightarrow$ **Pemicu Sesi Evaluasi Otomatis**: Sistem membuat record `evaluations` berstatus `draft` (jika belum ada untuk periode akhir kontrak tersebut) dan memicu notifikasi pembukaan evaluasi.
* `days_remaining == 30` $\rightarrow$ Tandai indikator UI `H-30` (Warning). Kirim *reminder* email tahap 1 jika status evaluasi belum `approved`.
* `days_remaining == 14` $\rightarrow$ Tandai indikator UI `H-14` (Danger / Critical). Kirim *reminder* eskalasi ke Penilai 1, Penilai 2, dan Admin HC jika belum `approved` (target SLA: evaluasi selesai maksimal H-14).
* `days_remaining < 0` $\rightarrow$ Ubah status tampilan kontrak menjadi `Expired` dan beri peringatan ke Admin HC.

### 5.2 Mekanisme Pengiriman Notifikasi
* Menggunakan **Laravel Notifications** dengan *channel* `database` (untuk lonceng notifikasi *in-app* di Navbar Bootstrap 5) dan `mail` (SMTP).
* Pengiriman email disarankan menggunakan **Laravel Queue** (`ShouldQueue`) dengan driver `database` agar proses *submit* form oleh pengguna tetap cepat tanpa menunggu koneksi SMTP selesai.

---

## 6. Desain Audit Trail & Keamanan

### 6.1 Pencatatan Audit Trail (`approval_logs`)
Setiap aksi pada dokumen evaluasi wajib mencatat struktur data berikut secara *immutable* (tidak boleh diubah atau dihapus):
* `evaluation_id` : ID dokumen evaluasi terkait.
* `actor_id` : ID pengguna (`users.id`) yang melakukan aksi.
* `actor_role` : Peran pengguna saat melakukan aksi.
* `action` : Jenis aksi (`created`, `submitted`, `revised`, `reviewed`, `approved`, `score_updated`).
* `from_status` & `to_status` : Perubahan status sebelum dan sesudah aksi.
* `notes` : Catatan komentar/revisi dari penilai.
* `created_at` : Stempel waktu (*timestamp*) presisi hingga detik.

### 6.2 Kontrol Keamanan Teknis
* **CSRF & XSS:** Seluruh form menggunakan directive `@csrf` dan output Blade menggunakan kurung kurawal ganda `{{ $variable }}` untuk *auto-escaping*.
* **Query Optimization & Indexing:** Kolom `nik`, `end_date`, `status`, `supervisor_id`, dan `manager_id` wajib diberi indeks database untuk menjamin performa query pada dataset 5.000+ karyawan.
* **PDF & Excel Generation:**
  * Berita Acara PDF dirender menggunakan `barryvdh/laravel-dompdf` dari *Blade view* khusus cetak yang memuat ringkasan skor, catatan penilai, dan riwayat stempel waktu persetujuan digital (*audit trail*) sebagai bukti validasi sah tanpa tanda tangan basah.
  * Rekapitulasi Excel/CSV menggunakan `maatwebsite/excel`.