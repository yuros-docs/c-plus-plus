---
date: 2026-12-28T05:59:00+07:00
title: "c++ data types - basic data types"
group: "c++"
sorts: 126
terms: "programing"
owner: ahmad baihaqi
description: "an introduction to basic data types in the C++ programming language—such as int, float, double, char, bool, and string—including their memory size and usage."
---

## General
Dalam bahasa pemrograman C++, setiap variabel wajib memiliki tipe data yang jelas untuk menentukan **jenis nilai** yang dapat disimpan serta **seberapa besar memori** yang dialokasikan oleh komputer. Tipe data dasar (*basic data types*) merupakan fondasi utama dalam C++ untuk mengolah angka bulat, angka desimal, karakter tunggal, nilai logika (*true/false*), hingga teks.

Pemilihan tipe data yang tepat tidak hanya membuat program berjalan sesuai logika, tetapi juga membantu mengoptimalkan penggunaan memori dan mencegah kesalahan perhitungan seperti pemotongan angka desimal atau *overflow*.

## Attribute
- **`int` (Integer)**: Menyimpan bilangan bulat (tanpa koma desimal), baik positif, negatif, maupun nol. Umumnya berukuran **4 byte** (2 atau 4 byte tergantung arsitektur).
- **`float`**: Menyimpan bilangan pecahan/desimal dengan presisi tunggal (*single precision*, sekitar 6–7 digit desimal). Berukuran **4 byte**.
- **`double`**: Menyimpan bilangan pecahan/desimal dengan presisi ganda (*double precision*, sekitar 15 digit desimal). Berukuran **8 byte**.
- **`boolean` (`bool`)**: Menyimpan nilai kebenaran logika, yaitu `true` (1) atau `false` (0). Berukuran **1 byte**.
- **`char` (Character)**: Menyimpan satu karakter tunggal (huruf, angka, atau simbol) yang diapit tanda kutip tunggal (`'A'`). Berukuran **1 byte**.
- **`string`**: Menyimpan rangkaian karakter (teks) yang diapit tanda kutip ganda (`"Halo"`). Bukan tipe primitif murni, melainkan bagian dari *standard library* (`<string>`).

## Example

### code snipet 1
Mendeklarasikan dan menampilkan beberapa tipe data dasar sekaligus untuk merepresentasikan informasi sebuah buku.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  int jumlahHalaman = 240;
  double hargaBuku = 85500.50;
  char kodeRak = 'C';
  bool tersedia = true;
  string judul = "Algoritma dan Pemrograman";

  cout << "Judul     : " << judul << "\n";
  cout << "Halaman   : " << jumlahHalaman << "\n";
  cout << "Harga     : Rp" << hargaBuku << "\n";
  cout << "Kode Rak  : " << kodeRak << "\n";
  cout << "Tersedia  : " << tersedia << "\n";
  return 0;
}
```

### code snipet 2
Menunjukkan perbedaan antara `float` dan `double` saat menyimpan hasil pembagian desimal yang panjang.
```cpp
#include <iostream>
using namespace std;

int main() {
  float nilaiFloat = 10.0f / 3.0f;
  double nilaiDouble = 10.0 / 3.0;

  cout << "Hasil float  : " << nilaiFloat << "\n";
  cout << "Hasil double : " << nilaiDouble << "\n";
  return 0;
}
```

### code snipet 3
Menggunakan operator `sizeof()` untuk melihat ukuran memori (dalam satuan byte) dari masing-masing tipe data dasar.
```cpp
#include <iostream>
using namespace std;

int main() {
  cout << "Ukuran int    : " << sizeof(int) << " byte\n";
  cout << "Ukuran float  : " << sizeof(float) << " byte\n";
  cout << "Ukuran double : " << sizeof(double) << " byte\n";
  cout << "Ukuran char   : " << sizeof(char) << " byte\n";
  cout << "Ukuran bool   : " << sizeof(bool) << " byte\n";
  return 0;
}
```

### code snipet 4
Memanfaatkan tipe data `bool` untuk menyimpan status hasil pengecekan kondisi sederhana.
```cpp
#include <iostream>
using namespace std;

int main() {
  int nilaiUjian = 82;
  bool lulus = (nilaiUjian >= 75);

  cout << "Nilai ujian : " << nilaiUjian << "\n";
  cout << "Status lulus (1=Ya, 0=Tidak): " << lulus << "\n";
  return 0;
}
```

### code snipet 5
Menggunakan tipe data `char` dengan nilai kode ASCII untuk menampilkan karakter huruf tertentu.
```cpp
#include <iostream>
using namespace std;

int main() {
  char hurufAwal = 'U';
  char dariAscii = 66; // Kode ASCII untuk huruf 'B'

  cout << "Huruf langsung : " << hurufAwal << "\n";
  cout << "Dari ASCII 66  : " << dariAscii << "\n";
  return 0;
}
```

## Security and Privacy
- **Preventing Integer Overflow**: Memilih tipe data bilangan bulat yang terlalu kecil untuk menampung angka besar (seperti ID transaksi atau populasi) dapat menyebabkan *overflow* yang mengubah angka positif menjadi negatif dan merusak logika keamanan program.
- **Floating-Point Precision Risk**: Jangan gunakan `float` atau `double` untuk perhitungan keuangan yang membutuhkan ketepatan absolut karena adanya risiko pembulatan biner (*floating-point rounding error*). Gunakan tipe bilangan bulat (misal dalam satuan rupiah/sen penuh).
- **Type Safety**: Sifat *statically typed* pada C++ membantu mencegah pencampuran tipe data berbahaya saat waktu kompilasi (*compile-time*).

## Technical Summary
- **Static Typing**: C++ adalah bahasa *statically typed*, artinya tipe data setiap variabel harus diketahui oleh *compiler* sebelum program dijalankan dan tidak dapat diubah selama *runtime*.
- **Platform-Dependent Sizes**: Ukuran tipe data seperti `int` tidak dijamin selalu sama di setiap perangkat keras, sehingga operator `sizeof()` disediakan untuk mengecek ukuran pastinya di sistem yang digunakan.
- **Boolean Internal Representation**: Di dalam memori, tipe `bool` disimpan sebagai nilai numerik `0` (untuk `false`) dan `1` (untuk `true`).

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Primitive Types**: `int`, `float`, `double`, `char`, `bool`.
- **Standard Library String**: `std::string` (membutuhkan `#include <string>`).
- **Inspection Operator**: `sizeof(type)` untuk memeriksa alokasi ukuran byte di memori.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Seluruh tipe data dasar (`int`, `float`, `double`, `char`, `bool`, `std::string`) didukung. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh dengan tambahan *fixed-width integer* (`<cstdint>`) dan kata kunci `auto`. |
| **C (C89/C99/C11/C23)** | Didukung Sebagian | Mendukung `int`, `float`, `double`, `char`. Tipe `bool` butuh `<stdbool.h>` (sebelum C23) dan tidak ada `std::string`. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama C++ mendukung tipe data dasar sesuai standar ISO. |
| **Python / JavaScript** | Konsep Berbeda | Bahasa dinamis (*dynamically typed*) tidak mengharuskan penulisan tipe data secara eksplisit saat deklarasi. |

## Reference
- W3Schools. (n.d.). *C++ data types*. https://www.w3schools.com/cpp/cpp_data_types.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
