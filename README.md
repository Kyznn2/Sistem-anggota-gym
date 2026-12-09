# 🏋️ DULS.GYM

### *Built for Your Next Level*
### [🌐 Website DULS.GYM](https://dulsgym.base44.app)
### [🎨 UI Kit & Desain Aplikasi](src/assets/figma/dulsgym-ui-kit.svg)

Aplikasi manajemen gym berbasis web yang memadukan pengelolaan anggota, paket membership, transaksi pembayaran, pencatatan kunjungan, dan laporan pendapatan dalam satu platform.
Dibangun dengan frontend **React** dan backend **Base44**, serta integrasi **Stripe Checkout** untuk mendukung pembelian paket secara online dalam mode pengujian.

<p>
  <img alt="Base44" src="https://img.shields.io/badge/Backend-Base44-BFF04C?style=for-the-badge&logoColor=black">
  <img alt="React" src="https://img.shields.io/badge/Frontend-React-18181B?style=for-the-badge&logo=react&logoColor=61DAFB">
  <img alt="Vite" src="https://img.shields.io/badge/-Vite-18181B?style=for-the-badge&logo=vite&logoColor=646CFF">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/-Tailwind_CSS-18181B?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4">
  <img alt="Stripe" src="https://img.shields.io/badge/-Stripe-18181B?style=for-the-badge&logo=stripe&logoColor=635BFF">
</p>
<p>
  <img alt="Platform" src="https://img.shields.io/badge/platform-web-4ade80?style=flat-square">
  <img alt="Membership" src="https://img.shields.io/badge/membership-visit_based-4ade80?style=flat-square">
  <img alt="Payment" src="https://img.shields.io/badge/payment-test_mode-38bdf8?style=flat-square">
  <img alt="Made with love" src="https://img.shields.io/badge/made%20with-%E2%9D%A4%EF%B8%8F-f87171?style=flat-square">
</p>

---
## 🌟 Tentang DULS.GYM

**DULS.GYM** membantu administrator menjalankan operasional gym dan memberikan anggota akses mandiri ke informasi membership. Sistem menggunakan kuota kunjungan, bukan masa berlaku bulanan: setiap check-in mengurangi satu kuota, dan pembelian paket berikutnya menambah kuota yang tersisa.

### Konsep DULS.GYM

| Aspek | Makna |
|-------|-------|
| **Membership** | Paket dengan jumlah kunjungan yang dapat digunakan anggota |
| **Management** | Pengelolaan anggota, paket, dan transaksi dari dashboard admin |
| **Payment** | Pembayaran di gym atau melalui Stripe Checkout |
| **Visit** | Pencatatan check-in dan pemantauan kuota |
| **Analytics** | Ringkasan pendapatan, transaksi, dan performa paket |

> **Built for Your Next Level.**

### Kenapa DULS.GYM?

- ⚡ **Praktis** — operasional gym dikelola dari satu dashboard.
- 🎟️ **Fleksibel** — membership berdasarkan kuota kunjungan, tanpa batas waktu pada implementasi saat ini.
- 💳 **Pilihan pembayaran** — transaksi di gym atau online melalui kartu dalam mode uji.
- 🔄 **Kuota kumulatif** — pembayaran yang terverifikasi menambah sisa kunjungan anggota.
- 🔐 **Akses sesuai peran** — fitur dan data dibatasi berdasarkan akun admin atau anggota.
- 📱 **Responsif** — dashboard dengan tampilan gelap dan aksen lime.

---
## ✨ Fitur Lengkap

### 🔐 Autentikasi
- **Login** dengan email dan kata sandi atau Google OAuth.
- **Registrasi** anggota menggunakan verifikasi email (OTP).
- **Forgot & reset password** untuk pemulihan akun.
- **Protected routes** untuk halaman yang memerlukan sesi login.
- **Role-based navigation** — tampilan berdasarkan hak akses akun.
- **Logout** untuk mengakhiri sesi pengguna.

### 👑 Admin Panel
- **Dashboard statistik** — total anggota, membership aktif, pendapatan, dan pembayaran pending.
- **Check-in hari ini** — ringkasan aktivitas kunjungan anggota.
- **Grafik pendapatan** berdasarkan bulan.
- **Transaksi terbaru** dengan informasi nominal serta status pembayaran.
- **Akses cepat** menuju menu anggota, paket, dan pembayaran.

