# **LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK**

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| *Nama* | Muhammad Farrel Rizky |
| *NPM* | 4525210117 |
| *Kelas* | Prak. PBO A Room AI |
| *Mata Kuliah* | Pemrograman Berbasis Objek (PBO) |
| *Pertemuan* | Praktikum 07 — Komposisi dan Agregasi |
| *Tanggal* | 01/10/2026 |

---

## 1. Implementasi Java

### 1.1. File: Buku.java
*Penjelasan Kode:*
> `Buku.java` menerapkan komposisi dengan `Bab`. Bab dibuat melalui `Buku`, jumlah eksemplar divalidasi, koleksi bab dilindungi, dan stok tidak boleh berkurang saat sudah habis.

*Bukti Eksekusi (Screenshot):*
- *Before:* ![Buku.java Before](images/bukuJavaBefore.png)
- *Before lanjutan:* ![Buku.java Before 2](images/bukuJavaBefore2.png)
- *After:* ![Buku.java After](images/bukuJavaAfter.png)
- *After lanjutan:* ![Buku.java After 2](images/bukuJavaAfter2.png)

### 1.2. File: Jurusan.java
*Penjelasan Kode:*
> `Jurusan.java` menerapkan agregasi dengan `Mahasiswa`. Mahasiswa dibuat dari luar, dapat didaftarkan dan dikeluarkan, serta tetap dapat digunakan setelah keluar dari jurusan.

*Bukti Eksekusi (Screenshot):*
- *Before:* ![Jurusan.java Before](images/jurusanJavaBefore.png)
- *Before lanjutan:* ![Jurusan.java Before 2](images/jurusanJavaBefore2.png)
- *After:* ![Jurusan.java After](images/jurusanJavaAfter.png)
- *After lanjutan:* ![Jurusan.java After 2](images/jurusanJavaAfter2.png)

### 1.3. File: PerpustakaanService.java
*Penjelasan Kode:*
> `PerpustakaanService.java` menyimpan referensi koleksi buku dan menyediakan operasi penambahan koleksi, pencarian, peminjaman, serta pengembalian.

*Bukti Eksekusi (Screenshot):*
- *Before:* ![PerpustakaanService.java Before](images/perpustakaanServiceBefore.png)
- *After:* ![PerpustakaanService.java After](images/perpustakaanServiceAfter.png)

### 1.4. File: Main.java
*Penjelasan Kode:*
> `Main.java` menjadi penguji komposisi buku-bab, agregasi jurusan-mahasiswa, perlindungan koleksi, dan operasi perpustakaan.

*Bukti Eksekusi (Screenshot):*
- *Code:* ![Main.java](images/codeMainJava.png)
- *Perpustakaan:* ![Main.java Perpustakaan](images/mainJavaPerpustakaan.png)

*Bukti komposisi:*
- *Before:* ![getBab Before](images/getBabBefore.png)
- *After:* ![getBab After](images/getBabAfter.png)

### Output
*Output Program Java:*
- *Setelah PerpustakaanService dimasukkan ke Main.java:* ![Output Java](images/runJavaAfterPerpustakaan.png)

---

## 2. Implementasi PHP

PHP menerapkan komposisi dan agregasi pada `relasi.php` dan `main.php`. Karena PHP tidak memiliki nested class seperti Java, batas pembuatan `Bab` dijaga melalui konvensi bahwa `Bab` dibuat melalui `Buku::tambahBab()`.

### 2.1. File: relasi.php
*Penjelasan Kode:*
> `relasi.php` mendefinisikan `Bab`, `Buku`, `Mahasiswa`, dan `Jurusan`. `Bab` dibuat oleh `Buku`, sedangkan `Mahasiswa` berasal dari luar dan dapat didaftarkan atau dikeluarkan dari `Jurusan`.

*Bukti Eksekusi (Screenshot):*
- *Before bagian 1:* ![relasi.php Before](images/relasiPHPBefore.png)
- *Before bagian 2:* ![relasi.php Before 2](images/relasiPHPBefore2.png)
- *Before bagian 3:* ![relasi.php Before 3](images/relasiPHPBefore3.png)
- *After bagian 1:* ![relasi.php After](images/relasiPHPAfter.png)
- *After bagian 2:* ![relasi.php After 2](images/relasiPHPAfter2.png)
- *After bagian 3:* ![relasi.php After 3](images/relasiPHPAfter3.png)

### 2.2. File: main.php
*Penjelasan Kode:*
> `main.php` menjalankan demonstrasi komposisi buku-bab serta agregasi jurusan-mahasiswa.

*Bukti Eksekusi (Screenshot):*
- *Before:* ![main.php Before](images/runPHPBefore.png)
- *After:* ![main.php After](images/runPHPAfter.png)

### Output
*Output Program PHP:*
![Hasil Running PHP](images/runPHPAfter.png)

---

## 3. Diagram UML

Diagram UML dibuat untuk memodelkan komposisi `Buku` dan `Bab` serta agregasi `Jurusan` dan `Mahasiswa`.

- *PUML Before:* ![PUML Before](images/pumlBefore.png)
- *PUML After:* ![PUML After](images/pumlAfter.png)
- *Code PUML Before:* ![Code PUML Before](images/codePUMLBefore.png)
- *Code PUML After:* ![Code PUML After](images/codePUMLAfter.png)
- *Code PUML After lanjutan:* ![Code PUML After 2](images/codePUMLAfter2.png)

Sumber diagram: [perpustakaan-kerangka.puml](src/setelah/uml/perpustakaan-kerangka.puml).

---

## 4. Analisis Perbandingan

### Komposisi: Buku dan Bab

`Buku` dan `Bab` adalah komposisi karena `Bab` tidak bermakna sebagai bagian buku lain dan siklus hidupnya dikendalikan oleh `Buku`. Pada Java, nested class dan constructor private membatasi pembuatan `Bab` dari luar. Pada PHP, pembatasan dilakukan melalui konvensi karena PHP tidak menyediakan nested class.

### Agregasi: Jurusan dan Mahasiswa

`Jurusan` dan `Mahasiswa` adalah agregasi karena `Mahasiswa` dapat dibuat dari luar, didaftarkan atau dikeluarkan, dan tetap hidup meskipun tidak lagi menjadi anggota jurusan.

### Perbedaan Enkapsulasi Java dan PHP

Java menggunakan nested class, constructor private, dan `List.copyOf()` untuk melindungi koleksi internal. PHP menggunakan class terpisah, konstruktor publik, array yang dikembalikan secara by-value, serta properti readonly pada `Bab`.

---

## 5. Cara Menjalankan

### Java

Menjalankan dari folder `src/setelah/java`:

```bash
javac -d out $(find . -name "*.java")
java -cp out Main
```

### PHP

Menjalankan dari folder `src/setelah/php`:

```bash
php main.php
```

---

## 6. Kesimpulan

Praktikum Pertemuan 07 menunjukkan perbedaan komposisi dan agregasi serta pentingnya menjaga validasi invariant dan enkapsulasi koleksi. Komposisi `Buku-Bab` merepresentasikan kepemilikan bagian yang kuat, sedangkan agregasi `Jurusan-Mahasiswa` merepresentasikan hubungan yang lebih longgar. Java dan PHP mencapai tujuan yang sama meskipun mekanisme pembatasan akses dan koleksinya berbeda.
