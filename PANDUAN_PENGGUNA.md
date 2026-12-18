# Buku Panduan Pengguna (User Guide) - HRIS Karyawan Astra Kalbar

Selamat datang di Buku Panduan Pengguna Sistem HRIS Karyawan Astra Kalbar. Dokumen ini disusun untuk membantu Anda (sebagai staf atau admin) dalam mengoperasikan seluruh fitur yang tersedia di dalam sistem ini.

---

## 1. Pendahuluan

Sistem HRIS (Human Resource Information System) Karyawan Astra Kalbar adalah aplikasi berbasis web yang dirancang khusus untuk mempermudah manajemen data karyawan (trainee), melacak masa berlaku kontrak (PKWT), menyimpan dokumen penting (KTP, Jamsostek), serta mengekspor data laporan ke dalam format Excel dan PDF.

### Hak Akses Pengguna
Sistem membagi tingkat akses menjadi 2 peran utama:
1. **Admin**: Memiliki kontrol penuh terhadap aplikasi, termasuk hak untuk mengelola akun pengguna lain, mengelola data cabang, posisi standar, serta melihat catatan log audit.
2. **User (Staf/HR)**: Dapat mengakses fitur utama seperti menambah karyawan, mengubah status kontrak, mengupload berkas, dan mengekspor laporan.

---

## 2. Memulai Aplikasi

### Login ke Sistem
1. Buka browser Anda dan akses URL aplikasi HRIS.
2. Anda akan dihadapkan pada halaman login.
3. Masukkan **Username** dan **Password** yang telah didaftarkan oleh Admin.
4. Klik tombol **Login**. Jika kredensial benar, Anda akan diarahkan ke halaman Dashboard.

### Memahami Tampilan Dashboard
Dashboard adalah pusat informasi (KPI) utama yang menampilkan status *real-time* karyawan Anda:
- **Total Karyawan (Aktif vs Non-Aktif)**: Membantu Anda melihat proporsi jumlah tenaga kerja saat ini.
- **Status Kontrak**: 
  - **Aman**: Sisa masa kontrak masih lebih dari 90 hari.
  - **Warning**: Sisa masa kontrak antara 31-90 hari.
  - **Akan Habis (Critical)**: Kontrak akan berakhir dalam waktu 30 hari ke depan atau kurang.
  - **Expired**: Kontrak sudah melewati masa berlaku dan karyawan butuh pembaruan (perpanjangan).

---

## 3. Manajemen Karyawan

Menu **Karyawan** (di bilah navigasi kiri) adalah tempat Anda melihat tabel seluruh data karyawan aktif.

### Melihat dan Memfilter Data
- **Pencarian**: Gunakan kotak pencarian (Search) di pojok tabel untuk mencari berdasarkan Nama, NIK, atau KTP.
- **Filter**: Anda dapat memfilter tampilan berdasarkan Cabang (Region) melalui *dropdown* **Cabang**. *Dropdown* ini secara otomatis menampilkan nama-nama daerah yang terdaftar.

### Menambah Karyawan Baru
Ada dua cara memasukkan data karyawan:
1. **Tambah Manual (Satu-per-satu)**:
   - Klik tombol **+ Tambah Karyawan** di halaman Karyawan.
   - Isi formulir secara lengkap: NIK, Nama Lengkap, KTP, Cabang, Posisi, Tanggal Lahir, hingga Tanggal Mulai Trainee.
   - *Catatan*: Sistem secara otomatis menghitung kapan kontrak berakhir berdasarkan Posisi yang Anda pilih (misal, jika posisi diset 6 bulan, maka tanggal akhir akan menyesuaikan).
2. **Import Massal via Excel (Bulk Import)**:
   - Klik tombol **Import Excel**.
   - Unduh template (opsional) atau gunakan format Excel (berisi header yang sesuai standar).
   - Pilih file Excel Anda. Sistem akan memindai (preview) data yang terdeteksi sebelum Anda mengonfirmasi penyimpanannya. Baris dengan No. KTP yang duplikat akan diabaikan.

### Mengedit Data & Upload Dokumen
- Untuk mengedit, klik baris nama karyawan di tabel. Halaman detail akan terbuka.
- **Ubah Profil**: Anda bisa mengubah cabang, posisi, atau data pribadi karyawan (klik Edit Profile).
- **Upload Berkas**: Pada profil karyawan, tersedia tombol upload khusus untuk foto profil dan juga scan/foto KTP & Jamsostek. Resolusi gambar akan dikompres secara otomatis agar sistem tetap ringan.