### 👥 Manajemen Anggota
- **Undangan anggota** melalui email.
- **Edit profil anggota** — nama dan nomor telepon.
- **Pencarian & filter** berdasarkan nama, email, dan status.
- **Pagination** untuk daftar anggota.
- **Aktifkan / tangguhkan** membership sesuai kondisi kuota.
- **Soft delete** anggota tanpa langsung menghapus riwayat transaksi.

### 📦 Paket Membership
- **CRUD paket** — tambah, ubah, dan hapus paket.
- **Pengaturan paket** — harga, deskripsi, fasilitas, dan jumlah kunjungan.
- **Status paket** — aktif atau tidak aktif, serta penanda paket populer.
- **Katalog paket** dan halaman detail untuk anggota.
- **Validasi input** — harga minimal Rp10.000 dan jumlah kunjungan minimal satu.

### 💳 Pembayaran
- **Bayar di gym** — pesanan dibuat dan menunggu konfirmasi admin.
- **Stripe Checkout** — pembayaran online menggunakan kartu dalam mode uji.
- **Pembayaran oleh admin** — membuat transaksi untuk anggota.
- **Approve & reject** — pengelolaan transaksi di tempat.
- **Verifikasi Stripe** — pemeriksaan sesi pembayaran dan webhook di backend.
- **Riwayat transaksi** dengan filter status dan metode pembayaran.
- **Penambahan kuota** setelah transaksi berhasil diverifikasi.

### 🏃 Membership & Check-in
- **Sisa kuota** dan jumlah kunjungan yang telah digunakan.
- **Check-in oleh admin** untuk anggota dengan membership aktif dan kuota tersedia.
- **Pengurangan kuota** satu kali per kunjungan.
- **Status otomatis** menjadi tidak aktif ketika kuota habis.
- **Perpanjangan paket** menambahkan kuota baru tanpa menghapus sisa sebelumnya.
- **Riwayat kunjungan** dicatat pada entitas `GymVisit`.

### 🙋 Dashboard Anggota
- **Membership pribadi** — status dan jumlah kunjungan.
- **Ringkasan pembayaran** — transaksi lunas dan pending milik sendiri.
- **Katalog dan pembelian paket** secara mandiri.
- **Grafik pembayaran** dan daftar transaksi pribadi.
- **Akses perpanjangan** untuk membeli kuota tambahan.

### 📊 Laporan & Statistik
- **Pendapatan** dari pembayaran yang telah terverifikasi.
- **Filter periode** berdasarkan rentang tanggal (UTC).
- **Grafik bulanan** untuk memantau pendapatan.
- **Performa paket** — jumlah terjual, kuota terjual, dan pendapatan.
- **Ringkasan aktivitas** pembayaran dan kunjungan gym.

### 🎨 Design Export & UX
- **Dark dashboard** dengan aksen lime dan tipografi Inter.
- **Navigasi responsif** untuk desktop dan perangkat seluler.
- **Dialog, loading state, dan notifikasi** sebagai umpan balik antarmuka.
- **UI kit SVG** berisi 12 rancangan layar dan design system.
- **Design tokens JSON** untuk warna, tipografi, radius, dan spasi.
- **Design Export** melalui halaman admin `/design-export` (aset ZIP internal perlu dilengkapi).

---
## 🛠️ Tech Stack

DULS.GYM menggunakan komponen React untuk antarmuka dan layanan terkelola Base44 untuk autentikasi, data, serta fungsi backend. Pembayaran online menggunakan Stripe.

### Backend
| Teknologi | Fungsi |
|-----------|--------|
| **Base44** | Backend terkelola, autentikasi, dan hosting |
| **Base44 Entities** | Penyimpanan data dan Row-Level Security |
| **TypeScript** | Logika bisnis pada fungsi backend |
| **Deno** | Runtime backend lokal dan fungsi serverless |
| **Stripe SDK** | Checkout, verifikasi transaksi, dan webhook |
| **JSONC** | Definisi entitas dan konfigurasi aplikasi |

### Frontend
| Teknologi | Fungsi |
|-----------|--------|
| **React 18** | Komponen antarmuka dan SPA |
| **JavaScript / JSX** | Logika dan tampilan frontend |
| **Vite 8** | Development server dan build |
| **Tailwind CSS 3** | Styling dan layout responsif |
| **React Router DOM 6** | Routing halaman |
| **TanStack React Query 5** | Query, cache, dan sinkronisasi data |
| **Radix UI** | Komponen UI interaktif |
| **Recharts 2** | Grafik pembayaran dan pendapatan |
| **Lucide React** | Ikon aplikasi |
| **Inter** | Tipografi |

