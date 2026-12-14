# AGENT.md - Panduan Konteks & Pengembangan Sistem PKWT Biznet

Dokumen ini berfungsi sebagai panduan utama (*system context*) bagi AI Coding Assistant (seperti Cursor, GitHub Copilot, Claude Code, dll.) saat menulis, memodifikasi, atau melakukan *debugging* pada repositori **Sistem Evaluasi Kinerja & Rekomendasi Kontrak PKWT Biznet**.

## 1. Konteks Proyek & Domain Bisnis

Aplikasi ini adalah sistem evaluasi kinerja bulanan untuk karyawan alih daya (*outsourcing*) di Biznet. Tujuan utamanya adalah menghitung skor KPI bulanan dan menghasilkan **rekomendasi perpanjangan kontrak (PKWT)** yang akan diteruskan kepada pihak Vendor Alih Daya.

### Aturan Bisnis Kritis (JANGAN DILANGGAR)

1. **Pemisahan Kewenangan (Biznet vs. Vendor):**
   * **Biznet (HR & Leader)** HANYA berwenang menilai kinerja dan memberikan **rekomendasi** (perpanjang, pembinaan, atau penggantian).
   * **Biznet DILARANG** menerbitkan Surat Peringatan (SP) atau memutus kontrak secara langsung di dalam sistem. Jangan pernah membuat fitur/tombol "Terbitkan SP" atau "PHK/Putus Kontrak" untuk *role* Biznet.
   * **Vendor Alih Daya** adalah pemberi kerja resmi yang menindaklanjuti rekomendasi, menerbitkan SP, dan memfinalisasi status kontrak.

2. **Struktur Skor (Total Maksimal = 100):**
   * **Parameter Umum (Maks. 40):** Berlaku untuk semua divisi (Kehadiran: 15, SOP & K3: 15, Sikap & Kerja Sama: 10).
   * **Parameter Khusus Divisi (Maks. 60):** Berbeda untuk tiap divisi (*Sales, Teknisi, Office Boy, Driver, Store Admin, Security*).
   * Validasi backend & frontend **wajib** menolak nilai negatif atau nilai yang melebihi bobot maksimal masing-masing parameter.

3. **Ambang Batas Rekomendasi Otomatis:**
   * Skor $\ge 85$ $\rightarrow$ `Diperpanjang`
   * Skor $70 - 84$ $\rightarrow$ `Diperpanjang dengan catatan pembinaan`
   * Skor $60 - 69$ $\rightarrow$ `Diperpanjang bersyarat, dengan rencana perbaikan tertulis`
   * Skor $< 60$ $\rightarrow$ `Tidak direkomendasikan untuk diperpanjang`

4. **Gugur Otomatis (*Auto-Disqualification*):**
   * Jika karyawan terbukti melakukan pelanggaran berat (kecurangan, pencurian, kekerasan, atau kelalaian fatal K3), status rekomendasi otomatis menjadi `Tidak direkomendasikan untuk diperpanjang (Gugur Otomatis)`, **berapa pun skor numeriknya**.
   * Pelanggaran berat **wajib** disertai catatan kronologi dan unggahan file bukti.

## 2. Tech Stack & Arsitektur

* **Framework:** Next.js (App Router) dengan TypeScript (`strict: true`).
* **Styling:** Tailwind CSS (gunakan komponen UI yang bersih, aksesibel, dan *mobile-friendly* untuk *leader* lapangan).
* **Database & ORM:** PostgreSQL dengan Prisma ORM.
* **Auth:** NextAuth.js dengan implementasi Role-Based Access Control (RBAC).
* **Validasi Schema:** Zod (wajib digunakan untuk validasi *payload* API dan form input).

## 3. Role-Based Access Control (RBAC)

Pastikan setiap *endpoint* API dan *Server Action* memverifikasi *role* pengguna:

* `ADMIN_HR_BIZNET`: Akses penuh ke master data karyawan, konfigurasi bobot KPI, dan laporan seluruh divisi.
* `LEADER_BIZNET`: Hanya dapat melihat dan menginput nilai bulanan untuk karyawan di **divisi yang dipimpinnya saja**.
* `VENDOR`: Hanya dapat melihat karyawan yang bernaung di bawah vendornya, melihat hasil rekomendasi akhir, menginput status SP aktif, dan meneruskan sanggahan karyawan.
* `EMPLOYEE`: *Read-only* untuk melihat parameter KPI awal kontrak dan ringkasan hasil evaluasi pribadinya.

## 4. Anti-AI Slop & Code Quality Rules (WAJIB DIPATUHI)

Aturan ini dirancang untuk mencegah kode generik berkualitas rendah (*AI slop*), *over-engineering*, dan inkonsistensi dalam repositori:

1. **No Placeholder / Incomplete Code:**
   * **DILARANG KERAS** meninggalkan komentar seperti `// TODO: implement logic here`, `// ... existing code ...`, atau menyederhanakan kode yang ada saat melakukan *refactoring*. Tulis implementasi yang utuh dan siap produksi (*production-ready*).
