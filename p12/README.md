# **LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK**

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| *Nama* | Muhammad Farrel Rizky |
| *NPM* | 4525210117 |
| *Kelas* | Prak. PBO A Room AI |
| *Mata Kuliah* | Pemrograman Berbasis Objek (PBO) |
| *Pertemuan* | Praktikum 12 — SOLID dan Strategy Pattern |
| *Tanggal* | 19/11/2026 |

---

## 1. Implementasi Java

### 1.1. File: AturanDenda.java

*Penjelasan Kode:*
> `AturanDenda` menjadi kontrak Strategy Pattern untuk menghitung denda keterlambatan dan nama aturan yang ditampilkan pada laporan.

*Bukti Eksekusi (Screenshot):*
- ![AturanDenda.java](images/aturandenda-java.png)

### 1.2. File: AturanDendaFactory.java

*Penjelasan Kode:*
> `AturanDendaFactory` memilih implementasi aturan denda berdasarkan jenis anggota dan menolak jenis yang tidak dikenal.

*Bukti Eksekusi (Screenshot):*
- ![AturanDendaFactory.java](images/aturandendafactory-java.png)

### 1.3. Implementasi Strategy Denda

*Penjelasan Kode:*
> Setiap jenis anggota memiliki implementasi strategi tersendiri: mahasiswa Rp1.000 per hari, dosen Rp500 per hari, kehormatan bebas denda, dan alumni Rp750 per hari.

*Bukti Eksekusi (Screenshot):*
- *DendaMahasiswa.java:* ![DendaMahasiswa.java](images/dendamahasiswa-java.png)
- *DendaDosen.java:* ![DendaDosen.java](images/dendadosen-java.png)
- *DendaBebas.java:* ![DendaBebas.java](images/dendabebas-java.png)
- *DendaAlumni.java:* ![DendaAlumni.java](images/dendaalumni-java.png)

### 1.4. File: Main.java dan LibraryService.java

*Penjelasan Kode:*
> `Main.java` menyediakan menu sistem perpustakaan dan menampilkan aturan denda aktif. `LibraryService` menerima aturan denda sebagai dependency sehingga perhitungan denda tidak dikodekan sebagai percabangan pada service.

*Bukti Eksekusi (Screenshot):*
- *Main.java:* ![Main.java](images/main-java.png)
- *LibraryService.java:* ![LibraryService.java](images/library-service-java.png)
- *Repository:* ![Repository](images/repository-java.png)

### Output

*Menjalankan proyek Java:*

```bash
cd p12/java
mvn clean compile
mvn exec:java
```

![Output Program Java](images/output-java.png)

---

## 2. Implementasi PHP

### 2.1. File: AturanDenda.php

*Penjelasan Kode:*
> `AturanDenda` merupakan interface kontrak PHP untuk menghitung denda dan memperoleh nama aturan.

*Bukti Eksekusi (Screenshot):*
- ![AturanDenda.php](images/aturandenda-php.png)

### 2.2. File: AturanDendaFactory.php

*Penjelasan Kode:*
> `AturanDendaFactory.php` memilih strategi denda dari jenis anggota menggunakan `match` dan menolak jenis yang tidak dikenali.

*Bukti Eksekusi (Screenshot):*
- ![AturanDendaFactory.php](images/aturandendafactory-php.png)

### 2.3. Implementasi Strategy Denda PHP

*Penjelasan Kode:*
> Implementasi PHP menyediakan aturan yang setara dengan Java untuk mahasiswa, dosen, kehormatan, dan alumni.

*Bukti Eksekusi (Screenshot):*
- *DendaMahasiswa.php:* ![DendaMahasiswa.php](images/dendamahasiswa-php.png)
- *DendaDosen.php:* ![DendaDosen.php](images/dendadosen-php.png)
- *DendaBebas.php:* ![DendaBebas.php](images/dendabebas-php.png)
- *DendaAlumni.php:* ![DendaAlumni.php](images/dendaalumni-php.png)

### 2.4. File: main.php dan LibraryService.php

*Penjelasan Kode:*
> `main.php` menjalankan demo Collections dari Pertemuan 11 dan fitur perpustakaan. `LibraryService.php` menggunakan strategi denda melalui dependency yang diberikan.

*Bukti Eksekusi (Screenshot):*
- *main.php:* ![main.php](images/main-php.png)
- *LibraryService.php:* ![LibraryService.php](images/library-service-php.png)

### Output

*Menjalankan proyek PHP:*

```bash
cd p12/php
composer install
php main.php
```

![Output Program PHP](images/output-php.png)

Laporan eksekusi tersedia pada [laporan_buku.txt](php/laporan_buku.txt).

---

## 3. Analisis SOLID dan Strategy Pattern

Strategy Pattern digunakan untuk memisahkan algoritma perhitungan denda dari service peminjaman. `LibraryService` hanya bergantung pada kontrak `AturanDenda`, bukan implementasi tertentu.

Penerapan prinsip utama yang terlihat:

- **Open-Closed Principle:** aturan baru dapat ditambahkan melalui kelas/implementasi baru tanpa mengubah `LibraryService`.
- **Dependency Inversion Principle:** service bergantung pada abstraksi, bukan kelas strategi konkret.
- **Single Responsibility:** factory bertanggung jawab memilih strategi; setiap strategi bertanggung jawab pada perhitungannya.

Penambahan alumni menjadi bukti aturan baru dapat diperluas dengan mengimplementasikan kontrak dan menambahkan pemilihan pada factory.

---

## 4. Kesimpulan

Praktikum Pertemuan 12 menerapkan SOLID dan Strategy Pattern pada perhitungan denda perpustakaan. Java menggunakan interface dan factory, sedangkan PHP menggunakan interface serta `match` pada factory. Kedua bahasa memisahkan pemilihan dan pelaksanaan aturan denda dari `LibraryService`, sehingga sistem lebih mudah diperluas dan dipelihara.
