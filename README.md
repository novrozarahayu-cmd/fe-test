# 📦 Frontend Interview Task — Product CRUD App

## Deskripsi Proyek

Buatlah sebuah aplikasi web sederhana untuk mengelola data **produk** menggunakan **FakeStoreAPI** sebagai backend open source. Aplikasi ini harus mendukung operasi **CRUD** (Create, Read, Update, Delete) lengkap dengan validasi form yang proper.

API yang digunakan: **https://fakestoreapi.com**

---

## Tech Stack

Berikut adalah teknologi yang **wajib** digunakan dalam proyek ini:

| Teknologi | Kegunaan |
|-----------|----------|
| React + TypeScript | Framework utama |
| Vite | Build tool |
| React Router DOM v6 | Client-side routing |
| shadcn/ui | Komponen UI |
| Tailwind CSS | Styling |
| Axios | HTTP client untuk API request |
| React Hook Form | Manajemen state form |
| Zod | Validasi schema & TypeScript type inference |
| @hookform/resolvers | Integrasi Zod dengan React Hook Form |

---

## Struktur Folder

Struktur folder proyek **wajib** mengikuti susunan berikut:

```
project-root/
├── assets/                  # Gambar, icon, font (di luar src)
│   ├── images/
│   └── icons/
├── src/
│   ├── components/
│   │   ├── ui/              # Komponen dari shadcn/ui (jangan diubah)
│   │   ├── ProductCard.tsx  # Komponen buatan sendiri
│   │   ├── ProductForm.tsx  # Form tambah/edit produk
│   │   └── DeleteDialog.tsx # Dialog konfirmasi hapus
│   ├── pages/
│   │   ├── ProductListPage.tsx   # Halaman daftar produk
│   │   ├── ProductDetailPage.tsx # Halaman detail produk
│   │   ├── ProductCreatePage.tsx # Halaman tambah produk
│   │   └── ProductEditPage.tsx   # Halaman edit produk
│   ├── types/
│   │   └── product.ts       # TypeScript interfaces & Zod schemas
│   └── lib/
│       ├── axios.ts         # Konfigurasi Axios instance
│       └── api.ts           # Semua fungsi pemanggilan API
├── App.tsx                  # Konfigurasi routing
└── main.tsx                 # Entry point React
```

> ⚠️ **Penting:** Routing dikonfigurasi di `App.tsx`, bukan di `main.tsx`. File `main.tsx` hanya berisi render root React.

---

## Fitur yang Harus Dibuat

### 1. List Produk (Read All)
- Tampilkan semua produk dari endpoint `GET /products`
- Gunakan komponen `ProductCard` untuk setiap item produk
- Setiap card menampilkan: gambar, nama, harga, dan kategori produk
- Terdapat tombol **"Detail"**, **"Edit"**, dan **"Hapus"** pada setiap card
- Tampilkan **loading state** saat data sedang di-fetch
- Tampilkan pesan error yang informatif jika fetch gagal

### 2. Detail Produk (Read One)
- Halaman terpisah yang menampilkan detail lengkap satu produk
- Data dari endpoint `GET /products/:id`
- Tampilkan: gambar besar, nama, deskripsi lengkap, harga, kategori, dan rating
- Terdapat tombol kembali ke halaman list

### 3. Tambah Produk (Create)
- Form untuk membuat produk baru menggunakan `POST /products`
- **Wajib** menggunakan `React Hook Form` + `Zod` untuk validasi
- Field form: `title`, `price`, `description`, `category`, `image` (URL)
- Setelah berhasil submit, redirect ke halaman list

### 4. Edit Produk (Update)
- Form untuk mengedit produk yang sudah ada menggunakan `PUT /products/:id`
- Form harus **pre-filled** dengan data produk yang sedang diedit
- Gunakan skema Zod yang sama dengan form tambah (bisa di-reuse)
- Setelah berhasil update, redirect ke halaman detail produk

### 5. Hapus Produk (Delete)
- Panggil endpoint `DELETE /products/:id`
- Tampilkan **confirmation dialog** menggunakan komponen `AlertDialog` dari shadcn/ui sebelum menghapus
- Setelah berhasil hapus, kembali ke halaman list

---

## Spesifikasi Teknis

### Types (src/types/product.ts)

File ini **wajib** berisi:
1. **Zod schema** untuk validasi form
2. **TypeScript type** yang di-infer dari Zod schema menggunakan `z.infer<>`
3. Interface terpisah untuk response API jika diperlukan

Contoh struktur yang diharapkan:
```typescript
import { z } from 'zod';

// Zod schema untuk form
export const productSchema = z.object({
  // ... definisikan field dan validasinya di sini
});

// Type di-infer dari schema
export type ProductFormData = z.infer<typeof productSchema>;

// Interface untuk data dari API
export interface Product {
  // ...
}
```

### Axios Config (src/lib/axios.ts)

- Buat **Axios instance** dengan `baseURL` yang sudah di-set ke `https://fakestoreapi.com`
- Tambahkan `request interceptor` untuk logging (opsional, nilai tambah)
- Tambahkan `response interceptor` untuk menangani error secara global

