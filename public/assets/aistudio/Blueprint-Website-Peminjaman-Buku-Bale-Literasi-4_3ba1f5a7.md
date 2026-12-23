Berikut struktur folder yang saya sarankan untuk **Lapak Baca** menggunakan **Next.js App Router, Supabase, dan Google Form**. Frontend dan backend berada dalam **satu proyek**, tetapi kita pisahkan berdasarkan fungsi agar mudah dibaca di VS Code.

**Penanda:**

- 🎨 **Frontend** — halaman dan komponen tampilan.
- ⚙️ **Backend** — pemrosesan data, aturan peminjaman, dan integrasi.
- 🗄️ **Database** — struktur dan perubahan database.
- 🔧 **Konfigurasi** — pengaturan proyek.
- 🔁 **Campuran** — file halaman Next.js yang menampilkan UI dan bisa mengambil data dari server.

```text
lapak-baca/
│
├── app/                               # 🔁 Halaman website dan API Next.js
│   │
│   ├── layout.tsx                     # 🎨 Layout utama: struktur halaman, font, metadata
│   ├── page.tsx                       # 🔁 Beranda: informasi Lapak Baca dan buku pilihan
│   ├── globals.css                    # 🎨 Warna, font, dan gaya global
│   ├── loading.tsx                    # 🎨 Tampilan saat halaman sedang dimuat
│   ├── not-found.tsx                  # 🎨 Tampilan ketika halaman tidak ditemukan
│   │
│   ├── katalog/
│   │   ├── page.tsx                   # 🔁 Halaman daftar dan pencarian buku
│   │   └── loading.tsx                # 🎨 Tampilan loading katalog
│   │
│   ├── buku/
│   │   └── [slug]/
│   │       ├── page.tsx               # 🔁 Detail buku, sinopsis, dan stok
│   │       └── loading.tsx            # 🎨 Tampilan loading detail buku
│   │
│   ├── pinjam/
│   │   └── [kode]/
│   │       └── page.tsx               # 🔁 Ringkasan buku, kode, dan tautan Google Form
│   │
│   ├── admin/
│   │   ├── login/
│   │   │   └── page.tsx               # 🎨 Halaman login admin
│   │   │
│   │   └── (dashboard)/               # 🔁 Kelompok halaman setelah admin masuk
│   │       ├── layout.tsx             # 🔁 Layout dasbor dan pemeriksaan sesi admin
│   │       ├── page.tsx               # 🔁 Dasbor: ringkasan dan pengingat
│   │       │
│   │       ├── buku/
│   │       │   ├── page.tsx           # 🔁 Daftar buku untuk admin
│   │       │   ├── tambah/
│   │       │   │   └── page.tsx       # 🎨 Halaman tambah buku
│   │       │   └── [id]/
│   │       │       └── edit/
│   │       │           └── page.tsx   # 🔁 Halaman edit data buku
│   │       │
│   │       ├── peminjaman/
│   │       │   ├── page.tsx           # 🔁 Daftar dan filter peminjaman
│   │       │   └── [id]/
│   │       │       └── page.tsx       # 🔁 Detail pengajuan dan aksi admin
│   │       │
│   │       ├── respons-form/
│   │       │   └── page.tsx           # 🔁 Daftar respons form dan kendala sinkronisasi
│   │       │
│   │       └── pengaturan/
│   │           └── page.tsx           # 🔁 Pengaturan jadwal dan tautan formulir
│   │
│   └── api/                           # ⚙️ BACKEND: endpoint server
│       │
│       ├── books/
│       │   ├── route.ts               # ⚙️ Mengambil daftar buku
│       │   └── [slug]/
│       │       └── route.ts           # ⚙️ Mengambil detail buku berdasarkan slug
│       │
│       ├── borrow-request-code/
│       │   ├── route.ts               # ⚙️ Membuat kode pengajuan untuk buku
│       │   └── [kode]/
│       │       └── route.ts           # ⚙️ Memeriksa kode pengajuan
│       │
│       ├── webhook/
│       │   └── form/
│       │       └── route.ts           # ⚙️ Menerima respons Google Form
│       │
│       └── admin/
│           ├── books/
│           │   ├── route.ts           # ⚙️ Daftar dan tambah buku oleh admin
│           │   └── [id]/
│           │       └── route.ts       # ⚙️ Perbarui atau arsipkan buku
│           │
│           ├── loans/
│           │   ├── route.ts           # ⚙️ Mengambil daftar peminjaman
│           │   └── [id]/
│           │       ├── route.ts       # ⚙️ Mengambil detail peminjaman
│           │       ├── approve/
│           │       │   └── route.ts   # ⚙️ Setujui pengajuan dan reservasi stok
│           │       ├── reject/
│           │       │   └── route.ts   # ⚙️ Tolak pengajuan beserta alasan
│           │       ├── cancel/
│           │       │   └── route.ts   # ⚙️ Batalkan reservasi dan lepaskan stok
│           │       ├── deliver/
│           │       │   └── route.ts   # ⚙️ Catat serah-terima dan jatuh tempo
│           │       └── return/
│           │           └── route.ts   # ⚙️ Catat pengembalian dan kondisi buku
│           │
│           ├── form-submissions/
│           │   └── route.ts           # ⚙️ Melihat respons dan hasil pemrosesan
│           │
│           ├── dashboard/
│           │   └── route.ts           # ⚙️ Data ringkasan dan pengingat dasbor
│           │
│           └── settings/
│               └── route.ts           # ⚙️ Membaca dan memperbarui pengaturan
│
├── components/                        # 🎨 FRONTEND: komponen tampilan yang dipakai ulang
│   ├── layout/
│   │   ├── Navbar.tsx                 # 🎨 Navigasi website publik
│   │   ├── Footer.tsx                 # 🎨 Lokasi, jadwal, dan informasi komunitas
│   │   ├── AdminSidebar.tsx           # 🎨 Menu samping admin
│   │   └── AdminHeader.tsx            # 🎨 Bagian atas dasbor admin
│   │
│   ├── books/
│   │   ├── BookCard.tsx               # 🎨 Kartu buku di katalog
│   │   ├── BookFilter.tsx             # 🎨 Pencarian dan filter kategori
│   │   └── BookAvailability.tsx       # 🎨 Label tersedia atau stok habis
│   │
│   ├── loans/
│   │   ├── LoanStatusBadge.tsx        # 🎨 Label status peminjaman
│   │   ├── LoanTable.tsx              # 🎨 Tabel peminjaman untuk admin
│   │   └── LoanActionButtons.tsx      # 🎨 Tombol setujui, tolak, serahkan, kembali
│   │
│   ├── dashboard/
│   │   ├── SummaryCard.tsx            # 🎨 Kartu ringkasan angka
│   │   └── DueReminderList.tsx        # 🎨 Daftar H-3 sampai terlambat
│   │
│   └── ui/
│       ├── Button.tsx                 # 🎨 Tombol yang dipakai ulang
│       ├── Input.tsx                  # 🎨 Kolom input
│       ├── Badge.tsx                  # 🎨 Label kecil untuk status
│       └── Modal.tsx                  # 🎨 Kotak dialog konfirmasi
│
├── lib/                               # ⚙️ Fungsi pendukung dan aturan aplikasi
│   ├── server/                        # ⚙️ Logika yang digunakan di server
│   │   ├── books.ts                   # ⚙️ Operasi data buku dan katalog
│   │   ├── loans.ts                   # ⚙️ Aturan status peminjaman
│   │   ├── inventory.ts               # ⚙️ Pengelolaan dan perubahan stok
│   │   ├── request-codes.ts           # ⚙️ Pembuatan dan pemeriksaan kode
│   │   ├── form-submissions.ts        # ⚙️ Pemrosesan respons Google Form
│   │   ├── dashboard.ts               # ⚙️ Menghitung data ringkasan dasbor
│   │   └── settings.ts                # ⚙️ Membaca pengaturan operasional
│   │
│   ├── supabase/
│   │   ├── client.ts                  # 🔁 Koneksi Supabase untuk kebutuhan browser
│   │   └── server.ts                  # ⚙️ Koneksi Supabase untuk kebutuhan server
│   │
│   ├── validation/
│   │   ├── book.ts                    # ⚙️ Aturan pemeriksaan input buku
│   │   ├── loan.ts                    # ⚙️ Aturan pemeriksaan data peminjaman
│   │   └── form-submission.ts         # ⚙️ Pemeriksaan data dari Google Form
│   │
│   └── utils/
│       ├── date.ts                    # 🔁 Fungsi tanggal dan zona waktu WITA
│       ├── phone.ts                   # 🔁 Fungsi menyeragamkan format nomor HP
│       └── format.ts                  # 🔁 Fungsi format teks yang dipakai ulang
│
├── types/                             # 🔁 Definisi bentuk data TypeScript
│   ├── book.ts                        # 🔁 Tipe data buku
│   ├── loan.ts                        # 🔁 Tipe data peminjaman dan status
│   ├── admin.ts                       # 🔁 Tipe data admin
│   └── form-submission.ts             # 🔁 Tipe data respons formulir
│
├── supabase/
│   └── migrations/                    # 🗄️ DATABASE: perubahan struktur database
│       ├── 001_create_books.sql       # 🗄️ Membuat struktur data buku
│       ├── 002_create_loans.sql       # 🗄️ Membuat struktur data peminjaman
│       ├── 003_create_form_data.sql   # 🗄️ Data kode dan respons formulir
│       ├── 004_create_admin_data.sql  # 🗄️ Profil admin dan pengaturan
│       └── 005_create_logs.sql        # 🗄️ Riwayat dan log aktivitas
│
├── integrations/
│   └── google-apps-script/
│       └── form-submit.gs             # ⚙️ Skrip Google untuk mengirim respons ke backend
│
├── public/                            # 🎨 Aset yang dapat diakses publik
│   ├── images/
│   │   └── book-placeholder.png       # 🎨 Gambar pengganti jika sampul belum tersedia
│   └── favicon.ico                    # 🎨 Ikon pada tab browser
│
├── .env.example                       # 🔧 Contoh nama konfigurasi tanpa nilai rahasia
├── .env.local                         # 🔧 Konfigurasi lokal; jangan dibagikan
├── .gitignore                         # 🔧 Daftar file yang tidak dimasukkan ke Git
├── package.json                       # 🔧 Daftar dependensi dan perintah proyek
├── next.config.ts                     # 🔧 Pengaturan Next.js
├── tsconfig.json                      # 🔧 Pengaturan TypeScript
└── README.md                          # 🔧 Panduan instalasi dan menjalankan proyek
```

