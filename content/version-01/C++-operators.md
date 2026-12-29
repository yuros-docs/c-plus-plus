---
date: 2026-12-28T06:48:00+07:00
title: "c++ operators"
group: "c++"
sorts: 135
terms: "programing"
owner: ahmad baihaqi
description: "introduction to and categorization of operators in the c++ programming language for performing arithmetic, assignment, comparison, and logical operations."
---

## General
Dalam bahasa pemrograman C++, **operator** adalah simbol khusus yang digunakan untuk melakukan operasi tertentu terhadap satu atau lebih nilai maupun variabel (*operand*). Operator memungkinkan program untuk memproses data—mulai dari perhitungan matematika sederhana, memperbarui nilai variabel, membandingkan dua nilai, hingga menggabungkan beberapa kondisi logika.

Secara umum, W3Schools mengelompokkan operator dalam C++ ke dalam lima kategori utama: **Arithmetic Operators**, **Assignment Operators**, **Comparison Operators**, **Logical Operators**, dan **Bitwise Operators**.

## Attribute
- **Arithmetic Operators**: Digunakan untuk operasi matematika dasar (`+`, `-`, `*`, `/`, `%`, `++`, `--`).
- **Assignment Operators**: Digunakan untuk memberikan atau memperbarui nilai ke dalam sebuah variabel (`=`, `+=`, `-=`, `*=`, `/=`, `%=`).
- **Comparison Operators**: Digunakan untuk membandingkan dua nilai dan menghasilkan keluaran boolean `1` (`true`) atau `0` (`false`) (`==`, `!=`, `>`, `<`, `>=`, `<=`).
- **Logical Operators**: Digunakan untuk menentukan logika antar variabel atau kondisi (`&&` untuk AND, `||` untuk OR, `!` untuk NOT).
- **Precedence & Associativity**: Setiap operator memiliki urutan prioritas eksekusi (*operator precedence*). Contohnya, perkalian (`*`) selalu dieksekusi lebih dulu dibandingkan penjumlahan (`+`), kecuali diatur ulang menggunakan tanda kurung `()`.

## Example

### code snipet 1
Contoh penggunaan operator aritmatika untuk menghitung total biaya dan sisa kembalian pembelian buku.
```cpp
#include <iostream>
using namespace std;

int main() {
  int hargaBuku = 45000;
  int jumlah = 2;
  int uangBayar = 100000;

  int totalHarga = hargaBuku * jumlah;
  int kembalian = uangBayar - totalHarga;

  cout << "Total harga : Rp" << totalHarga << "\n";
  cout << "Kembalian   : Rp" << kembalian << "\n";
  return 0;
}
```

### code snipet 2
Contoh penggunaan *assignment operator* (`+=` dan `-=`) untuk memperbarui saldo e-wallet secara bertahap.
```cpp
#include <iostream>
using namespace std;

int main() {
  int saldo = 50000;
  saldo += 25000; // Top up saldo
  saldo -= 15000; // Pembayaran kopi

  cout << "Saldo akhir: Rp" << saldo << "\n";
  return 0;
}
```

### code snipet 3
Contoh penggunaan *comparison operator* (`>=`) untuk mengecek apakah nilai ujian memenuhi batas kelulusan.
```cpp
#include <iostream>
using namespace std;

int main() {
  int nilaiMahasiswa = 82;
  int kkm = 75;

  cout << boolalpha;
  cout << "Apakah lulus? " << (nilaiMahasiswa >= kkm) << "\n";
  return 0;
}
```

### code snipet 4
Contoh penggunaan *logical operator* (`&&`) untuk memverifikasi dua syarat sekaligus sebelum masuk ke ruangan.
```cpp
#include <iostream>
using namespace std;

int main() {
  bool punyaKartuAnggota = true;
  bool membawaTasTerlarang = false;

  bool bolehMasuk = punyaKartuAnggota && !membawaTasTerlarang;

  cout << boolalpha;
  cout << "Diizinkan masuk perpustakaan: " << bolehMasuk << "\n";
  return 0;
}
```

### code snipet 5
Contoh penggunaan tanda kurung `()` untuk mengatur urutan prioritas (*precedence*) pada perhitungan aritmatika.
```cpp
#include <iostream>
using namespace std;

int main() {
  int hasilTanpaKurung = 10 + 5 * 2;
  int hasilDenganKurung = (10 + 5) * 2;

  cout << "10 + 5 * 2   = " << hasilTanpaKurung << "\n";
  cout << "(10 + 5) * 2 = " << hasilDenganKurung << "\n";
  return 0;
}
```

## Security and Privacy
- **Assignment vs. Equality Bug (`=` vs `==`)**: Kesalahan umum menuliskan `=` (penugasan) alih-alih `==` (perbandingan) di dalam kondisi `if` dapat melewati pengecekan keamanan atau autentikasi secara tidak sengaja.
- **Integer Overflow on Arithmetic**: Operasi penjumlahan atau perkalian yang melampaui batas tipe data (misal `int`) dapat memicu *overflow* dan merusak logika validasi kuota atau saldo.
- **Short-Circuit Evaluation Safety**: Pada operator logika `&&` dan `||`, evaluasi berhenti segera setelah hasil akhir diketahui. Manfaatkan hal ini untuk mencegah error (misalnya memeriksa `pembagi != 0 && (a / pembagi > 2)` agar tidak terjadi pembagian dengan nol).

## Technical Summary
- **Operand Arity**: Operator C++ diklasifikasikan menjadi *unary* (1 operand, seperti `++`, `!`), *binary* (2 operand, seperti `+`, `==`, `&&`), dan *ternary* (3 operand, yaitu `?:`).
- **Return Types**: Operator aritmatika mengembalikan nilai numerik sesuai tipe operand-nya, sedangkan operator perbandingan dan logika mengembalikan nilai `bool`.
- **Evaluation Order**: Kecuali untuk operator tertentu seperti `&&`, `||`, dan `,`, C++ memiliki aturan *precedence* ketat yang menentukan pengelompokan operand sebelum dieksekusi.

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Operator Categories**: Arithmetic, Assignment, Comparison, Logical, dan Bitwise.
- **Required Header**: Tidak memerlukan *header* khusus karena seluruh operator merupakan bagian inti sintaks C++.
- **Alternative Tokens**: C++ juga mendukung alias kata kunci untuk operator logika seperti `and` (`&&`), `or` (`||`), dan `not` (`!`).

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Seluruh operator aritmatika, penugasan, perbandingan, logika, dan bitwise tersedia. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh dengan tambahan *three-way comparison operator* (`<=>`) pada C++20. |
| **C (C89/C99/C11/C23)** | Didukung Penuh | Sintaks dan prioritas operator dasar identik dengan C++. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama mengikuti standar urutan prioritas operator ISO C++. |
| **Java / JavaScript / Python** | Konsep Serupa | Java dan JS memiliki sintaks operator hampir identik; Python memakai kata kunci `and`/`or`/`not` dan tidak memiliki `++`/`--`. |

## Reference
- W3Schools. (n.d.). *C++ operators*. https://www.w3schools.com/cpp/cpp_operators.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