### Arsitektur
```
┌───────────────────┐       ┌─────────────────────┐
│ Browser           │ HTTPS │ Base44 Backend      │
│ React + Vite      │◄─────►│ Auth + Functions    │
│ Tailwind CSS      │  SDK  │ TypeScript / Deno   │
└───────────────────┘       └───────┬──────┬──────┘
                                    │      │
                                    ▼      ▼
                         ┌──────────────┐ ┌──────────────┐
                         │ Base44       │ │ Stripe       │
                         │ Entities     │ │ Checkout     │
                         │ Database     │ │ & Webhook    │
                         └──────────────┘ └──────────────┘
```
- **Frontend** mengakses data dan fungsi melalui Base44 SDK.
- **Backend** menangani validasi transaksi, check-in, dan penambahan kuota.
- **Database** menggunakan entitas Base44; tidak membutuhkan instalasi MySQL terpisah.
- **Stripe** mengirim event pembayaran ke fungsi webhook untuk verifikasi.

Dokumentasi arsitektur: [Deployment Diagram](docs/deployment-diagram.md).

---
## 🚀 Cara Menggunakan

### Untuk Anggota
1. **Registrasi** atau login ke aplikasi.
2. **Pilih paket** dari katalog membership.
3. **Pilih metode pembayaran** — di gym atau online (uji coba).
4. **Selesaikan pembayaran** dan tunggu status terverifikasi.
5. **Pantau membership** untuk mengetahui sisa kuota dan riwayat transaksi.
6. **Kunjungi gym** dan minta admin melakukan check-in.

### Untuk Administrator
1. Login dengan akun yang memiliki role `admin`.
2. Tambahkan paket melalui menu **Paket membership**.
3. Kelola data anggota melalui menu **Data anggota**.
4. Tinjau dan konfirmasi transaksi melalui menu **Pembayaran**.
5. Catat check-in anggota yang memenuhi syarat.
6. Pantau aktivitas melalui **Laporan**.

### Untuk Developer
Gunakan petunjuk di bawah untuk menjalankan proyek pada komputer lokal.

---
## 📋 Persyaratan Sistem

