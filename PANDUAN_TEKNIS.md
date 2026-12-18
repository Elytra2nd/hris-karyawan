# Buku Panduan Teknis (Technical Guide) - HRIS Karyawan Astra Kalbar

Dokumen ini ditujukan bagi *Developer* atau Administrator IT yang bertanggung jawab untuk memelihara (*maintenance*), melakukan *debug*, atau mengembangkan lebih lanjut aplikasi HRIS Karyawan.

---

## 1. Arsitektur Sistem & Tech Stack

Aplikasi ini dibangun menggunakan arsitektur *full-stack* modern berbasis React Server Components.

- **Framework**: Next.js 14+ (App Router)
- **Bahasa Pemrograman**: TypeScript
- **Database**: MySQL
- **ORM**: Prisma
- **Autentikasi**: NextAuth.js v4 (Session & Credentials)
- **Styling UI**: Tailwind CSS, Radix UI, Lucide Icons
- **Validasi Data**: Zod

### Diagram Arsitektur Dasar

```mermaid
graph TD
    Client[Client Browser] <-->|HTTP/HTTPS| NextJS[Next.js Server]
    
    subgraph "Next.js Application"
        UI[React Server/Client Components]
        Actions[Server Actions]
        API[API Routes /api/upload]
        Auth[NextAuth.js]
    end
    
    UI --> Actions
    UI --> API
    UI --> Auth
    
    Actions --> Prisma[Prisma ORM]
    API --> FileSystem[File System /uploads]
    Auth --> Prisma
    
    Prisma <--> MySQL[(MySQL Database)]
```

---

## 2. Struktur Folder Proyek

Pemahaman struktur folder sangat penting sebelum melakukan modifikasi kode:

- `src/app/`: Mengandung *routing* aplikasi (halaman frontend). Terdapat folder `(protected)` untuk halaman yang butuh *login*.
- `src/app/actions/`: Tempat menampung **Server Actions** (logika *backend*). Fungsi di sini akan dijalankan di server namun dapat dipanggil langsung dari komponen UI klien.
- `src/app/api/`: API konvensional (saat ini khusus `/upload` karena *Server Action* sering bermasalah dengan *payload file* besar di *proxy/cPanel*).
- `src/components/`: Kumpulan komponen UI yang dapat digunakan kembali (*reusable*), seperti form, tombol, dan navigasi.
- `src/lib/`: Kumpulan fungsi *helper* seperti inisialisasi prisma (`prisma.ts`), validasi Zod (`validation/`), dan pengecekan akses (`auth-guard.ts`).
- `prisma/`: File `schema.prisma` yang mendefinisikan struktur database Anda.
- `public/`: Aset publik (gambar, icon, dll).

---

## 3. Konfigurasi Lingkungan (Environment)

Aplikasi membutuhkan file `.env` (untuk *development*) atau `.env.production` (untuk server) dengan *key* wajib berikut:

```env
# Koneksi Database MySQL
DATABASE_URL="mysql://user_db:password_db@localhost:3306/nama_database"

# URL Utama Aplikasi (Wajib sama persis dengan URL live untuk keperluan auth)
NEXTAUTH_URL="https://hris.domainanda.com"

# Secret Key untuk enkripsi sesi login (Bisa dihasilkan dari string acak yang panjang)
NEXTAUTH_SECRET="a8f9c21b3d...string_bebas_minimal_32_karakter"
```

> [!WARNING]
> Jangan pernah meng-*commit* file `.env` ke Git atau menimpanya saat melakukan proses *deploy zip*.

---

## 4. Logika Bisnis Utama (Core Logic)

### Server Actions (Contoh: Menambah Karyawan)
Dalam pengembangan aplikasi ini, logika manipulasi *database* **tidak** menggunakan struktur *REST API* konvensional. Kita menggunakan *Server Actions* milik Next.js. 

Berikut adalah pola standar untuk menambah/mengubah data (`src/app/actions/employee.ts`):

```typescript
'use server'

import { prisma } from '@/lib/prisma'
import { requirePermission } from '@/lib/auth-guard'
import { fail } from '@/lib/result'
import { isRedirectError } from 'next/dist/client/components/redirect' // Wajib saat pakai try/catch

export async function createEmployee(data: Record<string, any>) {
  try {
    // 1. Cek Autentikasi (Bisa melempar NEXT_REDIRECT)
    await requirePermission('employee_create')

    // 2. Validasi & Simpan ke DB
    await prisma.employee.create({ data: { ... } })

    return { success: true }
  } catch (error) {
    // 3. Jangan tangkap error redirect dari Next.js!
    if (error instanceof Error && error.message === 'NEXT_REDIRECT') throw error;
    
    // 4. Tangani error database
    console.error(error)
    return fail('Gagal menyimpan data')
  }
}
```

### Parsing Excel & Zona Waktu (Timezone)
Saat membaca data `Date` dari Excel, sering terjadi *bug* tanggal mundur 1 hari (contoh: 15 Juli menjadi 14 Juli) karena pembacaan zona waktu lokal vs UTC. 

