# TukarUSDT OTC

Platform trading USDT OTC (Over-The-Counter) yang modern dan aman. Memungkinkan pengguna untuk membeli dan menjual USDT secara peer-to-peer dengan proses cepat, kurs kompetitif, dan dukungan 24/7.

## Screenshots
![Hero Section](screenshots/landing.png)

---

## Fitur Utama

- **Transaksi Cepat** — Proses pembayaran yang cepat dan efisien
- **Multiple Bank** — Dukungan berbagai mitra perbankan
- **Likuiditas Terbaik** — Volume trading yang stabil dan handal
- **Kurs Kompetitif** — Nilai tukar terbaik di pasaran
- **Layanan Eksklusif** — Keuntungan khusus untuk member VIP
- **Support 24/7** — Tim siap membantu kapan saja
- **Multi Bahasa** — Mendukung Bahasa Indonesia dan English

## Tech Stack

| Kategori | Teknologi |
|---|---|
| Framework | React 18 + TypeScript |
| Styling | Tailwind CSS + Flowbite |
| State | Redux Toolkit + Redux Persist |
| Routing | React Router DOM v6 |
| Form | Formik + Yup |
| i18n | i18next (EN & ID) |
| Animation | AOS (Animate On Scroll) |
| HTTP | Axios + SWR |
| Auth | Keycloak |
| Export | jsPDF, XLSX, HTML2Canvas |

## Instalasi & Menjalankan Lokal

```bash
# Clone repository
git clone https://github.com/hanjarraes/tukarusd.git
cd tukarusd

# Install dependencies
npm install

# Jalankan development server
npm start
```

Buka [http://localhost:3000](http://localhost:3000) di browser.

## Scripts

| Command | Keterangan |
|---|---|
| `npm start` | Jalankan development server |
| `npm run build` | Build untuk production |
| `npm test` | Jalankan test |
| `npm run deploy` | Deploy ke GitHub Pages |

## Deploy ke GitHub Pages

Project ini sudah dikonfigurasi untuk deploy ke GitHub Pages.

```bash
# Install gh-pages (hanya sekali)
npm install --save-dev gh-pages

# Deploy
npm run deploy
```

Setelah deploy, aplikasi akan tersedia di:
**https://hanjarraes.github.io/tukarusd**

> Pastikan GitHub Pages sudah diaktifkan di repository settings dengan source branch `gh-pages`.

## Struktur Project

```
src/
├── assets/          # Gambar dan aset statis
├── config/          # Konfigurasi i18n dan Redux
├── common/          # Interface, service, slice bersama
├── component/       # Komponen reusable (toast, dll)
├── layout/          # Header, Footer, Content wrapper
├── pages/           # Halaman utama
├── section/         # Section landing page
│   ├── feature/     # Section fitur
│   ├── invite/      # Section cara bergabung
│   ├── review/      # Section testimonial
│   ├── faq/         # Section FAQ
│   └── customer/    # Section logo customer
├── store/           # Redux store
└── locales/         # File terjemahan (EN & ID)
```

## Lisensi

© 2024 TukarUSDT OTC. All rights reserved.
