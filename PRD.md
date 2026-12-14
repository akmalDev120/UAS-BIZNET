# Product Requirements Document (PRD)
## Sistem Penilaian Kinerja PKWT — Biznet

---

## 1. Latar Belakang & Tujuan

### 1.1 Latar Belakang
Proses evaluasi kinerja karyawan Perjanjian Kerja Waktu Tertentu (PKWT) di Biznet membutuhkan sistem yang terstandarisasi, transparan, dan terdokumentasi dengan baik guna mendukung pengambilan keputusan perpanjangan kontrak, pengangkatan menjadi karyawan tetap (PKWTT), maupun pemutusan hubungan kerja secara objektif.

### 1.2 Tujuan Produk
* Mendigitalisasi proses penilaian kinerja PKWT dari awal hingga persetujuan akhir.
* Menyediakan alur persetujuan berjenjang (*multi-level approval*) sesuai struktur organisasi Biznet.
* Memastikan ketepatan waktu evaluasi sebelum masa kontrak PKWT berakhir melalui notifikasi otomatis.
* Menghasilkan rekapitulasi nilai dan rekomendasi status kontrak yang akurat untuk tim Human Capital (HC).

---

## 2. Pengguna & Hak Akses (*User Roles*)

| Role | Deskripsi | Hak Akses Utama |
| :--- | :--- | :--- |
| **Admin HC** | Tim Human Capital yang mengelola data master dan siklus evaluasi. | Mengelola data karyawan PKWT, mengatur bobot & template penilaian, memantau progres evaluasi, serta mengunduh laporan final. |
| **Atasan Langsung (Penilai 1)** | Supervisor / Team Leader / Koordinator unit kerja. | Mengisi formulir penilaian kinerja karyawan PKWT di bawah supervisinya dan memberikan rekomendasi awal. |
| **Manager / Head (Penilai 2)** | Kepala Departemen / Regional Manager. | Meninjau hasil penilaian dari Atasan Langsung, memberikan catatan tambahan, dan melakukan persetujuan tingkat kedua. |
| **HR Manager / Pimpinan HC** | Pengambil keputusan akhir dari sisi Human Capital. | Melakukan validasi akhir dan menetapkan status tindak lanjut kontrak (Perpanjang PKWT, Angkat PKWTT, atau Tidak Diperpanjang). |
| **Karyawan PKWT** | Karyawan kontrak yang dinilai. | Melihat jadwal evaluasi, mengisi *self-assessment* (opsional), dan melihat ringkasan hasil penilaian yang telah difinalisasi. |

---

## 3. Ruang Lingkup Fitur (*Scope of Features*)

### 3.1 Manajemen Data Karyawan PKWT & Kontrak
* Input dan impor data karyawan PKWT (NIK, Nama, Jabatan, Divisi/Cabang, Tanggal Mulai Kontrak, Tanggal Berakhir Kontrak, Atasan Langsung).
* Pemantauan sisa masa kontrak dengan indikator status (*H-60*, *H-30*, *H-14*, *Expired*).

### 3.2 Pengaturan Periode & Kriteria Penilaian
* Konfigurasi periode penilaian (misalnya Evaluasi 3 Bulanan, 6 Bulanan, atau Akhir Kontrak).
* Pengaturan aspek penilaian beserta bobotnya (contoh: Pencapaian KPI/Target Kerja, Kedisiplinan & Kehadiran, Sikap Kerja & Integritas, Kerja Sama Tim, dan Inisiatif).
* Skala penilaian terstandar (1–5) beserta deskripsi indikator pada setiap skor.

### 3.3 Formulir Penilaian & Alur Persetujuan (*Approval Workflow*)
* **Tahap 1 — Pembuatan Sesi Evaluasi:** Sistem atau Admin HC memicu sesi evaluasi otomatis pada H-45 sebelum kontrak berakhir.
* **Tahap 2 — Penilaian Atasan Langsung:** Penilai 1 mengisi skor tiap indikator, catatan kekuatan/area pengembangan, dan rekomendasi status kontrak.
* **Tahap 3 — Review & Approval Manager:** Penilai 2 meninjau hasil penilaian, dapat menyetujui atau mengembalikan formulir untuk revisi.
* **Tahap 4 — Finalisasi Human Capital:** HR Manager memvalidasi hasil akhir dan menerbitkan keputusan resmi kontrak.