### Export Data (Laporan)
Jika Anda membutuhkan data untuk laporan bulanan:
- Klik tombol **Export**. 
- Pilih apakah Anda ingin mengekspor seluruh data atau data terfilter saat ini ke format **Excel (.xlsx)** atau **PDF**.
- Sistem akan mengekspor sesuai dengan standar format *Report* regional.

---

## 4. Manajemen Kontrak

Menu **Kontrak** khusus dirancang untuk memantau siklus hidup (lifecycle) karyawan.

### Memantau Status
Di halaman Kontrak, indikator warna sangat penting:
- 🔴 Merah: Kontrak telah Expired.
- 🟡 Kuning/Oranye: Segera habis (< 30 hari).
- 🟢 Hijau: Aman.
Tabel ini memprioritaskan data kontrak *terbaru* (kontrak aktif terakhir) agar tidak terjadi data ganda dengan kontrak lama.

### Memperbarui Kontrak
- Saat karyawan akan diperpanjang masa percobaannya (atau diangkat), klik profilnya, masuk ke tab **Kontrak**.
- Tambahkan catatan kontrak baru. Status aktif karyawan akan otomatis mengikuti tanggal durasi kontrak terbaru ini.

---

## 5. Arsip Karyawan

Jika ada karyawan yang mengundurkan diri (resign) atau diberhentikan, data mereka tidak boleh dihapus secara permanen dari *database* (untuk keperluan pelacakan).
- **Mengarsipkan**: Buka profil karyawan -> Pilih opsi **Arsipkan** -> Konfirmasi. Karyawan akan hilang dari tabel Karyawan aktif.
- **Mengembalikan Arsip**: Buka menu **Arsip**. Anda bisa melihat daftar mantan karyawan di sana. Jika karyawan tersebut bergabung kembali, Anda dapat menekan opsi **Pulihkan (Restore)** untuk mengaktifkannya kembali.

---

## 6. Pengaturan Sistem (Khusus Admin)

Halaman pengaturan hanya bisa diakses jika Anda login sebagai Admin.
- **Kelola Cabang**: Daftarkan nama daerah baru (label) beserta kode cabangnya. Ini akan mempengaruhi dropdown filter.
- **Kelola Posisi**: Atur jenis-jenis posisi pekerjaan (misal: "Sales", "Mekanik") dan atur default masa kontrak (dalam bulan).
- **Kelola Pengguna**: Menambahkan akun HR baru, melakukan reset password, atau menonaktifkan pengguna yang sudah tidak bekerja.
- **Audit Log**: Jejak aktivitas lengkap. Anda bisa melihat siapa (user) yang menghapus data, mengarsipkan, mengimpor Excel, beserta waktu dan detail kejadiannya. Sangat berguna untuk investigasi apabila terjadi kehilangan data.

---

## 7. Tanya Jawab (FAQ) & Troubleshooting Singkat

**T: Kenapa tanggal di Excel berubah sehari saat di-import?**
**J:** Anda bisa mengabaikan kekhawatiran ini, masalah ini (TimeZone parsing) sudah diperbaiki pada versi terbaru, tanggal yang Anda input di Excel akan masuk secara persis sama.

**T: Saya meng-upload foto tapi file gagal (Error)?**
**J:** Pastikan format gambar adalah JPG, PNG, atau WEBP. Batasan *size* sistem sebelum dikompresi adalah maksimal 2MB - 5MB per file.

**T: Bagaimana cara melihat kontrak yang paling valid?**
**J:** Halaman "Dashboard" maupun "Kontrak" telah disetel untuk hanya menampilkan kontrak *terbaru* (Last Contract) yang berstatus Aktif. Sehingga Anda tidak perlu pusing membedakan mana kontrak yang masih berjalan dan mana yang sudah tergantikan. 

**T: Lupa password login?**
**J:** Hubungi Administrator sistem (Admin IT atau HR Manager Anda) untuk meminta reset password via menu Pengaturan -> Kelola Pengguna.

---

*Panduan ini ditujukan untuk versi aplikasi HRIS rilis terbaru. Jika Anda mengalami kesulitan di luar panduan ini, silakan hubungi tim dukungan teknis.*
