---
date: 2026-12-28T06:51:00+07:00
title: "c++ operators - arithmetic"
group: "c++"
sorts: 136
terms: "programing"
owner: ahmad baihaqi
description: "a guide to using arithmetic operators in the c++ programming language (+, -, *, /, %, ++, --) for performing basic mathematical calculations."
---

## General
Dalam bahasa pemrograman C++, **operator aritmatika (*arithmetic operators*)** digunakan untuk melakukan operasi matematika umum pada angka maupun variabel numerik. Operator ini merupakan fondasi dari hampir semua jenis pemrograman, mulai dari perhitungan sederhana seperti menjumlahkan harga barang hingga logika algoritma pencarian dan pengurutan.

C++ menyediakan tujuh operator aritmatika dasar: **penjumlahan (`+`)**, **pengurangan (`-`)**, **perkalian (`*`)**, **pembagian (`/`)**, **modulus/sisa bagi (`%`)**, **increment (`++`)**, dan **decrement (`--`)**.

## Attribute
- **Addition (`+`)**: Menjumlahkan dua buah nilai atau variabel (contoh: `a + b`).
- **Subtraction (`-`)**: Mengurangkan satu nilai dari nilai lainnya (contoh: `a - b`).
- **Multiplication (`*`)**: Mengalikan dua buah nilai (contoh: `a * b`).
- **Division (`/`)**: Membagi satu nilai dengan nilai lainnya. Jika kedua operand bertipe `int`, hasilnya akan dibulatkan ke bawah (bagian desimal dibuang).
- **Modulus (`%`)**: Mengembalikan **sisa hasil bagi** dari operasi pembagian. Operator ini hanya dapat digunakan pada bilangan bulat (`int`).
- **Increment (`++`) & Decrement (`--`)**: Menambah (`++`) atau mengurangi (`--`) nilai suatu variabel sebesar `1`.

## Example

### code snipet 1
Menghitung total biaya sewa dan rata-rata patungan menggunakan penjumlahan (`+`) dan pembagian (`/`).
```cpp
#include <iostream>
using namespace std;

int main() {
  double biayaMakan = 180000.0;
  double biayaMinum = 60000.0;
  int jumlahOrang = 4;

  double total = biayaMakan + biayaMinum;
  double patungan = total / jumlahOrang;

  cout << "Total biaya   : Rp" << total << "\n";
  cout << "Patungan/orang: Rp" << patungan << "\n";
  return 0;
}
```

### code snipet 2
Menghitung selisih stok buku menggunakan pengurangan (`-`) dan total nilai aset menggunakan perkalian (`*`).
```cpp
#include <iostream>
using namespace std;

int main() {
  int stokAwal = 40;
  int bukuDipinjam = 12;
  int hargaPerBuku = 55000;

  int sisaBuku = stokAwal - bukuDipinjam;
  int nilaiStokTersisa = sisaBuku * hargaPerBuku;

  cout << "Sisa buku di rak   : " << sisaBuku << " eksemplar\n";
  cout << "Nilai stok tersisa : Rp" << nilaiStokTersisa << "\n";
  return 0;
}
```

### code snipet 3
Menggunakan operator modulus (`%`) untuk mengecek apakah suatu nomor antrean merupakan angka genap atau ganjil.
```cpp
#include <iostream>
using namespace std;

int main() {
  int nomorAntrean = 17;
  int sisaBagi = nomorAntrean % 2;

  cout << "Nomor antrean : " << nomorAntrean << "\n";
  cout << "Sisa bagi 2   : " << sisaBagi << " (0=Genap, 1=Ganjil)\n";
  return 0;
}
```

### code snipet 4
Menggunakan operator *increment* (`++`) dan *decrement* (`--`) untuk memperbarui jumlah pengunjung museum secara langsung.
```cpp
#include <iostream>
using namespace std;

int main() {
  int jumlahPengunjung = 25;

  jumlahPengunjung++; // 1 pengunjung masuk
  cout << "Setelah 1 masuk  : " << jumlahPengunjung << "\n";

  jumlahPengunjung--; // 1 pengunjung keluar
  cout << "Setelah 1 keluar : " << jumlahPengunjung << "\n";
  return 0;
}
```

### code snipet 5
Memanfaatkan operator pembagian bulat (`/`) dan modulus (`%`) bersamaan untuk mengonversi total menit menjadi format jam dan menit.
```cpp
#include <iostream>
using namespace std;

int main() {
  int totalMenit = 135;
  int jam = totalMenit / 60;
  int sisaMenit = totalMenit % 60;

  cout << totalMenit << " menit = " << jam << " jam " << sisaMenit << " menit\n";
  return 0;
}
```

## Security and Privacy
- **Division & Modulus by Zero**: Melakukan operasi `/` atau `%` dengan pembagi bernilai `0` dapat menyebabkan program *crash* secara mendadak (*undefined behavior*). Selalu pastikan pembagi tidak bernilai nol sebelum dieksekusi.
- **Integer Overflow**: Hasil perkalian atau penjumlahan yang melebihi kapasitas maksimum tipe data (`int`) dapat menyebabkan *wrap-around* ke angka negatif dan membuka celah kesalahan logika pada sistem perhitungan kuota atau transaksi.
- **Integer Truncation Awareness**: Pada pembagian dua bilangan `int`, C++ otomatis membuang angka di belakang koma. Gunakan *type casting* atau tipe `double` jika presisi desimal dibutuhkan.

## Technical Summary
- **Prefix vs. Postfix Increment**: `++x` (*prefix*) menaikkan nilai terlebih dahulu sebelum digunakan dalam ekspresi, sedangkan `x++` (*postfix*) menggunakan nilai saat ini terlebih dahulu baru menaikkannya.
- **Modulus Operand Constraint**: Operator `%` hanya valid untuk tipe bilangan bulat (*integral types*). Menggunakannya pada `float` atau `double` akan menghasilkan *compilation error*.
- **Operator Precedence**: Perkalian (`*`), pembagian (`/`), dan modulus (`%`) memiliki prioritas yang sama dan dieksekusi lebih dulu dibandingkan penjumlahan (`+`) dan pengurangan (`-`).

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Operators**: `+`, `-`, `*`, `/`, `%`, `++`, `--`.
- **Supported Types**: Bilangan bulat (`int`, `long`, `short`, dll.) untuk semua operator; *floating-point* (`float`, `double`) untuk `+`, `-`, `*`, `/`.
- **Header Dependency**: Tidak memerlukan *header* khusus karena merupakan operator inti bawaan C++.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Seluruh operator aritmatika dasar tersedia. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh tanpa perubahan perilaku dasar. |
| **C (C89/C99/C11/C23)** | Didukung Penuh | Sintaks dan aturan pembagian/modulus identik dengan C++. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama mengikuti standar ISO C++. |
| **Python / Java / JavaScript** | Konsep Serupa | Java dan JS hampir identik; Python tidak memiliki `++`/`--` dan memisahkan `/` (desimal) dengan `//` (bulat). |

## Reference
- W3Schools. (n.d.). *C++ arithmetic operators*. https://www.w3schools.com/cpp/cpp_operators_arithmetic.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
