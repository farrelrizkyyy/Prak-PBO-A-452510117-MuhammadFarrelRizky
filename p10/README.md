# **LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK**

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| *Nama* | Muhammad Farrel Rizky |
| *NPM* | 4525210117 |
| *Kelas* | Prak. PBO A Room AI |
| *Mata Kuliah* | Pemrograman Berbasis Objek (PBO) |
| *Pertemuan* | Praktikum 10 — Exception Handling dan Pemrograman Defensif |
| *Tanggal* | 05/11/2026 |

---

## 1. Implementasi Java

### 1.1. Kelas Exception Domain

*Penjelasan Kode:*
> `PerpustakaanException` menjadi induk seluruh exception domain perpustakaan dan diturunkan dari `RuntimeException`. Exception khusus menyimpan data penyebab kegagalan, seperti ISBN, ID anggota, judul buku, atau batas pinjam.

*Bukti Eksekusi (Screenshot):*
- *Induk exception:* ![PerpustakaanException.java](images/perpustakaan-exception-java.png)
- *Anggota tidak ditemukan:* ![AnggotaTidakDitemukanException.java](images/anggota-exception-java.png)
- *Buku tidak ditemukan:* ![BukuTidakDitemukanException.java](images/buku-tidak-ditemukan-java.png)
- *Buku sedang dipinjam:* ![BukuSedangDipinjamException.java](images/buku-dipinjam-java.png)
- *Batas pinjam:* ![BatasPinjamTerlampauiException.java](images/batas-pinjam-java.png)

Exception khusus yang digunakan pada proyek antara lain:

- `AnggotaTidakDitemukanException`
- `BatasPinjamTerlampauiException`
- `BukuSedangDipinjamException`
- `BukuTidakDitemukanException`

### 1.2. File: LibraryService.java

*Penjelasan Kode:*
> `LibraryService` menyimpan stok buku, judul, dan jumlah pinjaman anggota. Method `pinjam()` memvalidasi anggota, ISBN, stok, dan batas pinjam secara berurutan menggunakan guard clause lalu melempar exception domain yang sesuai.

*Bukti Eksekusi (Screenshot):*
- *Setelah refaktor:* ![LibraryService.java](images/library-service-java.png)
- *Versi pembanding:* ![LibraryServiceKotor.java](images/library-service-kotor-java.png)

### 1.3. File: PerpustakaanService.java

*Penjelasan Kode:*
> `PerpustakaanService` menjadi lapisan penghubung input pengguna dengan `LibraryService`, termasuk validasi input dan penanganan exception domain maupun error sistem.

*Bukti Eksekusi (Screenshot):*
- ![PerpustakaanService.java](images/perpustakaan-service-java.png)

### 1.4. File: Main.java

*Penjelasan Kode:*
> `Main.java` menyediakan menu interaktif perpustakaan, meneruskan aksi ke service, dan menutup alur aplikasi.

*Bukti Eksekusi (Screenshot):*
- ![Main.java](images/main-java.png)

### Output

*Menjalankan proyek Java:*

```bash
cd p10/java
mvn clean compile
mvn exec:java
```

![Output Program Java](images/output-java.png)

---

## 2. Implementasi PHP

### 2.1. Exception PHP

*Penjelasan Kode:*
> `PerpustakaanException` menjadi induk semua exception domain PHP. Exception turunan menyimpan data penyebab kesalahan dan ditangkap melalui satu kelas induk pada proses peminjaman.

*Bukti Eksekusi (Screenshot):*
- *Induk exception:* ![PerpustakaanException.php](images/perpustakaan-exception-php.png)
- *Anggota tidak ditemukan:* ![AnggotaTidakDitemukanException.php](images/anggota-exception-php.png)
- *Buku tidak ditemukan:* ![BukuTidakDitemukanException.php](images/buku-tidak-ditemukan-php.png)
- *Buku sedang dipinjam:* ![BukuSedangDipinjamException.php](images/buku-dipinjam-php.png)
- *Batas pinjam:* ![BatasPinjamTerlampauiException.php](images/batas-pinjam-php.png)

### 2.2. File: LibraryService.php

*Penjelasan Kode:*
> `LibraryService.php` menyimpan stok, judul, dan jumlah peminjaman dalam array. Method `pinjam()` memakai guard clause untuk memeriksa anggota, buku, stok, dan batas peminjaman sebelum mengubah data.

*Bukti Eksekusi (Screenshot):*
- *Setelah refaktor:* ![LibraryService.php](images/library-service-php.png)
- *Versi pembanding:* ![LibraryServiceKotor.php](images/library-service-kotor-php.png)

### 2.3. File: PerpustakaanService.php dan main.php

*Penjelasan Kode:*
> `PerpustakaanService.php` berisi fungsi pendukung perpustakaan. `main.php` menjalankan skenario peminjaman di dalam `try-catch`, menampilkan status berhasil/gagal, dan mengekspor laporan buku melalui `try-catch-finally`.

*Bukti Eksekusi (Screenshot):*
- *PerpustakaanService.php:* ![PerpustakaanService.php](images/perpustakaan-service-php.png)
- *main.php:* ![main.php](images/main-php.png)

### Output

*Menjalankan proyek PHP:*

```bash
cd p10/php
composer install
php main.php
```

![Output Program PHP](images/output-php.png)

Laporan hasil eksekusi ditulis ke [laporan_buku.txt](php/laporan_buku.txt).

---

## 3. Analisis dan Perbandingan

Java dan PHP menggunakan pola yang sama: exception domain dibuat khusus untuk kegagalan aturan bisnis, ditangkap pada lapisan pemanggil, dan membawa informasi penyebab kesalahan. Pada Java, exception adalah `RuntimeException` (unchecked) untuk permintaan domain yang tidak sah. Pada PHP, exception ditangkap sebagai `PerpustakaanException` dan data detail tetap dapat diambil dari objek exception.

Guard clause membuat validasi lebih mudah dibaca dibanding percabangan bersarang. Versi kotor dipertahankan sebagai pembanding untuk menunjukkan perbedaan keterbacaan dan kemampuan pemanggil mengenali penyebab kegagalan.

Pada PHP, `try-catch-finally` pada proses penulisan laporan memastikan file ditutup meskipun terjadi error. Pada Java, penanganan resource dapat menggunakan try-with-resources pada proses ekspor.

---

## 4. Kesimpulan

Praktikum Pertemuan 10 membuktikan bahwa exception handling dan pemrograman defensif membuat kegagalan aturan bisnis lebih jelas daripada hanya mengembalikan `true/false`. Exception khusus yang diturunkan dari induk bersama memungkinkan penanganan terstruktur, sedangkan guard clause menjaga alur utama tetap ringkas dan mudah dirawat. Konsep tersebut diterapkan pada Java maupun PHP dengan sintaks dan mekanisme penanganan yang berbeda.