2. **Strict TypeScript Hygiene:**
   * **DILARANG** menggunakan `any`, `@ts-ignore`, atau `@ts-expect-error`.
   * Gunakan *type inference* dari Zod (`z.infer<typeof schema>`) dan Prisma (`Prisma.EmployeeGetPayload<...>`) alih-alih mendefinisikan ulang *interface* yang duplikat.
3. **No Hallucinated Packages or APIs:**
   * Jangan mengimpor *library* eksternal yang tidak tercantum di `package.json` tanpa meminta konfirmasi terlebih dahulu.
   * Gunakan API Next.js App Router versi terbaru secara konsisten (misal: `await params` dan `await searchParams` pada *Dynamic Routes*).
4. **Anti-Overengineering & YAGNI (You Aren't Gonna Need It):**
   * Jangan membuat lapisan abstraksi yang tidak perlu (seperti *Factory Pattern* atau *Repository Pattern* berlapis) jika *Prisma Client* dan *Server Actions* standar sudah cukup bersih dan teruji.
   * Jaga agar komponen React tetap fokus dan kecil (maksimal ~150-200 baris). Pecah jika mulai menangani terlalu banyak *state* atau logika bisnis.
5. **Meaningful Comments Only:**
   * Jangan menulis komentar yang menjelaskan hal yang sudah jelas dari kodenya (contoh buruk: `// set loading to true` di atas `setIsLoading(true)`).
   * Komentar hanya boleh ditulis untuk menjelaskan **alasan bisnis (*why*)** atau aturan regulasi di balik suatu logika (contoh baik: `// Sesuai aturan PKWT Biznet, pelanggaran fatal K3 menggugurkan skor tinggi`).
6. **Consistent Error & Empty State Handling:**
   * Jangan menelan error dengan blok `catch (e) {}` kosong atau hanya `console.log(e)`. Selalu kembalikan struktur error yang terstandar dan pesan Bahasa Indonesia yang jelas bagi pengguna.
   * Setiap komponen daftar/tabel wajib menangani kondisi *loading* (skeleton), *error*, dan *empty state* (data kosong).
7. **UI & Styling Discipline:**
   * Hindari penggunaan *inline styles* (`style={{ ... }}`) atau *arbitrary values* Tailwind yang berlebihan (seperti `w-[347px]`, `mt-[13px]`) jika nilai standar skala Tailwind sudah tersedia.

## 5. Konvensi Penulisan Kode (Coding Standards)

* **Bahasa:** Gunakan bahasa Inggris untuk penamaan variabel, fungsi, tipe TypeScript, dan skema database (contoh: `Employee`, `Division`, `EvaluationScore`, `isDisqualified`). Gunakan Bahasa Indonesia yang baku dan formal untuk teks UI (*labels*, pesan error, notifikasi, dan ekspor PDF/Excel).
* **Keamanan & Audit Trail:**
  * Setiap perubahan pada skor penilaian atau status rekomendasi **wajib** mencatat log ke tabel `AuditLog` (menyimpan `userId`, `action`, `oldValue`, `newValue`, dan `timestamp`).
  * Jangan pernah mengekspos data sensitif karyawan ke *client component* yang tidak berwenang.
* **Kalkulasi Skor:**
  * Buat fungsi murni (*pure function*) di `src/lib/scoring.ts` untuk menghitung total skor, rata-rata skor selama masa kontrak, dan penentuan status rekomendasi agar mudah diuji dengan *unit test*.

## 6. Daftar Divisi & Bobot Parameter (Referensi Seed Data)

Saat membuat *seeder* atau *mock data*, gunakan konfigurasi berikut:

1. **Sales:** Target pelanggan baru (25), Kualitas penjualan (15), Aktivitas kunjungan & *follow-up* (10), Kepuasan pelanggan (10).
2. **Teknisi:** Waktu instalasi/perbaikan SLA (20), *First-time fix* (15), Kerapian pekerjaan (10), K3 & pengelolaan perangkat (10), Kepuasan pelanggan (5).
3. **Office Boy:** Kebersihan *checklist* (25), Ketepatan jadwal (15), Pelayanan pantry/tamu (10), Perawatan alat (10).
4. **Driver:** Ketepatan waktu & rute (20), Keselamatan/nol insiden (20), Perawatan kendaraan (10), Kelengkapan laporan BBM/KM (10).
5. **Store Admin:** Akurasi stok (20), Ketepatan laporan & admin (20), Kerapian arsip (10), Pelayanan internal (10).
6. **Security:** Kepatuhan patroli & jadwal (20), Kelengkapan laporan kejadian (15), Kecepatan respons insiden (15), Penampilan & kewaspadaan (10).

## 7. Instruksi untuk AI Assistant

* Sebelum membuat fitur baru, selalu periksa kesesuaiannya dengan dokumen `PRD.md`.
* Prioritaskan keakuratan tipe data TypeScript dan hindari penggunaan tipe `any`.
* Jika diminta membuat fitur ekspor dokumen (PDF/Excel), pastikan formatnya mencakup kolom: `No`, `Nama`, `Skor Umum`, `Skor Divisi`, `Total`, dan `Rekomendasi` sesuai standar lembar penilaian Biznet.
* Sertakan penanganan error (*error handling*) yang jelas jika terjadi kegagalan validasi bobot atau pelanggaran hak akses antar divisi/vendor.