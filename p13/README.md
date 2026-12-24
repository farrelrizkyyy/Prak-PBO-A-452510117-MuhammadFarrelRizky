# LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK

## Identitas

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| **Nama** | Muhammad Farrel Rizky |
| **NPM** | 4525210117 |
| **Kelas** | Prak. PBO A Room AI |
| **Mata Kuliah** | Pemrograman Berbasis Objek (PBO) |
| **Pertemuan** | 13 — Laravel |

## 1. Panduan Instalasi

Proyek Laravel berada di:

```text
p13/after/PerpustakaanUnivPancasilaApp/
```

Persyaratan:

- PHP 8.3 atau lebih baru beserta ekstensi yang dibutuhkan Laravel
- Composer
- MySQL
- Node.js dan npm (opsional untuk aset frontend)

Masuk ke folder proyek melalui terminal:

```powershell
cd C:\Users\USER\Downloads\Prak-PBO-A-452510117-MuhammadFarrelRizky\p13\after\PerpustakaanUnivPancasilaApp
```

Instal dependency dan buat file environment:

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
```

Buat database MySQL, misalnya `perpustakaan_up`, lalu sesuaikan `.env`:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=perpustakaan_up
DB_USERNAME=root
DB_PASSWORD=
```

Jalankan migrasi dan seeder:

```powershell
php artisan migrate --seed
```

Catatan: pada pemeriksaan terakhir, folder `vendor/` belum tersedia di proyek
ini sehingga perintah Artisan dapat gagal dengan pesan `vendor/autoload.php`
tidak ditemukan. Jalankan `composer install` terlebih dahulu.

## 2. Panduan Running Laravel

Setelah instalasi dan konfigurasi database selesai:

```powershell
php artisan serve
```

Aplikasi dapat dibuka di:

- `http://127.0.0.1:8000`
- Endpoint API: `http://127.0.0.1:8000/api`

Pada Postman, gunakan header:

```http
Accept: application/json
```

Untuk route terlindungi, gunakan:

```text
Authorization: Bearer <token>
```

Token diperoleh dari `POST /api/login`.

## 3. Screenshot Source Route `api.php`

Source route API berada di
[routes/api.php](after/PerpustakaanUnivPancasilaApp/routes/api.php).

![Screenshot routes/api.php](images/api-routes.png)

Route yang tersedia:

| Method | Endpoint | Jenis |
|---|---|---|
| POST | `/api/login` | Publik |
| GET | `/api/books` | Publik |
| GET | `/api/books/{book}` | Publik |
| GET | `/api/user` | Terlindungi Sanctum |
| POST | `/api/logout` | Terlindungi Sanctum |
| POST | `/api/books` | Terlindungi Sanctum |
| PUT | `/api/books/{book}` | Terlindungi Sanctum |
| DELETE | `/api/books/{book}` | Terlindungi Sanctum |
| GET | `/api/borrowings` | Terlindungi Sanctum |
| POST | `/api/borrowings` | Terlindungi Sanctum |
| GET | `/api/borrowings/{borrowing}` | Terlindungi Sanctum |

## 4. Percobaan dan Hasil API per Route

Bagian ini memisahkan hasil yang telah dicatat dari hasil yang belum dapat
diverifikasi ulang pada pemeriksaan proyek saat ini.

### POST `/api/login`

Gunakan akun seeder, misalnya:

```json
{
  "email": "admin@univpancasila.ac.id",
  "password": "password123"
}
```

Hasil:

- Kredensial benar: **200 OK**, `success: true`, dan `data.access_token` tersedia.
- Kredensial salah: **401 Unauthorized**.
- Field tidak valid/kosong: **422 Unprocessable Content**.

![Percobaan POST /api/login](images/api-login.png)

### GET `/api/user`

- Tanpa bearer token: **401 Unauthenticated**.
- Dengan token valid: **200 OK** dan objek pengguna dikembalikan.

![Percobaan GET /api/user](images/api-user.png)

### POST `/api/logout`

- Dengan bearer token valid: **200 OK**, `success: true`, dan token aktif
  dihapus.

![Percobaan POST /api/logout](images/api-logout.png)

### GET `/api/books`

Hasil yang terdokumentasi: **200 OK**, `success: true`, dan `data` berisi daftar
buku.

