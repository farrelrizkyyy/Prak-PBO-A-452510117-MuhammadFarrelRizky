# Lembar Penelusuran — Laravel 13

Nama / NIM: Muhammad Farrel Rizky / 4525210117  
Proyek yang ditelusuri: `p13/after/PerpustakaanUnivPancasilaApp/`

Isi kolom **Berkas** dan **Baris** berikut merujuk pada baris yang benar-benar
ada pada proyek yang ditelusuri. Konsep yang belum diimplementasikan ditulis
jelas sebagai “tidak ditemukan”, bukan dianggap sudah ada.

| Konsep OOP (pertemuan) | Wujudnya di Laravel | Berkas | Baris | Catatan Anda |
|---|---|---|---|---|
| Namespace & autoload (9) | PSR-4 `App\` dipetakan ke folder `app/` pada konfigurasi Composer | `composer.json` | 28-33 | Composer memetakan namespace `App\` ke folder `app/`, sehingga class dapat dimuat otomatis melalui autoload. |
| Pewarisan (4) | `class Book extends Model` | `app/Models/Book.php` | 10 | Model `Book` mewarisi Eloquent `Model`, termasuk perilaku ORM bawaan Eloquent. |
| Enkapsulasi (2) | `$fillable` pada model sebagai pembatas mass assignment | `app/Models/Book.php` | 14-27 | Daftar `$fillable` menentukan atribut yang boleh diisi massal, meskipun model ini tidak memiliki `$hidden`. |
| Polimorfisme (5) | override method framework `casts()` dan framework memanggilnya | `app/Models/Borrowing.php` | 24-30 | Method `casts()` pada model mengoverride perilaku bawaan framework untuk mengonversi atribut tanggal. |
| Trait (6) | `use HasFactory` pada model | `app/Models/Book.php` | 5, 12 | Trait `HasFactory` disisipkan ke `Book` untuk menyediakan fungsi factory/model testing bawaan Laravel. |
| Enum (6) | `enum StatusBuku: string` | Tidak ditemukan | — | Proyek saat ditelusuri tidak memiliki enum `StatusBuku` maupun enum PHP lain pada folder `app/`. |
| Relasi objek (7) | `belongsTo()` dan `hasMany()` | `app/Models/Book.php` | 29-41 | `Book` memiliki relasi dengan `Category`, `Publisher`, dan `BorrowingDetail`. |
| Abstraksi & interface (6) | Interface repository yang dimaksud lembar | `app/Repository/BukuRepositoryInterface.php` | File kosong (0 baris) | Berkas interface ada tetapi kosong, sehingga belum merepresentasikan repository abstraction yang dapat digunakan. |
| Exception (10) | Konfigurasi penanganan exception Laravel; bukan custom exception `render()` | `bootstrap/app.php` | 18-26 | Proyek mengatur agar request API merender exception sebagai JSON, tetapi custom exception beserta method `render()` spesifik tidak ditemukan. |
| Collections (11) | Hasil query Eloquent `get()` berupa Collection | `app/Http/Controllers/Api/BorrowingController.php` | 16-18 | `Borrowing::with(...)->latest()->get()` mengembalikan koleksi Eloquent yang kemudian dikirim sebagai respons. |
| Repository & SOLID (12) | Repository/Service yang dimaksud lembar | Tidak ditemukan | — | Repository interface kosong dan tidak ada implementasi repository atau PeminjamanService yang terhubung pada proyek ini. |
| Dependency Injection (13) | Constructor injection pada Controller | Tidak ditemukan | — | Controller yang ditelusuri tidak memiliki constructor injection; dependensi diterima melalui method/Request dan facade lain. |
| Binding interface → implementasi (13) | Binding pada Service Provider | `app/Providers/AppServiceProvider.php` | 12-15, 20-23 | Method `register()` dan `boot()` hanya berisi `//`, sehingga tidak ada binding interface ke implementasi. |

---

## Hasil uji yang terjadi

Perintah `php artisan test` dijalankan pada
`p13/after/PerpustakaanUnivPancasilaApp`, tetapi tidak dapat mulai karena
folder `vendor/` dan `vendor/autoload.php` belum tersedia. Pesan error yang
muncul adalah: **“Failed opening required .../vendor/autoload.php”** pada
`artisan` baris 10. Karena itu, suite test Laravel tidak menghasilkan jumlah
test lulus/gagal pada uji ini.

## Pertanyaan lanjutan

**1. Apa yang diwarisi `Buku` dari `Model`?** Sebutkan minimal empat method
yang tersedia tanpa Anda tulis sendiri.

Pada proyek aktual model bernama `Book`, bukan `Buku`. Dari Eloquent `Model`,
model mewarisi antara lain `save()`, `create()`, `find()`/`findOrFail()`,
`update()`, `delete()`, `where()`, serta relasi dan query builder lainnya.
Empat contoh yang cukup adalah `save()`, `create()`, `findOrFail()`, dan
`delete()`.

**2. Apa yang terjadi bila `$fillable` dikosongkan?** Coba, lalu tuliskan.

Percobaan ini tidak dapat dijalankan karena dependency Laravel/vendor belum
tersedia. Berdasarkan perilaku mass assignment Eloquent, atribut yang tidak
didaftarkan dalam `$fillable` tidak boleh masuk melalui mass assignment;
jika model dibuat/diisi dengan `create()` atau `fill()`, atribut tersebut
diabaikan (atau dapat menghasilkan exception mass-assignment tergantung
konfigurasi Laravel). Model tetap perlu diuji ulang setelah `vendor/` terpasang
agar hasil aktual tercatat dari aplikasi ini.

**3. Di mana objek `PeminjamanService` dibuat?** Cari — mungkin tidak ada di
mana pun yang Anda tulis. Jelaskan siapa yang membuatnya.

Objek `PeminjamanService` tidak ditemukan pada proyek. Karena itu, tidak ada
lokasi penciptaannya dan tidak ada service container yang membuatnya.
Pada controller yang ada, transaksi peminjaman ditangani langsung di
`BorrowingController::store()` pada baris 38-65.

**4. Bandingkan dengan kode Anda sendiri di sesi 12.** Sebutkan satu hal yang
bentuknya SAMA PERSIS.

Tidak ditemukan kesamaan yang dapat dinyatakan “sama persis” pada mekanisme
utama sesi 12: proyek `p13` ini belum memiliki repository/service dan factory
konkret yang terhubung, sedangkan interface repository juga kosong. Bentuk yang
masih dapat dibandingkan adalah pemisahan responsibilitas antar lapisan
Controller–Model–database, tetapi itu bukan implementasi yang sama persis.

Catatan: lembar ini sengaja membedakan konsep yang benar-benar ada dari konsep
yang hanya disebutkan pada instruksi/modul. Hal ini mencegah berkas yang kosong
atau belum diimplementasikan dilaporkan seolah-olah sudah ada.
