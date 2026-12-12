# Remedial PAW 2026: Kafe Kampus

Aplikasi full-stack manajemen menu & stok kafe untuk Remedial Praktikum Pengembangan Aplikasi Web (PAW).

| | |
|---|---|
| Nama | Adinda Dewi Ardhianti |
| NBI | 1462400169 |
| Backend | `remedial-api-kafe`: Express 5, TypeORM 1, PostgreSQL 16, JWT |
| Frontend | `remedial-web-kafe`: SvelteKit 3 (SPA, adapter-static), Svelte 5 Runes |

Tema tampilan: **gelas blirik**, yaitu enamel putih dengan pinggiran hijau khas warung kopi. Pinggiran kartu menu berubah merah saat stok habis, dan keterangan "Kosong" tampil seperti cap stempel kasir.

![Katalog menu](docs/screenshots/katalog.png)

## Struktur folder

```
remedial-paw-kafe/
├── remedial-api-kafe/   <-- Backend (port 4000)
└── remedial-web-kafe/   <-- Frontend (port 5173)
```

## Cara menjalankan

### 1. Database

```sql
-- psql -U postgres
CREATE DATABASE kafe_db;
```

Tabel `user` dan `menu` dibuat otomatis oleh TypeORM (`synchronize: true`).

### 2. Backend (Terminal 1)

```bash
cd remedial-api-kafe
copy .env.example .env      # Linux/Mac: cp .env.example .env, lalu isi DB_PASSWORD
npm install
npm run dev                 # http://localhost:4000
```

Daftarkan akun admin pertama:

```bash
curl -X POST http://localhost:4000/api/auth/register -H "Content-Type: application/json" -d "{\"email\":\"admin@kafe.com\",\"password\":\"rahasia123\"}"
```

### 3. Frontend (Terminal 2)

```bash
cd remedial-web-kafe
copy .env.example .env      # Linux/Mac: cp .env.example .env
npm install
npm run dev                 # http://localhost:5173
```

Build SPA statis:

```bash
npm run check
npm run build               # menghasilkan folder build/
npm run preview
```

## Endpoint API

| Method | Endpoint | Akses |
|---|---|---|
| GET | `/api/health` | Publik |
| POST | `/api/auth/register` | Publik |
| POST | `/api/auth/login` | Publik |
| GET | `/api/menu` | Publik |
| POST | `/api/menu` | Wajib token JWT |
| PUT | `/api/menu/:id` | Wajib token JWT |
| DELETE | `/api/menu/:id` | Wajib token JWT |

## Halaman frontend

| Route | Keterangan |
|---|---|
| `/` | Beranda |
| `/menu` | Katalog publik, filter nama & kategori (`$derived`), fallback 3 data cadangan saat API mati |
| `/login` | Login admin, token JWT disimpan di localStorage |
| `/admin/menu` | CRUD menu (diproteksi route guard), validasi error per field dari server |

![Dashboard admin](docs/screenshots/admin.png)