![Percobaan GET /api/books](images/api-books-index.png)

### GET `/api/books?search=Laravel`

Hasil yang terdokumentasi: **200 OK** dan daftar difilter berdasarkan judul,
penulis, atau kode buku.

![Percobaan pencarian buku](images/api-books-search.png)

### GET `/api/books/{book}`

- ID valid, misalnya `/api/books/1`: **200 OK** beserta relasi `category` dan
  `publisher`.
- ID tidak tersedia: **404 Not Found**.

![Percobaan GET /api/books/{book}](images/api-books-show.png)

### POST `/api/books`

Memerlukan bearer token.

- Data valid: **201 Created** dan buku tersimpan.
- Data wajib tidak valid: **422 Unprocessable Content**.
- Tanpa token: **401 Unauthorized**.

![Percobaan POST /api/books](images/api-books-store.png)

### PUT `/api/books/{book}`

Memerlukan bearer token.

- ID dan data valid: **200 OK** dan data buku diperbarui.
- Data tidak valid: **422**; ID/tanda autentikasi yang tidak sesuai dapat
  menghasilkan **404** atau **401**.

![Percobaan PUT /api/books/{book}](images/api-books-update.png)

### DELETE `/api/books/{book}`

Memerlukan bearer token.

- Penghapusan berhasil: **200 OK** dan `success: true`.
- Tanpa token: **401**.

![Percobaan DELETE /api/books/{book}](images/api-books-delete.png)

### GET `/api/borrowings`

Memerlukan bearer token. Berdasarkan source dan dokumentasi sebelumnya,
respons berhasil seharusnya **200 OK** dengan `data` berupa daftar peminjaman.
Percobaan ini belum dinyatakan lulus pada pemeriksaan terakhir karena
dependency proyek belum tersedia.

![Percobaan GET /api/borrowings](images/api-borrowings-index.png)

### POST `/api/borrowings`

Memerlukan bearer token.

- Data valid dan stok mencukupi: **201 Created**.
- Validasi gagal atau stok tidak cukup: **422**.
- Tanpa token: **401**.

Percobaan pencatatan permanen belum dijalankan ulang pada pemeriksaan terakhir
karena dapat mengubah stok dan transaksi.

![Percobaan POST /api/borrowings](images/api-borrowings-store.png)

### GET `/api/borrowings/{borrowing}`

Memerlukan bearer token.

- ID valid: **200 OK** beserta detail peminjaman.
- ID tidak ditemukan: **404 Not Found**.
- Tanpa token: **401**.

Percobaan route ini belum dapat diverifikasi ulang pada pemeriksaan terakhir
karena dependency proyek belum tersedia.

![Percobaan GET /api/borrowings/{borrowing}](images/api-borrowings-show.png)

## 5. Ringkasan Route dan Status Percobaan

| Route | Percobaan yang terdokumentasi |
|---|---|
| `POST /api/login` | 200 kredensial benar; 401 kredensial salah; 422 field tidak valid |
| `GET /api/user` | 401 tanpa token; 200 dengan token |
| `POST /api/logout` | 200 dengan token valid |
| `GET /api/books` | 200 dan daftar buku |
| `GET /api/books?search=...` | 200 dan hasil pencarian |
| `GET /api/books/{book}` | 200 untuk ID ada; 404 untuk ID tidak ada |
| `POST /api/books` | 201 data valid; 422 data tidak valid; 401 tanpa token |
| `PUT /api/books/{book}` | 200 data valid; 422/401/404 sesuai skenario |
| `DELETE /api/books/{book}` | 200 berhasil; 401 tanpa token |
| `GET /api/borrowings` | Belum diverifikasi ulang karena vendor/autoload belum tersedia |
| `POST /api/borrowings` | Belum dijalankan ulang karena mengubah data/ stok secara permanen |
| `GET /api/borrowings/{borrowing}` | Belum diverifikasi ulang karena vendor/autoload belum tersedia |

Status pada README ini jangan dicampur dengan gambar: gambar yang dibuat untuk
README merupakan ringkasan visual route/hasil yang menyertai dokumentasi.
Screenshot asli Postman terminal perlu diganti dengan tangkapan layar
respons aktual saat praktikum dijalankan ulang.
