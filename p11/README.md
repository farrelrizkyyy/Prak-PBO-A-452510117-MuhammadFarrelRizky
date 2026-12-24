# **LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK**

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| *Nama* | Muhammad Farrel Rizky |
| *NPM* | 4525210117 |
| *Kelas* | Prak. PBO A Room AI |
| *Mata Kuliah* | Pemrograman Berbasis Objek (PBO) |
| *Pertemuan* | Praktikum 11 — Collection, Generics, dan Operasi Fungsional |
| *Tanggal* | 12/11/2026 |

---

## 1. Implementasi Java

### 1.1. File: Repository.java

*Penjelasan Kode:*
> `Repository<T>` merupakan repository generik yang menyimpan data dalam `LinkedHashMap<String, T>`. Repository menyediakan pencarian dengan `Optional`, koleksi baca yang terlindungi, filter, map, serta pengelompokan berbasis Stream API.

*Bukti Eksekusi (Screenshot):*
- ![Repository.java](images/repository-java.png)

### 1.2. File: RepositoryTest.java

*Penjelasan Kode:*
> `RepositoryTest.java` menguji penyimpanan, pencarian, penghapusan, penggantian kunci, validasi item, proteksi koleksi, dan exception pada repository menggunakan JUnit 5.

*Bukti Eksekusi (Screenshot):*
- ![RepositoryTest.java](images/repository-test-java.png)

### 1.3. File: Main.java

*Penjelasan Kode:*
> `Main.java` menjalankan demo repository dan operasi fungsional, termasuk filter buku tersedia, penggabungan judul, serta pengelompokan berdasarkan penulis.

*Bukti Eksekusi (Screenshot):*
- ![Main.java](images/main-java.png)

### 1.4. Model dan Service

*Penjelasan Kode:*
> Model `Buku`, `Jurusan`, dan `Anggota` mendukung demo komposisi/agregasi serta data repository. Service perpustakaan memanfaatkan repository dan collection untuk menyimpan serta mengelola peminjaman.

*Bukti Eksekusi (Screenshot):*
- *Buku.java:* ![Buku.java](images/buku-java.png)
- *Jurusan.java:* ![Jurusan.java](images/jurusan-java.png)
- *Anggota.java:* ![Anggota.java](images/anggota-java.png)
- *LibraryService.java:* ![LibraryService.java](images/library-service-java.png)
- *PerpustakaanService.java:* ![PerpustakaanService.java](images/perpustakaan-service-java.png)
- *Versi pembanding:* ![LibraryServiceKotor.java](images/library-service-kotor-java.png)

### 1.5. Exception dan Utilitas

*Penjelasan Kode:*
> Exception domain perpustakaan diturunkan dari `PerpustakaanException` dan menyimpan detail kegagalan. `Format.java` menyediakan utilitas format angka mata uang.

*Bukti Eksekusi (Screenshot):*
- *PerpustakaanException.java:* ![PerpustakaanException.java](images/perpustakaan-exception-java.png)
- *AnggotaTidakDitemukanException.java:* ![AnggotaTidakDitemukanException.java](images/anggota-exception-java.png)
- *BatasPinjamTerlampauiException.java:* ![BatasPinjamTerlampauiException.java](images/batas-pinjam-java.png)
- *BukuSedangDipinjamException.java:* ![BukuSedangDipinjamException.java](images/buku-dipinjam-java.png)
- *BukuTidakDitemukanException.java:* ![BukuTidakDitemukanException.java](images/buku-tidak-ditemukan-java.png)
- *Format.java:* ![Format.java](images/format-java.png)

### Output

*Menjalankan dan menguji Java:*

```bash
cd p11/after/java
mvn test
mvn exec:java
```

![Output Java](images/output-java.png)

Laporan eksekusi ditulis ke [laporan_buku.txt](after/java/laporan_buku.txt).

---

## 2. Implementasi PHP

### 2.1. File: KoleksiBuku.php

*Penjelasan Kode:*
> `KoleksiBuku` merupakan typed collection khusus `Buku`. Class ini mengimplementasikan `IteratorAggregate` dan `Countable`, menyediakan pencarian, filter, map, pengurangan, serta pengelompokan data.

*Bukti Eksekusi (Screenshot):*
- ![KoleksiBuku.php](images/koleksi-buku-php.png)

### 2.2. File: KoleksiBukuTest.php

*Penjelasan Kode:*
> `KoleksiBukuTest.php` menguji pencarian, penghitungan, filter, map, pengurangan, penggantian kunci, dan exception menggunakan PHPUnit.

*Bukti Eksekusi (Screenshot):*
- ![KoleksiBukuTest.php](images/koleksi-buku-test-php.png)

### 2.3. File: main.php

*Penjelasan Kode:*
> `main.php` menjalankan skenario peminjaman, laporan fungsional koleksi, dan ekspor laporan buku.

*Bukti Eksekusi (Screenshot):*
- ![main.php](images/main-php.png)

### 2.4. Exception PHP

*Penjelasan Kode:*
> Exception PHP diturunkan dari `PerpustakaanException` dan menyimpan detail kegagalan aturan domain.

*Bukti Eksekusi (Screenshot):*
- *PerpustakaanException.php:* ![PerpustakaanException.php](images/perpustakaanexception-php.png)
- *AnggotaTidakDitemukanException.php:* ![AnggotaTidakDitemukanException.php](images/anggotatidakditemukanexception-php.png)
- *BatasPinjamTerlampauiException.php:* ![BatasPinjamTerlampauiException.php](images/bataspinjamterlampauiexception-php.png)
- *BukuSedangDipinjamException.php:* ![BukuSedangDipinjamException.php](images/bukusedangdipinjamexception-php.png)
- *BukuTidakDitemukanException.php:* ![BukuTidakDitemukanException.php](images/bukutidakditemukanexception-php.png)

### Output

*Menjalankan dan menguji PHP:*

```bash
cd p11/after/php
composer install
php main.php
./vendor/bin/phpunit tests
```

![Output PHP](images/output-php.png)

Laporan eksekusi ditulis ke [laporan_buku.txt](after/php/laporan_buku.txt).

---

## 3. Analisis Perbandingan

Java menggunakan `Repository<T>` dan `Stream API` untuk operasi generik serta fungsional. PHP menggunakan `KoleksiBuku` beserta array operation seperti `array_filter`, `array_map`, `array_reduce`, dan `array_count_values`.

Generics pada Java memeriksa tipe pada saat kompilasi, sedangkan PHP menggunakan typed collection dan type hint. Java memakai `Optional<T>` untuk pencarian yang mungkin tidak menghasilkan nilai; PHP menggunakan nullable `?Buku` atau `null coalescing`.

JUnit 5 dan PHPUnit digunakan untuk memverifikasi perilaku repository/collection secara otomatis, termasuk pencarian, proteksi data, operasi fungsional, dan penanganan exception.

---

## 4. Kesimpulan

Praktikum Pertemuan 11 menunjukkan penggunaan Collections Framework dan generics untuk pengelolaan data yang lebih aman serta operasi fungsional untuk memproses koleksi. Java dan PHP menerapkan tujuan yang sama—filter, map, pengelompokan, pencarian aman, dan pengujian otomatis—meskipun sintaks dan mekanisme tipe bawaan keduanya berbeda.
