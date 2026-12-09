<div align="center">

# 🏋️ DULS.GYM

### Built for Your Next Level

**Sistem Informasi Manajemen Gym dan Membership Berbasis Web**

[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Base44](https://img.shields.io/badge/Backend-Base44-BFF04C?style=for-the-badge&logoColor=black)](https://base44.com/)
[![Stripe](https://img.shields.io/badge/Stripe-Test_Mode-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Backend-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[🌐 Website](https://dulsgym.base44.app) · [📖 Dokumentasi Deployment](docs/deployment-diagram.md) · [🎨 UI Kit](src/assets/figma/dulsgym-ui-kit.svg)

*Kelola gym lebih efisien, pantau membership lebih mudah, dan bangun pengalaman latihan yang lebih baik.*

</div>

---

## 📑 Daftar Isi

- [Tentang DULS.GYM](#tentang)
- [Keunggulan Aplikasi](#keunggulan)
- [Fitur Lengkap](#fitur)
- [Hak Akses Pengguna](#hak-akses)
- [Tech Stack](#tech-stack)
- [Arsitektur Sistem](#arsitektur)
- [Alur Bisnis](#alur-bisnis)
- [Database dan Relasi Data](#database)
- [Dokumentasi API](#api)
- [Daftar Halaman](#halaman)
- [UI/UX dan Tampilan](#ui-ux)
- [Persyaratan Sistem](#persyaratan)
- [Instalasi dan Konfigurasi](#instalasi)
- [Integrasi Stripe](#stripe)
- [Panduan Penggunaan](#penggunaan)
- [Struktur Proyek](#struktur)
- [Deployment](#deployment)
- [Keamanan Sistem](#keamanan)
- [Pengujian](#pengujian)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Kontribusi dan Lisensi](#kontribusi)

---

<a id="tentang"></a>
## 🌟 Tentang DULS.GYM

**DULS.GYM** adalah aplikasi manajemen gym berbasis web yang mengintegrasikan pengelolaan anggota, paket membership, pembayaran, pencatatan kunjungan, serta laporan operasional dalam satu sistem. Aplikasi ini menyediakan dua ruang kerja yang disesuaikan dengan peran pengguna, yaitu administrator dan anggota gym.

Berbeda dengan membership yang hanya mengandalkan periode bulanan, DULS.GYM menggunakan sistem **kuota kunjungan**. Anggota dapat membeli paket sesuai kebutuhan, menggunakan satu kuota setiap kali melakukan check-in, dan menambah kuota tanpa menghapus sisa kunjungan sebelumnya. Paket tidak memiliki batas masa aktif berdasarkan waktu dalam implementasi saat ini.

### Latar Belakang

Pengelolaan gym secara manual berpotensi menimbulkan kesalahan pencatatan transaksi, kesulitan memantau sisa kunjungan, dan keterlambatan dalam penyusunan laporan. DULS.GYM dirancang untuk membantu memusatkan aktivitas tersebut melalui antarmuka digital yang terhubung dengan layanan autentikasi, penyimpanan data, dan pembayaran.

### Tujuan Pengembangan

- Mempermudah administrator dalam mengelola data anggota dan paket membership.
- Membantu anggota memantau kuota dan status pembayaran secara mandiri.
- Menyediakan pilihan pembayaran di gym maupun secara online.
- Menjaga konsistensi pencatatan transaksi dan kunjungan anggota.
- Menyajikan informasi pendapatan dan aktivitas gym sebagai dasar evaluasi operasional.

> **Built for Your Next Level** — satu sistem untuk pengelolaan gym dan perjalanan latihan anggota.

<a id="keunggulan"></a>
## 🚀 Keunggulan Aplikasi

| Keunggulan | Deskripsi |
| --- | --- |
| 🎟️ Visit-based membership | Kuota berdasarkan jumlah kunjungan, tanpa masa kedaluwarsa berdasarkan tanggal. |
| 💳 Flexible payment | Pemesanan pembayaran di tempat dan pembayaran kartu melalui Stripe Checkout (mode uji). |
| 🔄 Automatic quota update | Kuota ditambahkan setelah pembayaran terverifikasi; perpanjangan bersifat kumulatif. |
| 👥 Role-based workspace | Navigasi dan akses data disesuaikan dengan peran admin atau anggota. |
| 📊 Operational insights | Statistik, grafik pendapatan bulanan, dan performa paket membership. |
| 📱 Responsive interface | Tampilan gelap dengan navigasi yang menyesuaikan ukuran layar. |
| ☁️ Managed backend | Autentikasi, entitas data, fungsi serverless, dan hosting terintegrasi dengan Base44. |
| 🎨 Figma-ready assets | UI kit SVG dan design tokens tersedia dalam repository. |

---

<a id="fitur"></a>
## ✨ Fitur Lengkap

### 🔐 Autentikasi dan Akun

- Login menggunakan email dan kata sandi atau Google OAuth.
- Registrasi anggota dengan verifikasi kode email (OTP).
- Pengiriman ulang kode verifikasi dan pemulihan kata sandi.
- Validasi kata sandi minimal 8 karakter pada form registrasi.
- Pengalihan halaman berdasarkan autentikasi dan peran akun.
- Logout dari ruang kerja.

### 👑 Dashboard Administrator

- Total anggota dan jumlah membership aktif.
- Total pendapatan dari pembayaran berstatus lunas.
- Jumlah transaksi yang menunggu verifikasi.
- Jumlah check-in hari ini.
- Grafik pendapatan bulanan dan transaksi terbaru.
- Akses cepat menuju pengelolaan anggota, paket, dan pembayaran.

### 👥 Manajemen Anggota

- Mengundang anggota melalui email.
- Menampilkan daftar anggota dengan pencarian nama atau email, filter status, dan pagination.
- Mengubah nama dan nomor telepon anggota.
- Mengaktifkan atau menangguhkan membership sesuai kuota yang tersedia.
- Menghapus anggota secara logis (*soft delete*) tanpa menghapus riwayat transaksi secara langsung.
- Memantau sisa kuota serta total kunjungan anggota.

### 📦 Manajemen Paket Membership

- Menambahkan, mengubah, dan menghapus paket.
- Mengatur nama, harga, deskripsi, fasilitas, dan jumlah kunjungan.
- Menandai paket aktif atau paket unggulan/populer.
- Menampilkan katalog paket yang aktif kepada anggota beserta detailnya.
- Validasi harga minimal Rp10.000 dan kuota berupa bilangan bulat minimal satu kunjungan.

### 💳 Manajemen Pembayaran

- Membuat pesanan pembayaran di gym (tunai/pembayaran di tempat).
- Membeli paket online melalui Stripe Checkout menggunakan kartu dalam mode uji.
- Admin dapat mencatat transaksi di gym untuk anggota.
- Admin dapat menyetujui atau menolak pembayaran di tempat yang masih pending.
- Verifikasi online melalui Stripe webhook dan pemeriksaan sesi checkout di sisi server.
- Menampilkan detail transaksi, metode, status pembayaran, nominal dalam rupiah, serta kuota paket.
- Memfilter riwayat transaksi berdasarkan status dan metode pembayaran.
- Menandai sesi Stripe yang kedaluwarsa melalui webhook.

### 🏃 Membership dan Check-in

- Anggota dapat melihat status, sisa kuota, dan total kunjungan.
- Admin dapat mencatat check-in ketika membership aktif dan kuota masih tersedia.
- Setiap check-in mengurangi satu kuota serta menambah total kunjungan.
- Status membership menjadi `inactive` ketika kuota terakhir digunakan.
- Perpanjangan membership menambahkan kuota baru ke kuota yang tersisa.
- Pencatatan kunjungan tersimpan sebagai entitas `GymVisit`.

### 🙋 Dashboard Anggota

- Informasi sisa kuota dan total kunjungan.
- Total pembayaran terverifikasi dan transaksi pending milik sendiri.
- Grafik pembayaran dan riwayat transaksi pribadi.
- Informasi status membership dan akses cepat untuk perpanjangan paket.

### 📈 Laporan Gym

- Ringkasan transaksi lunas, pendapatan, pembayaran pending, dan kunjungan.
- Filter rentang tanggal dalam UTC.
- Grafik pendapatan berdasarkan bulan.
- Tabel performa paket: jumlah terjual, kuota terjual, dan pendapatan.
- Ringkasan transaksi menggunakan tanggal pesanan; grafik dan performa paket menggunakan tanggal pembayaran terverifikasi.

### 🎨 Design Export

- Halaman ekspor desain khusus admin di `/design-export`.
- UI kit SVG yang mencakup 12 rancangan layar dan design system.
- Design tokens JSON untuk warna, tipografi, radius, dan spasi.
- Skrip untuk menghasilkan ulang aset desain.
- Tombol unduh source ZIP tersedia pada kode, tetapi aset ZIP internal perlu dilengkapi pada arsip ini (lihat [Troubleshooting](#troubleshooting)).

---

<a id="hak-akses"></a>
## 👤 Hak Akses Pengguna

Sistem memiliki dua peran akun pada entitas `User`: `admin` dan `user` (anggota). Pilihan tampilan login tidak memberikan hak admin; hak akses mengikuti role akun sebenarnya.

| Fitur | Admin | Anggota |
| --- | :---: | :---: |
| Login / logout | ✅ | ✅ |
| Dashboard sesuai peran | ✅ | ✅ |
| Melihat katalog dan detail paket | ✅ | ✅ |
| Membuat, mengubah, menghapus paket | ✅ | ❌ |
| Membeli paket untuk diri sendiri | — | ✅ |
| Mengundang dan mengelola anggota | ✅ | ❌ |
| Mencatat pembayaran di gym untuk anggota | ✅ | ❌ |
| Memverifikasi pembayaran di gym | ✅ | ❌ |
| Melihat riwayat pembayaran | Seluruh / pribadi | Pribadi |
| Melihat status membership | Seluruh | Pribadi |
| Mencatat check-in | ✅ | ❌ |
| Laporan operasional | ✅ | ❌ |
| Ekspor aset desain | ✅ | ❌ |

`—` : bukan alur utama peran tersebut.

---

<a id="tech-stack"></a>
## 🛠️ Tech Stack

### Frontend

| Teknologi | Versi di `package.json` | Fungsi |
| --- | --- | --- |
| React | ^18.2.0 | Komponen dan antarmuka SPA |
| Vite | ^8.2.0 | Development server dan build |
| Tailwind CSS | ^3.4.17 | Styling dan layout responsif |
| React Router DOM | ^6.26.0 | Routing dan navigasi |
| TanStack React Query | ^5.84.1 | Query, caching, pagination, dan sinkronisasi data |
| Radix UI / shadcn-style components | Beragam | Komponen dialog, form, tombol, dan kontrol UI |
| Recharts | ^2.15.4 | Grafik pendapatan |
| Lucide React | ^0.475.0 | Ikon antarmuka |
| JavaScript / JSX | — | Logika dan tampilan frontend |

### Backend dan Infrastruktur

| Teknologi | Fungsi |
| --- | --- |
| Base44 SDK (`^0.8.63` pada frontend) | Autentikasi, akses entitas, dan pemanggilan fungsi |
| Base44 Entities | Penyimpanan data terkelola dan Row-Level Security (RLS) |
| TypeScript | Logika bisnis backend |
| Deno / Base44 Runtime | Menjalankan fungsi serverless |
| Stripe SDK (`17.7.0` pada backend) | Checkout, verifikasi transaksi, dan webhook |
| Base44 Hosting | Hosting aplikasi dan deployment |
| ESLint | Pemeriksaan kode secara statis |

Aplikasi tidak menyediakan skema SQL atau server MySQL terpisah. Definisi data berada pada file JSONC di `base44/entities/`.

---

<a id="arsitektur"></a>
## 🏗️ Arsitektur Sistem

DULS.GYM menggunakan arsitektur SPA dengan backend terkelola. Frontend berkomunikasi dengan Base44 melalui SDK, sedangkan operasi bisnis tertentu dijalankan oleh fungsi serverless menggunakan service role setelah pemeriksaan hak akses.

```mermaid
flowchart TD
    A[Administrator] --> C[Browser / React SPA]
    B[Anggota] --> C
    C --> D[Base44 Auth]
    C --> E[Base44 SDK / Entity API]
    C --> F[Serverless Functions]
    E --> G[(Base44 Entities + RLS)]
    F --> G
    F --> H[Shared Business Logic]
    H --> G
    F --> I[Stripe Checkout API]
    C -->|Redirect checkout| I
    I -->|Webhook| J[stripeWebhook]
    J --> H
    K[Runtime Secrets] --> F
    K --> J
```

| Lapisan | Tanggung jawab |
| --- | --- |
| Presentation layer | Halaman, komponen UI, navigasi, dan interaksi pengguna. |
| Authentication layer | Identitas, sesi login, verifikasi akun, dan role pengguna. |
| Application layer | Pemanggilan fungsi, state data, dan alur bisnis gym. |
| Data layer | Entitas anggota, paket, pembayaran, kunjungan, dan user. |
| External payment layer | Checkout, status pembayaran, dan webhook Stripe. |

Dokumentasi node, protokol, dan deployment yang lebih lengkap tersedia di [docs/deployment-diagram.md](docs/deployment-diagram.md).

<a id="alur-bisnis"></a>
## 🔁 Alur Bisnis

### 1. Pembelian Paket Membership

```mermaid
flowchart TD
    A([Mulai]) --> B[Login anggota]
    B --> C[Pilih paket aktif]
    C --> D{Metode pembayaran}
    D -->|Di gym| E[Buat pesanan pending]
    E --> F[Bayar di resepsionis]
    F --> G{Verifikasi admin}
    G -->|Tolak| R[Status rejected]
    G -->|Setuju| P[Status paid]
    D -->|Online| H[Buat transaksi dan sesi Stripe]
    H --> I[Stripe Checkout]
    I --> J{Hasil verifikasi server}
    J -->|Lunas| P
    J -->|Belum lunas| Q[Kuota belum ditambahkan]
    J -->|Sesi kedaluwarsa| X[Status expired]
    P --> K[Tambahkan kuota satu kali per transaksi]
    K --> L[Membership aktif jika tidak suspended]
    R --> Z([Selesai])
    Q --> Z
    X --> Z
    L --> Z
```

### 2. Pencatatan Kunjungan

```mermaid
flowchart TD
    A([Mulai]) --> B[Admin memilih anggota]
    B --> C{Aktif dan kuota tersedia?}
    C -->|Tidak| D[Tolak check-in]
    C -->|Ya| E[Kurangi kuota 1 dan tambah total kunjungan]
    E --> F{Kuota habis?}
    F -->|Ya| G[Status inactive]
    F -->|Tidak| H[Status active]
    G --> I[Buat GymVisit]
    H --> I
    I --> J{Berhasil disimpan?}
    J -->|Ya| K[Tampilkan hasil check-in]
    J -->|Tidak| L[Kembalikan kuota dan total kunjungan]
    D --> Z([Selesai])
    K --> Z
    L --> Z
```

### 3. Aturan Bisnis Utama

1. Akun baru mendapatkan data anggota dengan kuota awal nol dan status `inactive` saat `ensureMember` membuat profil anggota.
2. Paket yang dibeli harus aktif, berharga minimal Rp10.000, dan memiliki kuota bilangan bulat minimal satu.
3. Harga dan kuota transaksi diambil dari data paket di server, bukan dari nominal yang dikirim frontend.
4. Pembayaran pending, ditolak, atau kedaluwarsa tidak menambah kuota.
5. Pembayaran yang terverifikasi menambah sisa kuota; transaksi yang sama dirancang agar tidak diterapkan dua kali melalui `applied_payments`.
6. Anggota berstatus `suspended` tidak otomatis menjadi aktif saat pembayaran diterima.
7. Check-in hanya dapat dilakukan admin jika membership aktif dan kuota positif.
8. Admin tidak dapat menghapus profil anggota dengan email akun admin sendiri melalui fungsi `deleteMember`.

**Contoh ilustrasi:** anggota memiliki 2 kuota, kemudian membeli paket 5 kunjungan dan membayar hingga terverifikasi. Kuotanya menjadi 7. Setelah satu check-in, kuota menjadi 6.

---

<a id="database"></a>
## 🗄️ Database dan Relasi Data

Terdapat lima definisi entitas yang digunakan dalam proyek ini. ID record dikelola oleh Base44. Relasi di bawah merupakan relasi logis melalui field referensi string, bukan deklarasi foreign key SQL.

```mermaid
erDiagram
    USER o|--o| GYM_MEMBER : "user_id / email"
    GYM_MEMBER ||--o{ GYM_PAYMENT : memiliki
    GYM_PACKAGE o|--o{ GYM_PAYMENT : dibeli_dalam
    GYM_MEMBER ||--o{ GYM_VISIT : melakukan

    USER {
        string id
        string role
    }
    GYM_MEMBER {
        string id
        string user_id
        string email
        string name
        string phone
        string status
        int remaining
        int total_visits
        string_array applied_payments
        boolean deleted
    }
    GYM_PACKAGE {
        string id
        string name
        string description
        number price
        int visits
        string features
        boolean featured
        boolean active
    }
    GYM_PAYMENT {
        string id
        string member_id
        string user_id
        string email
        string member_name
        string package_id
        string package_name
        number amount
        int visits
        string method
        string status
        string session_id
        datetime paid_at
        string note
    }
    GYM_VISIT {
        string id
        string member_id
        string email
        string member_name
        datetime checkin_at
    }
```

`GymPayment` menyimpan salinan nama paket, nominal, dan jumlah kunjungan saat transaksi dibuat, sehingga riwayat tidak bergantung pada keberadaan paket saat ini. Data anggota undangan dapat belum memiliki `user_id`.

| Entitas | Fungsi | Field utama |
| --- | --- | --- |
| [`User`](base44/entities/User.jsonc) | Peran akun autentikasi | `role` |
| [`GymMember`](base44/entities/GymMember.jsonc) | Profil dan kuota anggota | `email`, `name`, `status`, `remaining`, `total_visits` |
| [`GymPackage`](base44/entities/GymPackage.jsonc) | Katalog paket | `name`, `price`, `visits`, `active`, `featured` |
| [`GymPayment`](base44/entities/GymPayment.jsonc) | Transaksi membership | `member_id`, `package_id`, `amount`, `method`, `status` |
| [`GymVisit`](base44/entities/GymVisit.jsonc) | Catatan check-in | `member_id`, `email`, `checkin_at` |

### Status Membership

| Nilai | Makna |
| --- | --- |
| `active` | Membership aktif dan dapat digunakan untuk check-in jika kuota tersedia. |
| `inactive` | Belum aktif atau kuota telah habis. |
| `suspended` | Ditangguhkan; check-in tidak diizinkan. |

### Status Pembayaran

| Nilai | Makna |
| --- | --- |
| `pending` | Pesanan dibuat dan masih menunggu penyelesaian/verifikasi. |
| `paid` | Pembayaran terverifikasi. |
| `rejected` | Pembayaran di gym ditolak admin. |
| `expired` | Sesi pembayaran Stripe kedaluwarsa. |

---

<a id="api"></a>
## 🔌 Dokumentasi API dan Backend Functions

Frontend mengakses entitas melalui `base44.entities` dan menjalankan fungsi backend melalui `base44.functions.invoke()`. Tidak diperlukan server REST terpisah.

### Fungsi Serverless

| Fungsi | Input utama | Akses / fungsi |
| --- | --- | --- |
| [`gymAction`](base44/functions/gymAction/entry.ts) | `action`, payload sesuai aksi | Pengguna login; aksi administratif dibatasi untuk admin. |
| [`stripeCheckout`](base44/functions/stripeCheckout/entry.ts) | `package_id`, `member_id`, `origin` | Membuat pesanan online dan sesi Stripe. |
| [`verifyStripe`](base44/functions/verifyStripe/entry.ts) | `session_id` | Pemilik transaksi atau admin; verifikasi dari Stripe API. |
| [`stripeWebhook`](base44/functions/stripeWebhook/entry.ts) | Event Stripe dan header `stripe-signature` | Callback Stripe dengan verifikasi signature. |

### Daftar Aksi `gymAction`

| Action | Payload tambahan | Akses |
| --- | --- | --- |
| `ensureMember` | — | Pengguna login |
| `requestCash` | `package_id` | Pengguna login |
| `invite` | `email`, `name` | Admin |
| `cashForMember` | `member_id`, `package_id` | Admin |
| `approve` | `id` pembayaran | Admin |
| `reject` | `id` pembayaran, `note` (opsional) | Admin |
| `editMember` | `id` anggota, `name`, `phone` | Admin |
| `deleteMember` | `id` anggota | Admin |
| `toggleMember` | `id` anggota | Admin |
| `checkin` | `id` anggota | Admin |

Contoh pemanggilan fungsi dari frontend:

```javascript
import { base44 } from '@/api/base44Client';

// Membuat pesanan pembayaran di gym untuk akun yang sedang login.
const result = await base44.functions.invoke('gymAction', {
  action: 'requestCash',
  package_id: 'PACKAGE_ID', // Ganti dengan ID paket aktif.
});
console.log(result.data);
```

```javascript
// Mencatat check-in (khusus admin).
await base44.functions.invoke('gymAction', {
  action: 'checkin',
  id: 'MEMBER_ID', // Ganti dengan ID anggota yang aktif.
});
```

Fungsi menyediakan respons JSON. Kode menangani kondisi tidak terautentikasi (`401`), akses ditolak (`403`), dan kegagalan validasi/operasi (`400`) sesuai fungsi yang dipanggil.

<a id="halaman"></a>
## 🧭 Daftar Halaman

| Route | Halaman | Akses |
| --- | --- | --- |
| `/login` | Login | Publik |
| `/register` | Registrasi | Publik |
| `/forgot-password` | Lupa kata sandi | Publik |
| `/reset-password` | Reset kata sandi | Publik |
| `/` | Dashboard | Admin / anggota |
| `/paket` | Katalog atau pengelolaan paket | Admin / anggota |
| `/paket/:id` | Detail paket | Admin / anggota |
| `/membership` | Status membership dan check-in admin | Admin / anggota |
| `/riwayat` | Riwayat pembayaran pribadi | Admin / anggota |
| `/admin/anggota` | Data anggota | Admin |
| `/admin/pembayaran` | Pengelolaan pembayaran | Admin |
| `/admin/laporan` | Laporan operasional | Admin |
| `/design-export` | Ekspor desain | Admin |

---

<a id="ui-ux"></a>
## 🎨 UI/UX dan Tampilan Aplikasi

DULS.GYM menerapkan gaya visual *dark fitness dashboard* dengan aksen lime, tipografi Inter, komponen modular, sidebar desktop, dan navigasi responsif untuk layar kecil.

| Design token | Nilai |
| --- | --- |
| Background | `#0F1114` |
| Card | `#191B1F` |
| Primary / Lime | `#BFF04C` |
| Foreground | `#F3F5F6` |
| Muted foreground | `#979CA5` |
| Border | `#2B2F35` |
| Destructive | `#E75A5A` |
| Font | Inter |

### Dokumentasi Desain

| Aset | Keterangan |
| --- | --- |
| [DulsGYM UI Kit (SVG)](src/assets/figma/dulsgym-ui-kit.svg) | Rancangan 12 layar dan design system; dapat diimpor ke Figma. |
| [Design Tokens (JSON)](src/assets/figma/dulsgym-tokens.json) | Variabel warna, tipografi, spasi, dan radius. |
| [Generator desain](scripts/export-figma.mjs) | Skrip untuk menghasilkan ulang SVG dan JSON. |

Untuk menghasilkan ulang UI kit setelah dependency terpasang:

```bash
node scripts/export-figma.mjs
```

### Screenshots

Screenshot aplikasi yang dijalankan belum disertakan pada arsip sumber. Untuk melihat rancangan antarmuka yang tersedia, buka [UI Kit DULS.GYM](src/assets/figma/dulsgym-ui-kit.svg). UI kit merupakan aset rancangan, bukan bukti hasil pengujian aplikasi.

<!-- Tambahkan screenshot aktual jika sudah tersedia, misalnya:
| Dashboard Admin | Dashboard Anggota |
| --- | --- |
| ![Dashboard Admin](docs/screenshots/admin-dashboard.png) | ![Dashboard Anggota](docs/screenshots/member-dashboard.png) |
-->

---

<a id="persyaratan"></a>
## 📋 Persyaratan Sistem

- [Node.js](https://nodejs.org/) versi `20.19+` pada seri 20 atau `22.12+` sesuai batas versi Vite pada lockfile (disarankan versi LTS yang kompatibel).
- npm dan Git.
- [Deno](https://docs.deno.com/runtime/getting_started/installation/) untuk backend lokal Base44.
- Akun Base44 dengan akses ke aplikasi yang akan dihubungkan.
- Browser modern (Chrome, Edge, Firefox, atau Safari).
- Akun Stripe dengan kredensial mode uji untuk mencoba pembayaran online.

<a id="instalasi"></a>
## ⚙️ Instalasi dan Konfigurasi

### 1. Ambil source code

Clone repository milik proyek ini melalui menu **Code → HTTPS** di GitHub, atau ekstrak arsip source code yang tersedia.

```bash
# Ganti URL_REPOSITORY dengan URL repository DULS.GYM.
git clone URL_REPOSITORY dulsgym-website
cd dulsgym-website
```

Jika menggunakan ZIP, buka terminal pada folder yang berisi `package.json` dan folder `base44/`.

### 2. Install dependencies

```bash
npm install
npm install -g base44@latest
```

Pastikan Deno sudah terpasang. Periksa instalasi:

```bash
node --version
npm --version
deno --version
base44 --help
```

### 3. Hubungkan aplikasi Base44

```bash
base44 login
base44 link
```

Pilih aplikasi Base44 yang sesuai. `base44 link` perlu dilakukan pada setiap clone baru dan membuat file lokal `base44/.app.jsonc` yang tidak boleh dimasukkan ke Git. Akun yang digunakan harus memiliki akses terhadap aplikasi tersebut.

### 4. Lengkapi aset ekspor

Pada ZIP sumber ini, `src/assets/export/dulsgym-website.zip` belum tersedia, padahal diimpor oleh komponen `ExportFiles.jsx`. Salin arsip sumber DULS.GYM yang tersedia (tanpa secret atau data pribadi) ke lokasi tersebut dengan nama yang sama sebelum menjalankan Vite, atau ubah komponen ekspor agar tidak mengimpor aset yang tidak tersedia.

### 5. Jalankan aplikasi

```bash
base44 dev
```

Buka URL frontend yang ditampilkan CLI (biasanya `http://localhost:5173`). Perintah ini menjalankan backend lokal dan frontend bersama-sama sesuai `base44/config.jsonc`.

> [!IMPORTANT]
> Jangan menjalankan `npm run dev` sebagai pengganti `base44 dev` untuk penggunaan penuh. Vite saja tidak menyediakan backend Base44. Aplikasi juga perlu dipublikasikan minimal sekali agar konfigurasi publik dapat dimuat saat development lokal, sesuai panduan asli proyek.

### Konfigurasi Environment

Frontend membaca variabel berikut pada `src/lib/app-params.js`. Pada workflow Base44, konfigurasi aplikasi dihubungkan melalui CLI/plugin; sesuaikan dengan aplikasi sendiri jika melakukan konfigurasi manual.

| Variabel | Keterangan |
| --- | --- |
| `VITE_BASE44_APP_ID` | ID aplikasi Base44 |
| `VITE_BASE44_APP_BASE_URL` | URL dasar aplikasi |
| `VITE_BASE44_FUNCTIONS_VERSION` | Versi fungsi yang digunakan SDK |

Variabel berawalan `VITE_` dapat terekspos ke browser. Jangan menempatkan secret pembayaran di dalamnya.

### Data lokal dan akun administrator

- Entitas lokal bersifat *in-memory*, sehingga data lokal dapat hilang saat `base44 dev` dihentikan atau dimulai ulang.
- Siapkan akun admin melalui pengelolaan user di Base44; tidak ada kredensial admin default yang disertakan dalam arsip.
- Buat paket awal melalui menu **Paket membership** pada dashboard admin. Repository ini tidak menyertakan file seed database.
- Untuk OAuth dan integrasi yang diteruskan ke hosted app, pastikan pengaturan pada Base44 sesuai.

<a id="stripe"></a>
## 💳 Integrasi Stripe

Implementasi saat ini mendokumentasikan **Stripe test mode**, menggunakan kartu dan mata uang IDR. Jangan gunakan kartu sungguhan untuk pengujian.

### Runtime secrets

Konfigurasikan melalui pengelolaan Secrets pada Base44, bukan source code frontend.

| Secret | Keterangan |
| --- | --- |
| `STRIPE_SECRET_KEY` | Secret key Stripe yang dipakai server untuk memanggil API. |
| `STRIPE_WEBHOOK_SECRET` | Signing secret untuk memverifikasi webhook. |
| `STRIPE_PUBLISHABLE_KEY` | Publishable key yang dicantumkan dalam dokumentasi deployment; fungsi Checkout saat ini memakai redirect URL dari server. |
| `BASE44_APP_ID` | Identitas aplikasi yang dibaca runtime untuk metadata dan validasi transaksi. |

### Webhook

Pada dashboard Stripe mode uji, konfigurasi endpoint webhook untuk aplikasi Base44 yang sudah dipublikasikan. Dokumentasi proyek mencantumkan endpoint:

```text
https://dulsgym.base44.app/functions/stripeWebhook
```

Gunakan domain aplikasi sendiri jika berbeda, dan pastikan fungsi dapat menerima callback Stripe. Event yang ditangani:

- `checkout.session.completed`
- `checkout.session.async_payment_succeeded`
- `checkout.session.expired`

Setelah konfigurasi webhook, simpan signing secret yang sesuai ke `STRIPE_WEBHOOK_SECRET`.

### Pengujian checkout

| Data uji | Nilai |
| --- | --- |
| Nomor kartu uji | `4242 4242 4242 4242` |
| Tanggal kedaluwarsa | Tanggal masa depan yang valid |
| CVC | Tiga digit uji, misalnya `123` |

Checkout hanya menerima origin HTTPS dengan hostname berakhiran `.base44.app` atau `.base44.com` berdasarkan validasi kode saat ini. Gunakan hosted app atau preview Base44 untuk menguji alur checkout menyeluruh; origin localhost akan ditolak oleh validasi tersebut.

> Mode live memerlukan konfigurasi, pengujian ulang, dan penyesuaian informasi pada UI sebelum menerima pembayaran nyata.

---

<a id="penggunaan"></a>
## 📖 Panduan Penggunaan

### Untuk Administrator

1. Login menggunakan akun dengan role `admin`.
2. Buka menu **Paket membership** dan tambahkan paket dengan harga serta kuota yang sesuai.
3. Buka **Data anggota** untuk mengundang, mencari, atau memperbarui anggota.
4. Buka **Pembayaran** untuk meninjau pesanan pembayaran di gym dan menyetujui atau menolaknya.
5. Buka **Status membership** untuk mencatat check-in dan perpanjangan anggota.
6. Buka **Laporan** untuk melihat pendapatan, kunjungan, dan performa paket.

### Untuk Anggota

1. Registrasi akun atau masuk menggunakan akun yang tersedia.
2. Pilih paket aktif melalui menu **Paket membership**.
3. Tentukan pembayaran online atau di gym.
4. Jika membayar di gym, selesaikan pembayaran di resepsionis dan tunggu verifikasi admin.
5. Pantau status transaksi melalui **Riwayat pembayaran**.
6. Lihat kuota pada menu **Membership** dan minta admin mencatat check-in saat berkunjung.
7. Beli paket tambahan jika ingin menambah kuota.

---

<a id="struktur"></a>
## 📁 Struktur Proyek

```text
dulsgym-website/
├── base44/
│   ├── config.jsonc                # Konfigurasi build dan serving
│   ├── entities/
│   │   ├── User.jsonc              # Role akun
│   │   ├── GymMember.jsonc         # Profil dan kuota anggota
│   │   ├── GymPackage.jsonc        # Paket membership
│   │   ├── GymPayment.jsonc        # Transaksi
│   │   └── GymVisit.jsonc          # Riwayat check-in
│   ├── functions/
│   │   ├── gymAction/entry.ts      # Operasi bisnis gym
│   │   ├── stripeCheckout/entry.ts # Pembuatan checkout
│   │   ├── verifyStripe/entry.ts   # Verifikasi sesi
│   │   └── stripeWebhook/entry.ts  # Penanganan event Stripe
│   └── shared/
│       ├── gym.ts                  # Aturan membership dan transaksi
│       └── stripe.ts               # Integrasi dan validasi Stripe
├── docs/
│   └── deployment-diagram.md       # Dokumentasi deployment
├── scripts/
│   └── export-figma.mjs            # Generator UI kit dan tokens
├── src/
│   ├── api/
│   │   └── base44Client.js         # Inisialisasi SDK
│   ├── assets/
│   │   └── figma/                  # UI kit SVG dan design tokens JSON
│   ├── components/
│   │   ├── gym/                    # Komponen bisnis gym
│   │   ├── design/                 # Ekspor dan preview desain
│   │   ├── ui/                     # Komponen antarmuka reusable
│   │   ├── AuthLayout.jsx          # Layout autentikasi
│   │   └── ProtectedRoute.jsx      # Proteksi halaman
│   ├── hooks/                      # React hooks
│   ├── lib/                        # Auth, query client, konfigurasi
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── ForgotPassword.jsx
│   │   ├── ResetPassword.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Packages.jsx
│   │   ├── PackageDetail.jsx
│   │   ├── Members.jsx
│   │   ├── Membership.jsx
│   │   ├── Payments.jsx
│   │   ├── PaymentHistory.jsx
│   │   ├── Reports.jsx
│   │   └── DesignExport.jsx
│   ├── utils/
│   ├── App.jsx                     # Routing aplikasi
│   ├── index.css                   # Global styling
│   └── main.jsx                    # Entry point React
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── eslint.config.js
├── tailwind.config.js
├── vite.config.js
└── README.md
```

Pohon di atas merangkum folder dan file utama; tidak mencantumkan setiap komponen UI. Aset `src/assets/export/` perlu dilengkapi sebagaimana dijelaskan dalam instalasi.

### NPM Scripts

| Perintah | Fungsi |
| --- | --- |
| `npm run dev` | Menjalankan Vite; dipakai sebagai serve command oleh Base44. |
| `npm run build` | Membuat hasil build frontend di `dist/`. |
| `npm run preview` | Preview hasil build frontend (bukan backend lengkap). |
| `npm run lint` | Menjalankan ESLint untuk memeriksa error. |
| `npm run lint:fix` | Memperbaiki masalah lint yang dapat diperbaiki otomatis. |
| `npm run typecheck` | Pemeriksaan TypeScript sesuai `jsconfig.json`. |

<a id="deployment"></a>
## ☁️ Deployment

Untuk repository yang terhubung melalui sinkronisasi GitHub Base44:

1. Pastikan perubahan sudah diuji secara lokal dan tidak berisi secret.
2. Commit dan push perubahan ke repository yang terhubung.
3. Buka dashboard Base44:

```bash
base44 dashboard open
```

4. Publikasikan aplikasi melalui dashboard agar deployment mengikuti source yang tersinkronisasi.
5. Verifikasi autentikasi, data, dan webhook di lingkungan yang dituju.

Panduan asli proyek menyarankan tidak memakai `base44 deploy` langsung dalam workflow Git-sync ini agar state deployment tidak menyimpang dari repository.

Untuk mengembangkan frontend menggunakan hosted backend:

```bash
base44 dev --remote
```

> [!WARNING]
> Mode remote dapat mengubah data pada aplikasi hosted/produksi. Gunakan lingkungan pengujian terpisah jika memungkinkan.

Alamat website yang tercantum dalam dokumentasi sumber: [dulsgym.base44.app](https://dulsgym.base44.app). Status akses publik atau deployment aktif perlu dikonfirmasi secara langsung.

---

<a id="keamanan"></a>
## 🔒 Keamanan Sistem

Mekanisme yang terlihat pada implementasi source code:

| Mekanisme | Implementasi |
| --- | --- |
| Authentication | Pemeriksaan sesi melalui Base44 Auth dan `ProtectedRoute`. |
| Role-based access | Aksi administratif pada `gymAction` memeriksa `user.role === 'admin'`. |
| Row-Level Security | Entitas member, payment, dan visit membatasi pembacaan ke email pengguna sendiri atau admin; penulisan langsung dibatasi untuk admin. |
| Server-side payment validation | Memeriksa metadata aplikasi, ID pembayaran, sesi, mata uang, dan nominal Stripe. |
| Webhook signature | Memverifikasi event Stripe dengan signing secret. |
| Idempotency | `applied_payments` dan pembaruan bersyarat dirancang mencegah penambahan kuota berulang. |
| Consistency handling | Check-in menggunakan update bersyarat dan mekanisme kompensasi apabila pencatatan kunjungan gagal. |
| Secret management | Kunci Stripe dibaca di runtime fungsi dan file environment diabaikan oleh Git. |

Jangan commit token autentikasi, kunci Stripe, file `.env`, data pribadi anggota, atau arsip internal yang memuat informasi sensitif. Keamanan produksi tetap memerlukan pengujian akses, pemeriksaan konfigurasi, dan peninjauan kode; daftar ini bukan sertifikasi keamanan.

<a id="pengujian"></a>
## 🧪 Pengujian Sistem

### Pemeriksaan kode

```bash
npm run lint
npm run typecheck
npm run build
```

### Skenario Black-box Testing

Tabel berikut merupakan rencana pengujian berdasarkan aturan bisnis pada kode, bukan laporan pengujian yang sudah dilaksanakan.

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| TC-01 | Login dengan akun valid | Dashboard sesuai role terbuka. |
| TC-02 | Login dengan kredensial salah | Pesan kesalahan tampil. |
| TC-03 | Anggota mencoba membuka halaman admin | Akses ditolak atau diarahkan ke dashboard. |
| TC-04 | Anggota mengakses data milik pengguna lain | RLS mencegah pembacaan yang tidak diizinkan. |
| TC-05 | Admin membuat paket valid | Paket tersimpan dan tersedia jika aktif. |
| TC-06 | Harga paket di bawah Rp10.000 atau kuota nol | Validasi menolak data. |
| TC-07 | Anggota memesan pembayaran di gym | Transaksi pending, kuota tidak berubah. |
| TC-08 | Admin menyetujui pembayaran di gym | Status paid dan kuota bertambah. |
| TC-09 | Admin menolak pembayaran di gym | Status rejected tanpa perubahan kuota. |
| TC-10 | Pembayaran Stripe dengan kartu uji berhasil | Pembayaran terverifikasi dan kuota bertambah. |
| TC-11 | Webhook pembayaran yang sama diproses ulang | Kuota tidak ditambahkan dua kali. |
| TC-12 | Webhook dengan signature tidak valid | Permintaan ditolak. |
| TC-13 | Admin mencatat check-in anggota aktif | Kuota berkurang satu, catatan kunjungan dibuat. |
| TC-14 | Check-in dengan kuota nol / suspended | Check-in ditolak. |
| TC-15 | Check-in memakai kuota terakhir | Kuota nol dan status inactive. |
| TC-16 | Perpanjangan paket terverifikasi | Kuota baru ditambahkan ke sisa kuota. |
| TC-17 | Filter tanggal laporan | Data dan ringkasan mengikuti periode yang dipilih. |
| TC-18 | Membuka aplikasi pada layar kecil | Navigasi dan konten menyesuaikan ukuran layar. |

**Status validasi:** arsip yang tersedia tidak memuat test suite otomatis, hasil eksekusi black-box, atau hasil build terverifikasi. Lakukan pengujian setelah aset internal, akses Base44, dan konfigurasi Stripe dilengkapi.

<a id="troubleshooting"></a>
## 🛠️ Troubleshooting

| Kendala | Solusi / pemeriksaan |
| --- | --- |
| `[base44] Proxy not enabled` atau API gagal | Jalankan `base44 dev`, bukan Vite sendiri. |
| Aplikasi terus diarahkan ke login | Periksa status publish awal, link aplikasi, serta konfigurasi autentikasi. |
| `Failed to resolve import ... dulsgym-website.zip` | Lengkapi `src/assets/export/dulsgym-website.zip` atau ubah fitur unduh pada `src/components/design/ExportFiles.jsx`. Aset ini tidak terdapat dalam arsip sumber yang ditinjau. |
| Paket belum muncul | Login sebagai admin dan buat paket aktif. |
| Data lokal hilang setelah restart | Penyimpanan entitas lokal bersifat in-memory sesuai dokumentasi proyek. |
| Checkout menampilkan alamat kembali tidak valid | Gunakan HTTPS dengan hostname Base44 yang diizinkan oleh kode. |
| Pembayaran Stripe belum menambah kuota | Periksa status transaksi, metadata, signing secret, event webhook, dan log fungsi. |
| Menu admin tidak tampil | Pastikan role akun di Base44 benar-benar `admin`. |
| Error versi Node/Vite | Gunakan versi Node yang kompatibel dengan `package-lock.json`. |

---

<a id="roadmap"></a>
## 🗺️ Roadmap Pengembangan

Usulan pengembangan berikut belum diklaim sebagai fitur yang telah tersedia:

- [ ] Menambah test suite otomatis untuk aturan kuota, pembayaran, dan akses pengguna.
- [ ] Melengkapi aset ZIP internal serta screenshot aplikasi aktual.
- [ ] Menyediakan ekspor laporan transaksi ke CSV atau PDF.
- [ ] Menambahkan notifikasi ketika kuota membership hampir habis.
- [ ] Menambahkan riwayat kunjungan terperinci pada dashboard anggota.
- [ ] Mengevaluasi check-in berbasis QR code.
- [ ] Mempersiapkan dan menguji pembayaran Stripe live sebelum peluncuran komersial.

<a id="kontribusi"></a>
## 🤝 Kontribusi dan Lisensi

### Kontribusi

Apabila pemilik repository membuka kontribusi, perubahan dapat diajukan melalui alur GitHub berikut:

1. Fork repository atau buat branch baru jika memiliki akses tulis.
2. Buat branch fitur: `git checkout -b feature/nama-fitur`.
3. Lakukan perubahan dan jalankan pemeriksaan kode.
4. Commit dengan deskripsi yang jelas.
5. Push branch dan ajukan pull request untuk ditinjau.

### Developer

**DULS.GYM — Gym Management System**

<!-- Tambahkan nama anggota kelompok dan tautan profil GitHub masing-masing di sini. -->

### Lisensi

File `LICENSE` tidak ditemukan dalam arsip sumber. Hak penggunaan, modifikasi, dan distribusi mengikuti ketentuan pemilik proyek dan lisensi dependensi terkait. Tambahkan file lisensi yang telah disetujui pemilik jika repository akan didistribusikan secara publik.

### Referensi Teknis

- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vite.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Base44 CLI](https://docs.base44.com/developers/references/cli/commands/introduction)
- [Base44 Local Development](https://docs.base44.com/developers/backend/overview/local-dev/local-development-overview)
- [Base44 GitHub Integration](https://docs.base44.com/developers/app-code/local-development/github)
- [Stripe Checkout](https://docs.stripe.com/payments/checkout)
- [Stripe Testing](https://docs.stripe.com/testing)
- [Recharts](https://recharts.org/)

---

<div align="center">

### DULS.GYM

**Built for Your Next Level**

*Train smarter. Manage better.*

[⬆ Kembali ke atas](#)

</div>
