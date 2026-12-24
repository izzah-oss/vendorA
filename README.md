# vendorA

Layanan API **Vendor A** berbasis Node.js & Express untuk menyediakan data produk legacy dari database Neon (terhubung dengan `vendor-b` dan `banyuwangi-integrator`).

## Live Deployment
- Production: https://vendor-a-puce.vercel.app

## Endpoints
- `GET /status` — Cek status layanan (`{ "ok": true, "service": "vendor-a-api" }`)
- `GET /products/legacy` — Mengambil daftar produk dari tabel `products_vendor_a` (diurutkan berdasarkan `kd_produk`, format string bawaan Vendor A)

## Struktur Project
- `index.js` — Entry point Express, middleware CORS/JSON, error handler, dan definisi route
- `db.js` — Konfigurasi koneksi database Neon
- `package.json` — Daftar dependensi dan script project

## Menjalankan Secara Lokal
```bash
npm install
npm start
```