- **Node.js** 20.19+ (seri 20) atau 22.12+ (seri 22 dan versi kompatibel lebih baru) — [Download](https://nodejs.org/)
- **npm** dan **Git** — [Git](https://git-scm.com/)
- **Deno** — [Download](https://docs.deno.com/runtime/getting_started/installation/)
- **Base44 CLI** dan akun dengan akses ke aplikasi.
- **Browser** modern (Chrome, Edge, Firefox, Safari).
- **Stripe test account** jika ingin mencoba checkout online.

---
## ⚙️ Instalasi Cepat

```bash
# 1. Clone repository (ganti URL dengan repository sendiri)
git clone https://github.com/USERNAME/dulsgym-website.git
cd dulsgym-website

# 2. Install dependencies dan Base44 CLI
npm install
npm install -g base44@latest

# 3. Hubungkan aplikasi Base44
base44 login
base44 link

# 4. Lengkapi aset ZIP internal (lihat catatan di bawah)

# 5. Jalankan backend dan frontend
base44 dev
```

Buka URL yang ditampilkan CLI, biasanya `http://localhost:5173`.

> ⚠️ Arsip sumber belum menyertakan `src/assets/export/dulsgym-website.zip` yang diimpor oleh `ExportFiles.jsx`. Lengkapi dengan arsip source yang telah dibersihkan dari secret/data pribadi, atau sesuaikan fitur ekspor sebelum menjalankan aplikasi.

**Catatan konfigurasi:**
- `base44 link` diperlukan untuk setiap clone baru. Aplikasi perlu sudah dipublikasikan minimal sekali agar konfigurasi frontend dapat dimuat.
- Gunakan `base44 dev`, bukan hanya `npm run dev`, karena Vite saja tidak menjalankan backend.
- Data development lokal disimpan di memori dan hilang ketika backend dimulai ulang.
- Tidak ada akun admin default dalam arsip. Atur role admin melalui Base44.
- `base44 dev --remote` mengakses backend hosted; perubahan dapat memengaruhi data produksi.
- Publikasikan melalui Base44 dashboard setelah perubahan Git tersinkronisasi.

### Konfigurasi Stripe
Atur `STRIPE_SECRET_KEY` dan `STRIPE_WEBHOOK_SECRET` melalui pengaturan secret backend. Gunakan mode uji. Dokumentasi proyek mencantumkan webhook di `https://dulsgym.base44.app/functions/stripeWebhook`; sesuaikan dengan domain aplikasi sendiri. Checkout pada kode saat ini membatasi origin ke HTTPS Base44, sehingga pengujian alur penuh perlu memakai hosted app atau preview yang sesuai.

---
## 📁 Struktur Proyek
```
dulsgym-website/
├── base44/                      # Backend dan konfigurasi
│   ├── config.jsonc             # Build dan serving
│   ├── entities/                # Definisi database
│   │   ├── User.jsonc           # Akun dan role
│   │   ├── GymMember.jsonc      # Anggota dan kuota
│   │   ├── GymPackage.jsonc     # Paket membership
│   │   ├── GymPayment.jsonc     # Transaksi pembayaran
│   │   └── GymVisit.jsonc       # Catatan check-in
│   ├── functions/              # Fungsi serverless
│   │   ├── gymAction/           # Operasi gym
│   │   ├── stripeCheckout/      # Pembuatan sesi pembayaran
│   │   ├── stripeWebhook/       # Callback pembayaran
│   │   └── verifyStripe/        # Verifikasi sesi Stripe
│   └── shared/                 # Logika bisnis bersama
│       ├── gym.ts
│       └── stripe.ts
│
├── src/                        # Frontend React
│   ├── api/                    # Base44 SDK client
│   ├── assets/figma/           # UI kit dan design tokens
│   ├── components/            # Komponen reusable
│   │   ├── gym/                # Komponen dashboard dan gym
│   │   ├── design/             # Preview serta ekspor desain
│   │   └── ui/                 # Tombol, dialog, form, dll.
│   ├── hooks/                  # React hooks
│   ├── lib/                    # Auth dan query client
│   ├── pages/                  # Halaman aplikasi
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Packages.jsx
│   │   ├── PackageDetail.jsx
│   │   ├── Members.jsx
│   │   ├── Membership.jsx
│   │   ├── Payments.jsx
│   │   ├── PaymentHistory.jsx
│   │   ├── Reports.jsx
│   │   ├── DesignExport.jsx
│   │   └── ...
│   ├── App.jsx                 # Routing
│   ├── index.css               # Styling global
│   └── main.jsx                # Entry point React
│
├── docs/                       # Deployment diagram
├── scripts/                    # Generator aset Figma
├── index.html                  # HTML entry point
├── package.json                # Dependencies dan scripts
├── package-lock.json
├── tailwind.config.js          # Konfigurasi tema
├── vite.config.js              # Konfigurasi Vite
└── README.md                   # Dokumentasi proyek
```

---
## 🔌 API Overview

Operasi backend menggunakan `base44.functions.invoke()` dan akses data melalui `base44.entities`. Proyek ini tidak menyediakan server REST mandiri dengan prefix `/api`.

### Fungsi Utama
| Fungsi | Kegunaan |
|--------|----------|
| `gymAction` | Operasi membership, anggota, pembayaran, dan check-in |
| `stripeCheckout` | Membuat sesi Stripe Checkout |
| `verifyStripe` | Memeriksa status sesi pembayaran |
| `stripeWebhook` | Memproses event Stripe yang telah diverifikasi |

### Contoh Action
| Action | Parameter tambahan | Akses |
|--------|--------------------|-------|
| `ensureMember` | — | Pengguna login |
| `requestCash` | `package_id` | Pengguna login |
| `invite` | `email`, `name` | Admin |
| `cashForMember` | `member_id`, `package_id` | Admin |
| `approve` / `reject` | `id` (pembayaran) | Admin |
| `editMember` | `id`, `name`, `phone` | Admin |
| `deleteMember` / `toggleMember` | `id` (anggota) | Admin |
| `checkin` | `id` (anggota) | Admin |

```javascript
import { base44 } from '@/api/base44Client';

await base44.functions.invoke('gymAction', {
  action: 'requestCash',
  package_id: 'PACKAGE_ID'
});
```

---
## 🧭 Navigasi & Hak Akses

| Halaman | Route | Akses utama |
|---------|-------|-------------|
| Login | `/login` | Publik |
| Registrasi | `/register` | Publik |
| Pemulihan akun | `/forgot-password`, `/reset-password` | Publik |
| Dashboard | `/` | Admin / Anggota |
| Paket | `/paket`, `/paket/:id` | Admin / Anggota |
| Membership | `/membership` | Admin / Anggota |
| Riwayat | `/riwayat` | Pengguna login |
| Data anggota | `/admin/anggota` | Admin |
| Pembayaran | `/admin/pembayaran` | Admin |
| Laporan | `/admin/laporan` | Admin |
| Design export | `/design-export` | Admin |

---
## 🔒 Keamanan

Mekanisme yang diimplementasikan pada source code:
- ✅ **Base44 Auth** — pemeriksaan sesi dan autentikasi akun.
- ✅ **Role-based access** — operasi administratif memeriksa role admin di backend.
- ✅ **Row-Level Security** — pembatasan akses entitas berdasarkan pemilik data dan peran akun.
- ✅ **Server-side validation** — pemeriksaan harga, kuota, dan metadata transaksi.
- ✅ **Webhook signature** — verifikasi callback Stripe.
- ✅ **Idempotency** — mekanisme pembaruan bersyarat dan pencatatan pembayaran untuk mencegah penambahan kuota berulang.
- ✅ **Secret management** — kunci pembayaran dibaca di backend, bukan dari frontend.

Jangan memasukkan token, secret Stripe, file `.env`, atau informasi pribadi anggota ke Git. Mekanisme di atas belum merupakan hasil audit atau pengujian keamanan produksi.

---
## 🎨 Tema & Kustomisasi

DULS.GYM memakai tema gelap bergaya fitness dashboard. Warna dan komponen dapat disesuaikan oleh developer melalui `src/index.css`, `tailwind.config.js`, dan design tokens.

| Elemen | Warna |
|--------|-------|
| **Background** | `#0F1114` |
| **Card** | `#191B1F` |
| **Primary (Lime)** | `#BFF04C` |
| **Foreground** | `#F3F5F6` |
| **Muted** | `#979CA5` |
| **Border** | `#2B2F35` |

Aset desain tersedia untuk pengembangan UI:
- [UI Kit SVG](src/assets/figma/dulsgym-ui-kit.svg)
- [Design Tokens JSON](src/assets/figma/dulsgym-tokens.json)

Jalankan `node scripts/export-figma.mjs` untuk menghasilkan ulang aset desain.

---
## 🤝 Kontribusi

Pengembangan dapat dilakukan melalui branch terpisah agar perubahan mudah ditinjau.

1. Fork atau clone repository sesuai izin akses.
2. Buat branch: `git checkout -b fitur-baru`
3. Simpan perubahan: `git add .` lalu `git commit -m "Tambah fitur"`
4. Kirim branch: `git push origin fitur-baru`
5. Ajukan Pull Request untuk ditinjau.

### Panduan
- Pertahankan konsistensi komponen, styling, dan aturan bisnis.
- Periksa perubahan dengan `npm run lint` dan `npm run build`.
- Uji alur pengguna serta admin sebelum menggabungkan perubahan.
- Perbarui dokumentasi jika fitur atau konfigurasi berubah.

---
## 📄 Lisensi

File lisensi khusus proyek belum tersedia pada source code yang diberikan. Hak penggunaan dan distribusi mengikuti izin pemilik proyek serta lisensi masing-masing dependensi.

---
## 🙏 Kredit

Teknologi dan pustaka yang mendukung pengembangan DULS.GYM:
- [**React**](https://react.dev/) — antarmuka aplikasi.
- [**Vite**](https://vite.dev/) — build tooling.
- [**Tailwind CSS**](https://tailwindcss.com/) — styling.
- [**Base44**](https://base44.com/) — backend dan autentikasi.
- [**Stripe**](https://stripe.com/) — integrasi pembayaran.
- [**TanStack Query**](https://tanstack.com/query/) — pengelolaan server state.
- [**Recharts**](https://recharts.org/) — grafik.
- [**Lucide**](https://lucide.dev/) — ikon.

---
## 📞 Kontak

- **Developer**: Tim DULS.GYM
- **Website**: [dulsgym.base44.app](https://dulsgym.base44.app)
<!-- Tambahkan nama anggota kelompok dan kontak jika tersedia. -->

---

<div align="center">

# 🏋️ DULS.GYM
**Built for Your Next Level**

### ⭐ Dukung pengembangan proyek ini dengan memberikan bintang di GitHub!

**Dikembangkan dengan ❤️ menggunakan React dan Base44**

</div>
