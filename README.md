# Kantin Ceria

Aplikasi web statis untuk pemesanan menu kantin lewat WhatsApp (beserta halaman penjual di `#penjual`).

## Struktur File
- `index.html` — Halaman utama aplikasi (menu pembeli & halaman penjual `#penjual`)
- `vercel.json` — Konfigurasi hosting statis untuk Vercel

## Deploy ke Vercel
1. Push repository ini ke GitHub.
2. Buka [Vercel](https://vercel.com/new) dan import repository GitHub tersebut.
3. Pada pengaturan project:
   - **Framework Preset**: `Other`
   - **Build Command**: kosongkan (tidak perlu build)
   - **Output Directory**: `.` (root)
4. Klik **Deploy**.

Atau melalui CLI:
```bash
npx vercel --prod
```