### API Functions (src/lib/api.ts)

Semua pemanggilan API harus dikelompokkan dalam satu file:
- `getProducts()` — fetch semua produk
- `getProductById(id: number)` — fetch satu produk
- `createProduct(data: ProductFormData)` — buat produk baru
- `updateProduct(id: number, data: ProductFormData)` — update produk
- `deleteProduct(id: number)` — hapus produk

### Form Validasi (wajib)

Gunakan `React Hook Form` dengan resolver dari Zod. Validasi **minimal** yang harus ada:

| Field | Validasi |
|-------|----------|
| `title` | Required, minimal 3 karakter |
| `price` | Required, harus angka positif |
| `description` | Required, minimal 10 karakter |
| `category` | Required |
| `image` | Required, harus berupa URL yang valid |

Tampilkan **pesan error** di bawah setiap field yang tidak lolos validasi.

### Routing (App.tsx)

Routing dikonfigurasi menggunakan React Router DOM v6:

| Path | Komponen | Keterangan |
|------|----------|------------|
| `/` | `ProductListPage` | Redirect atau halaman utama |
| `/products` | `ProductListPage` | Daftar semua produk |
| `/products/:id` | `ProductDetailPage` | Detail satu produk |
| `/products/create` | `ProductCreatePage` | Form tambah produk |
| `/products/:id/edit` | `ProductEditPage` | Form edit produk |

---

## Nilai Tambah (Opsional)

Poin-poin berikut **tidak wajib** namun akan menjadi nilai tambah dalam penilaian:

- Implementasi **search/filter** produk berdasarkan nama atau kategori
- **Pagination** pada halaman list produk
- **Skeleton loading** sebagai pengganti spinner biasa
- **Toast notification** (gunakan `Sonner` atau `useToast` dari shadcn) untuk feedback aksi berhasil/gagal
- Tampilan yang **responsive** dan mobile-friendly
- Penanganan **404 page** untuk route yang tidak ditemukan
- Penggunaan **Zustand** sebagai state management untuk data server

---

## API Reference

Base URL: `https://fakestoreapi.com`

| Method | Endpoint | Keterangan |
|--------|----------|------------|
| GET | `/products` | Ambil semua produk |
| GET | `/products/:id` | Ambil satu produk |
| POST | `/products` | Buat produk baru |
| PUT | `/products/:id` | Update produk |
| DELETE | `/products/:id` | Hapus produk |

> 📝 **Catatan:** FakeStoreAPI adalah API dummy. Data yang di-POST/PUT/DELETE tidak benar-benar tersimpan di server, namun API akan mengembalikan response sukses. Ini adalah perilaku yang diharapkan.

Contoh response `GET /products/1`:
```json
{
  "id": 1,
  "title": "Fjallraven - Foldsack No. 1 Backpack",
  "price": 109.95,
  "description": "Your perfect pack for everyday use...",
  "category": "men's clothing",
  "image": "https://fakestoreapi.com/img/81fAn...",
  "rating": {
    "rate": 3.9,
    "count": 120
  }
}
```

---

## Cara Setup Proyek

```bash
# 1. Clone repository
git clone <url-repo>
cd <nama-folder>

# 2. Install dependencies
npm install

# 3. Install library yang belum ada seperti axios, zod, react hook form, shadcn, dll.

# 4. Jalankan development server
npm run dev
```

---

## Kriteria Penilaian

| Aspek | Bobot |
|-------|-------|
| Struktur folder sesuai spesifikasi | 15% |
| Implementasi CRUD lengkap | 30% |
| Penggunaan TypeScript & Zod schema | 15% |
| React Hook Form + validasi | 15% |
| Kualitas UI dengan shadcn/ui | 10% |
| Axios config & API layer terpisah | 10% |
| Nilai tambah (opsional) | 5% |

---

## Alur Pengumpulan

1. Clone repository ini
2. Buat branch baru dengan format: `nama-kamu/fe-technical-test`
```bash
   git checkout -b john-doe/fe-technical-test
```
3. Kerjakan semua task di branch tersebut
4. Setelah selesai, push branch kamu:
```bash
   git push origin john-doe/fe-technical-test
```
5. Buat **Pull Request** ke branch `main` dengan format:
   - **Title:** `[Nama Kamu] - Frontend Technical Test`
   - **Description:** Jelaskan singkat apa saja yang sudah dikerjakan, fitur opsional yang diimplementasi, dan kendala yang ditemui (jika ada)
6. Jangan merge PR sendiri, tunggu review dari tim

> ⚠️ **Penting:** Pengumpulan yang tidak melalui Pull Request tidak akan dinilai.

## Deadline & Pengumpulan

- Kerjakan pada repository GitHub yang sudah diberikan
- Push semua perubahan dengan memmbuat Pull Request`
- Pastikan aplikasi dapat dijalankan secara lokal tanpa error
- Sertakan file `README.md` di repo dengan instruksi cara menjalankan proyek

---

*Selamat mengerjakan! Jika ada pertanyaan teknis, silakan buka GitHub Issue pada repository ini.*