**Solusi Kode:** Kita wajib menggunakan method UTC saat menarik data tanggal dari library `XLSX` (`src/components/import-excel-button.tsx`):
```typescript
// JANGAN gunakan: date.getFullYear()
// GUNAKAN: date.getUTCFullYear()
const parsedDate = new Date(
  Date.UTC(date.getUTCFullYear(), date.getUTCMonth(), date.getUTCDate())
)
```

---

## 5. Sistem Upload File

Untuk pengunggahan foto dan dokumen (KTP/Jamsostek), aplikasi **tidak** menggunakan Server Actions. Server Actions sering memotong (truncate) payload `FormData` saat di-*hosting* melalui proxy Node.js (seperti Phusion Passenger di cPanel).

**Mekanisme Saat Ini:**
1. UI Client (`src/components/image-upload.tsx`) mengompresi ukuran gambar terlebih dahulu.
2. Mengirim file ke `/api/upload` menggunakan metode `fetch` standar.
3. Server menyimpannya ke *local filesystem*.

---

## 6. Panduan Troubleshooting (Masalah & Solusi)

Bagian ini memuat masalah (*bug*) yang sering ditemui selama proses *development/deployment* beserta perbaikannya.

### Kasus 1: Error `NEXT_REDIRECT` di Log Server
**Gejala:** Karyawan/User tidak bisa masuk (mentok di halaman login) atau tiba-tiba logout. Pada file `stderr.log` di server muncul log:
`{"level":"error","message":"getEmployees failed","error":"Error: NEXT_REDIRECT"}`

**Penyebab:**
Fungsi `requireAuth()` atau `requirePermission()` memanggil fungsi `redirect('/login')` milik Next.js. Pemanggilan ini menghasilkan *Error* internal bernama `NEXT_REDIRECT`. Jika *error* ini tertangkap di dalam blok `catch` umum kita dan kita tidak melemparnya (throw) kembali, proses redirect akan dibatalkan oleh *framework*.

**Solusi:**
Selalu pastikan Anda meletakkan kode ini di setiap blok `catch` pada file *Server Action*:
```typescript
catch (error) {
  if (error instanceof Error && error.message === 'NEXT_REDIRECT') throw error;
  // Lanjutkan penanganan error lainnya
}
```

### Kasus 2: Login NextAuth Gagal Sepenuhnya (FATAL)
**Gejala:** Setelah mengekstrak *update* aplikasi di cPanel, *login* gagal sama sekali. Log `stderr.log` menunjukkan peringatan berulang: `FATAL: NEXTAUTH_SECRET belum diisi`.

**Penyebab:** 
File `.env.production` atau `.env` yang berada di server ikut tertimpa oleh file *zip* dari *developer*, sehingga *environment variables* vital di server hilang.

**Solusi:**
1. Masuk ke cPanel > File Manager.
2. Isi ulang file `.env` dengan variabel `NEXTAUTH_URL` dan `NEXTAUTH_SECRET` (Lihat Bab 3).
3. Saat men-zip aplikasi di sisi lokal untuk *deployment*, gunakan perintah yang spesifik (jangan zip folder sembarangan):
```powershell
Compress-Archive -Path .next, public, prisma, package.json, package-lock.json, next.config.ts, server.js, prisma.config.ts -DestinationPath deploy.zip -Force
```

### Kasus 3: Data Kontrak Tidak Cocok Antara Tabel dan Dashboard
**Gejala:** Dashboard menunjukkan ada 138 kontrak *expired*, tapi di daftar tabel jika difilter muncul 200+ *expired*.

**Penyebab:** 
Filter tabel sebelumnya tidak menyaring kontrak mana yang merupakan **kontrak terakhir (terbaru)** dari karyawan, melainkan melampirkan seluruh riwayat historis kontrak.

**Solusi Kode (`src/app/actions/employee.ts`):**
Diperlukan parameter agar filter hanya memeriksa array kontrak di index ke-0 (karena tabel diatur untuk meletakkan iterasi kontrak terbaru di index 0) dan yang berstatus `AKTIF`.
```typescript
const filtered = all.filter(e => 
  (e.status === 'AKTIF') && // Hanya baca karyawan yang tidak diarsipkan
  matchesContractBucket(e.contracts[0]?.traineeSelesai, filterVal) // Hanya baca kontrak indeks [0]
)
```

---

## 7. Referensi Perintah Penting (Cheatsheet)

**Melihat Log Error di Server (Terminal cPanel)**
```bash
tail -f stderr.log        # Memantau error secara realtime (live)
tail -n 50 stderr.log     # Melihat 50 baris terakhir dari error log
```

**Restart Server Passenger (cPanel)**
```bash
touch tmp/restart.txt
```

**Menerapkan Perubahan Skema Database**
Apabila Anda menambahkan kolom baru di `prisma/schema.prisma`:
```bash
npx prisma generate       # (Lokal) Refresh Prisma Client
npx prisma db push        # (Lokal/Server) Sinkronisasi kolom ke database MySQL
```