### 3.4 Notifikasi & Pengingat Otomatis
* Notifikasi via email dan notifikasi *in-app* kepada penilai saat periode evaluasi dibuka.
* Pengingat berkala (*reminder*) jika penilaian belum diselesaikan mendekati tenggat waktu.

### 3.5 Dashboard & Pelaporan
* **Dashboard Monitoring:** Ringkasan jumlah karyawan PKWT yang akan habis kontrak, status progres penilaian (*Draft*, *Submitted*, *Reviewed*, *Approved*), dan distribusi nilai.
* **Ekspor Laporan:** Unduh Berita Acara / Hasil Penilaian Kinerja dalam format PDF dan rekapitulasi data dalam format Excel/CSV.

---

## 4. Arsitektur & Tech Stack

Sistem dibangun menggunakan arsitektur web monolitik modular berbasis MVC (*Model-View-Controller*) dengan rincian teknologi sebagai berikut:

| Lapisan | Teknologi | Spesifikasi & Penggunaan |
| :--- | :--- | :--- |
| **Frontend Structure & Styling** | **HTML5, CSS3, Bootstrap 5** | Membangun antarmuka pengguna (*UI*) yang responsif, konsisten, dan mudah diakses di perangkat desktop maupun mobile menggunakan komponen grid, form, modal, dan tabel Bootstrap 5. |
| **Client-Side Scripting** | **JavaScript** | Menangani interaktivitas antarmuka, kalkulasi skor penilaian secara *real-time* pada formulir evaluasi, validasi sisi klien, serta komunikasi asinkron (AJAX/`fetch`). |
| **Backend & Web Framework** | **PHP & Laravel** | Menggunakan **PHP 8.2+** dan framework **Laravel** untuk manajemen *routing*, autentikasi pengguna, otorisasi berbasis peran (*Role-Based Access Control*), validasi *request*, penjadwalan tugas otomatis (*Task Scheduling* untuk pengingat kontrak), serta rendering tampilan melalui *Blade Template Engine*. |
| **Database** | **MySQL 8** | Menyimpan data master karyawan, kontrak PKWT, periode evaluasi, detail skor penilaian, riwayat persetujuan (*audit trail*), serta relasi antar tabel dengan dukungan transaksi ACID dan *indexing*. |

---

## 5. Kebutuhan Non-Fungsional

1. **Keamanan Data:**
   * Proteksi autentikasi menggunakan hashing password standar Laravel (`bcrypt`/`Argon2`), proteksi CSRF pada seluruh form, serta sanitasi input untuk mencegah SQL Injection dan XSS.
   * Pembatasan hak akses ketat (*middleware* dan *policy*) sehingga penilai hanya dapat mengakses data karyawan di bawah struktur organisasinya.
2. **Audit Trail:**
   * Setiap perubahan skor, status persetujuan, dan keputusan akhir kontrak wajib tercatat beserta informasi pengguna dan stempel waktu (*timestamp*).
3. **Performa:**
   * Waktu muat halaman dashboard dan daftar evaluasi maksimal 2 detik untuk dataset hingga 5.000 data karyawan aktif.
4. **Kompatibilitas Browser:**
   * Mendukung penuh browser modern versi terbaru (Google Chrome, Microsoft Edge, Mozilla Firefox, dan Safari).

---

## 6. Struktur Data Utama (Ringkasan Entitas Database)

* `users`: Akun pengguna sistem, kredensial, dan *role*.
* `employees`: Data profil karyawan PKWT, unit kerja/cabang, dan relasi ke atasan penilai.
* `contracts`: Riwayat kontrak PKWT (nomor kontrak, tanggal mulai, tanggal selesai, status kontrak).
* `evaluation_periods`: Master periode dan template bobot kriteria penilaian.
* `evaluations`: Header dokumen penilaian per karyawan per kontrak, skor total, rekomendasi, dan status *workflow*.
* `evaluation_details`: Rincian skor dan catatan pada setiap indikator penilaian.
* `approval_logs`: Catatan riwayat persetujuan/revisi dari setiap jenjang penilai.

---

## 7. Metrik Keberhasilan (*Success Metrics*)

* **100%** evaluasi karyawan PKWT selesai dan tervalidasi minimal 14 hari sebelum tanggal kontrak berakhir.
* Pengurangan waktu siklus (*turnaround time*) persetujuan penilaian dari rata-rata 14 hari kerja menjadi maksimal 5 hari kerja.
* **0%** keterlambatan administrasi perpanjangan atau penyelesaian kontrak PKWT akibat terlewatnya jadwal penilaian.