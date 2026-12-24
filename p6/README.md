# **LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK**

| Informasi Praktikan | Keterangan                       |
| :------------------ | :------------------------------- |
| _Nama_              | Muhammad Farrel Rizky            |
| _NPM_               | 4525210117                       |
| _Kelas_             | Prak. PBO A Room AI              |
| _Mata Kuliah_       | Pemrograman Berbasis Objek (PBO) |
| _Pertemuan_         | Praktikum 06 — Abstraksi         |
| _Tanggal_           | 01/10/2026                       |

---

## 1. Implementasi Java

### 1.1. File: Movable.java

_Penjelasan Kode:_

> Interface `Movable` mendefinisikan kontrak untuk objek yang dapat bergerak, yaitu `bergerak()` dan `kecepatanMaksimum()`.

_Bukti Eksekusi (Screenshot):_

- _Before:_ ![Starter Movable.java](img/movableJavaBefore.png)
- _After:_ ![Movable.java](img/MovableJava.png)

### 1.2. File: Fuelable.java

_Penjelasan Kode:_

> Interface `Fuelable` dipisahkan dari `Movable` karena tidak semua objek yang dapat bergerak membutuhkan bahan bakar, misalnya sepeda.

_Bukti Eksekusi (Screenshot):_

- _Before:_ ![Starter Fuelable.java](img/fuelableJavaBefore.png)
- _After:_ ![Fuelable.java](img/FuelableJava.png)

### 1.3. File: Kendaraan.java

_Penjelasan Kode:_

> `Kendaraan` merupakan abstract class yang menyimpan atribut serta perilaku bersama kendaraan dan mewajibkan subclass mengimplementasikan `jumlahRoda()`.

_Bukti Eksekusi (Screenshot):_

- _Before:_ ![Starter Kendaraan.java](img/KendaraanJavaBefore.png)
- _After:_ ![Kendaraan.java](img/KendaraanJava.png)

### 1.4. File: Mobil.java dan Sepeda.java

_Penjelasan Kode:_

> `Mobil` mewarisi `Kendaraan` dan mengimplementasikan `Movable` serta `Fuelable`. `Sepeda` hanya mengimplementasikan `Movable`, sehingga tidak dapat diperlakukan sebagai objek `Fuelable`.

_Bukti Eksekusi (Screenshot):_

- _Before Mobil.java:_ ![Starter Mobil.java](img/mobilJavaBefore.png)
- _After Mobil.java:_ ![Mobil.java](img/MobilJava.png)
- _After Sepeda.java:_ ![Sepeda.java](img/SepedaJava.png)

### 1.5. File: TipeBahanBakar.java

_Penjelasan Kode:_

> Enum `TipeBahanBakar` menyimpan pilihan bahan bakar beserta label, harga, biaya pengisian, dan penilaian ramah lingkungan.

_Bukti Eksekusi (Screenshot):_

- _Before:_ ![Starter TipeBahanBakar.java](img/tipeBahanBakarJavaBefore.png)
- _After:_ ![TipeBahanBakar.java](img/ENUMTipeBahanBakar.png)

### 1.6. File: Main.java

_Penjelasan Kode:_

> `Main.java` menguji objek melalui kontrak interface, memanggil `isiPenuh(Fuelable)`, dan menampilkan perilaku enum.

_Bukti Eksekusi (Screenshot):_

- _Before:_ ![Starter Main.java](img/mainJavaBefore.png)
- _After bagian 1:_ ![Main.java bagian 1](img/MainJava.png)
- _After bagian 2:_ ![Main.java bagian 2](img/MainJava2.png)

**Percobaan `isiPenuh(sepeda)`**

Sepeda sengaja dicoba dilewatkan ke parameter bertipe `Fuelable`. Kompilator menolak operasi tersebut karena `Sepeda` tidak mengimplementasikan interface `Fuelable`.

![Compile Error Java](img/compileExceptionJava.png)

### Output

_Output Program Java:_
![Hasil Running Java](img/runJava.png)

---

## 2. Implementasi PHP

PHP 8.1 digunakan untuk mengimplementasikan interface, abstract class, backed enum, dan trait dalam satu berkas `abstraksi.php`, sedangkan `main.php` berperan sebagai _driver_.

### 2.1. File: abstraksi.php

_Penjelasan Kode:_

> Berkas ini berisi interface `Movable` dan `Fuelable`, enum `TipeBahanBakar`, trait `Loggable`, abstract class `Kendaraan`, serta kelas `Mobil`, `Sepeda`, dan `Pesanan`.

_Bukti Eksekusi (Screenshot):_

- _Before bagian 1:_ ![abstraksi.php Before bagian 1](img/abstraksiPhpBefore.png)
- _Before bagian 2:_ ![abstraksi.php Before bagian 2](img/abstraksiPhpBefore2.png)
- _After bagian 1:_ ![abstraksi.php bagian 1](img/Abstraksi1.png)
- _After bagian 2:_ ![abstraksi.php bagian 2](img/Abstraksi2.png)
- _After bagian 3:_ ![abstraksi.php bagian 3](img/Abstraksi3.png)
- _After bagian 4:_ ![abstraksi.php bagian 4](img/Abstraksi4.png)

### 2.2. File: main.php

_Penjelasan Kode:_

> `main.php` menjalankan pemanggilan metode pada objek `Movable`, pengisian objek `Fuelable`, pencatatan perilaku enum, dan penggunaan trait pada kelas yang tidak sekerabat.

_Bukti Eksekusi (Screenshot):_

- _Before:_ ![main.php Before](img/mainPhpBefore.png)
- _After:_ ![main.php](img/MainPHP.png)

**Percobaan `isiPenuh($sepeda)`**

Pemanggilan fungsi bertipe `Fuelable` dengan objek `Sepeda` ditolak saat dijalankan dan menghasilkan `TypeError`.

![TypeError PHP](img/runPHPError.png)

### Output

_Output Program PHP:_
![Hasil Running PHP](img/runPHP.png)

---

## 3. Analisis Perbandingan dan Keputusan

_Interface_ digunakan untuk memisahkan kemampuan objek. `Movable` dan `Fuelable` bersifat terpisah sehingga `Sepeda` dapat memiliki kemampuan bergerak tanpa dianggap memiliki bahan bakar. _Abstract class_ `Kendaraan` digunakan untuk menyimpan struktur dan perilaku yang memang sama pada semua kendaraan, sedangkan _enum_ PHP dan Java dipakai untuk nilai tetap yang juga memiliki perilaku.

Pada PHP, _trait_ `Loggable` memungkinkan penggunaan ulang kode lintas hierarki. Trait tidak menciptakan hubungan pewarisan dengan `Kendaraan`; kelas `Pesanan` dapat menggunakannya meskipun bukan turunan kendaraan.

Penolakan saat kompilasi pada Java menguntungkan karena kesalahan tipe dapat ditemukan sebelum program dijalankan. PHP melakukan pemeriksaan tipe parameter saat runtime, sehingga kesalahan baru muncul sebagai `TypeError` ketika program dijalankan.

---

## 4. Kesimpulan

Praktikum Pertemuan 06 membuktikan bahwa abstraksi dapat meningkatkan modularitas dan keamanan tipe melalui _abstract class_, _interface_, _enum_, dan _trait_. Pemisahan kontrak `Movable` serta `Fuelable` membuat penambahan atau penggunaan objek baru tidak memaksa perubahan pada kode pemanggil yang hanya bergantung pada kontrak yang dibutuhkan.
