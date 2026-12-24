# **LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK**

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| *Nama* | Muhammad Farrel Rizky |
| *NPM* | 4525210117 |
| *Kelas* | Prak. PBO A Room AI |
| *Mata Kuliah* | Pemrograman Berbasis Objek (PBO) |
| *Pertemuan* | Praktikum 09 — Package, Namespace, dan Build Tool |
| *Tanggal* | 01/10/2026 |

---

## 1. Implementasi Java dengan Maven

### 1.1. Struktur Project dan Package

*Penjelasan Kode:*
> Proyek Java disusun dengan struktur standar Maven pada `src/main/java`. Baris `package` pada kode disesuaikan dengan hierarki folder berdasarkan package domain terbalik `id.ac.univpancasila.perpustakaan`.

*Struktur utama:*

```text
src/java/
├── pom.xml
└── src/main/java/id/ac/univpancasila/perpustakaan/
    ├── Main.java
    ├── model/
    ├── service/
    └── util/
```

*Bukti Eksekusi (Screenshot):*
- ![Main.java](images/mvn-exec-java.png)

### 1.2. File: pom.xml

*Penjelasan Kode:*
> `pom.xml` memuat koordinat proyek, konfigurasi Maven Compiler, plugin `exec-maven-plugin`, serta dependensi eksternal Datafaker yang digunakan untuk menghasilkan data nama mahasiswa.

*Bukti Eksekusi (Screenshot):*
- *Konfigurasi before:* ![pom.xml before](images/pom-xml-before.png)
- *Konfigurasi after:* ![pom.xml after](images/pom-xml-after.png)
- *Dependency tree:* ![Dependency Tree Maven](images/maven-dependency-tree.png)

### 1.3. File: Main.java

*Penjelasan Kode:*
> `Main.java` menjadi entry point aplikasi perpustakaan dan memanggil model, service, serta dependensi Datafaker.

*Bukti Eksekusi (Screenshot):*
- ![Maven Exec Java](images/mvn-exec-java-output.png)

### Output

*Build Java:*

![Maven Clean Compile](images/mvn-clean.png)

*Menjalankan Java melalui Maven:*

```bash
cd p9/src/java
mvn clean compile
mvn exec:java
```

![Maven Exec Java](images/mvn-exec-java-output.png)

---

## 2. Implementasi PHP dengan Composer

### 2.1. File: composer.json

*Penjelasan Kode:*
> Composer mengelola dependency dan autoload PSR-4. Namespace `Perpustakaan\` dipetakan ke folder `src/`, sehingga class dapat dimuat secara otomatis tanpa `require_once` untuk setiap class.

*Bukti Eksekusi (Screenshot):*
- ![composer.json](images/composer-json.png)

### 2.2. File: main.php

*Penjelasan Kode:*
> `main.php` hanya memuat `vendor/autoload.php`, menggunakan namespace `Perpustakaan\Model` dan `Perpustakaan\Service`, serta memanfaatkan Carbon untuk fungsi waktu dan keanggotaan.

*Bukti Eksekusi (Screenshot):*
- ![main.php](images/php-main.png)

### 2.3. Dependency dan Lock File

*Penjelasan Kode:*
> Proyek PHP menggunakan Nesbot Carbon sebagai dependency eksternal. `composer.lock` menyimpan versi dependency yang terpasang agar instalasi dapat direproduksi.

*Bukti Eksekusi (Screenshot):*
- ![composer.lock](images/composer-lock.png)

### Output

*Menjalankan proyek PHP:*

```bash
cd p9/php
composer install
php main.php
```

![Hasil Running PHP](images/php-run.png)

---

## 3. Package, Namespace, dan Build Tool

Pada Java, Maven menggunakan `pom.xml` untuk koordinat, dependency, dan lifecycle build. Nama package harus cocok dengan struktur folder agar compiler dapat menemukan class.

Pada PHP, Composer menggunakan `composer.json` untuk dependency dan pemetaan PSR-4. Ketika sebuah class dengan namespace `Perpustakaan\` dipanggil, Composer mencari berkas yang sesuai di folder `src/` berdasarkan namespace dan nama class.

---

## 4. Pengelolaan Artefak Build

Folder `target/` dan `vendor/` merupakan hasil/artefak dependency dan build. Folder tersebut tidak perlu disimpan pada repository dan sebaiknya dimasukkan ke `.gitignore`.

Berbeda dengan kedua folder tersebut, `composer.lock` perlu disimpan pada repository agar versi dependency PHP yang digunakan tetap konsisten antarlingkungan. Maven dapat menyimpan dependency dan resolusinya melalui sistem lokal serta descriptor build.

---

## 5. Kesimpulan

Praktikum Pertemuan 09 menunjukkan bahwa package/namespace dan build tool membantu proyek tetap terstruktur dan mudah dikelola. Maven digunakan pada Java untuk mengelola struktur build dan dependency, sedangkan Composer digunakan pada PHP untuk autoload PSR-4 serta pengelolaan dependency. Penerapan struktur yang konsisten memudahkan compiler dan runtime menemukan class yang digunakan.