## Cara membaca struktur ini

### 1. Bagian frontend 🎨

Frontend terutama berada di:

```text
components/
app/**/page.tsx
app/globals.css
public/
```

Contohnya:

- `BookCard.tsx` mengatur tampilan kartu buku.
- `Navbar.tsx` mengatur tampilan menu navigasi.
- `globals.css` mengatur warna dan gaya umum.
- `app/katalog/page.tsx` menghasilkan halaman katalog.

**Catatan:** `page.tsx` saya tandai campuran karena di Next.js halaman bisa mengambil data di server sekaligus menghasilkan tampilan. Jadi, halaman tersebut tidak selalu murni berjalan di browser.

### 2. Bagian backend ⚙️

Backend terutama berada di:

```text
app/api/
lib/server/
integrations/google-apps-script/
```

Contohnya:

- `webhook/form/route.ts` menerima respons dari integrasi formulir.
- `loans/[id]/approve/route.ts` menerima aksi persetujuan admin.
- `lib/server/inventory.ts` memuat logika pengelolaan stok.
- `form-submit.gs` adalah skrip yang nantinya dipasang di lingkungan Google Apps Script.

### 3. Bagian database 🗄️

```text
supabase/migrations/
```

Folder ini berisi file SQL untuk mendefinisikan struktur database Supabase. Contohnya, tabel buku dan tabel peminjaman.

**Penting:** database sebenarnya berada di **Supabase**, bukan di folder tersebut. File migrasi digunakan sebagai catatan dan cara membentuk strukturnya.

## Contoh hubungan frontend dan backend

Misalnya admin menyetujui pengajuan:

```mermaid
flowchart LR
  A["Admin menekan tombol Setujui"] --> B["Frontend: LoanActionButtons.tsx"]
  B --> C["Backend: approve/route.ts"]
  C --> D["Backend: aturan peminjaman dan stok"]
  D --> E[("Database Supabase")]
  E --> F["Hasil ditampilkan kembali di dasbor"]
```

**Intinya:** frontend menampilkan tombol dan hasilnya; backend memeriksa aturan serta memproses persetujuan; database menyimpan perubahan.

Struktur ini adalah **rancangan acuan**, bukan berarti semua file harus langsung dibuat sekaligus. Saat prototype dimulai, kita bisa membangun fitur katalog dan pengelolaan buku terlebih dahulu, lalu menambahkan pengajuan dan peminjaman secara bertahap.