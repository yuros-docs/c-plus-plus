---
date: 2026-12-28T06:26:00+07:00
title: "c++ data types - characters"
group: "c++"
sorts: 130
terms: "programing"
owner: ahmad baihaqi
description: "a guide on using the character (char) data type in the C++ programming language to store a single character and its corresponding ASCII code."
---

## General
Dalam bahasa pemrograman C++, tipe data **`char`** digunakan untuk menyimpan **satu karakter tunggal** (*single character*), seperti huruf, angka tunggal, atau simbol tanda baca. Nilai karakter dalam C++ wajib diapit oleh **tanda kutip tunggal** (`'A'`, `'b'`, `'7'`, `'%'`), berbeda dengan `string` yang menggunakan tanda kutip ganda.

Selain menuliskan karakter secara langsung, kamu juga dapat mengisi variabel `char` menggunakan nilai numerik berdasarkan tabel **ASCII** (*American Standard Code for Information Interchange*). Misalnya, angka `65` akan diterjemahkan sebagai huruf `'A'`.

## Attribute
- **Keyword (`char`)**: Tipe data primitif untuk menyimpan karakter tunggal.
- **Single Quote Syntax**: Nilai literal karakter wajib menggunakan tanda kutip tunggal (`'x'`). Menggunakan tanda kutip ganda (`"x"`) akan menyebabkan *compilation error* karena dianggap sebagai *string literal*.
- **Memory Size**: Berukuran tetap **1 byte** (8 bit), cukup untuk menyimpan 256 kombinasi nilai karakter dasar/ASCII.
- **ASCII Integration**: Di dalam memori komputer, setiap karakter sebenarnya disimpan sebagai angka bulat (integer kecil) yang sesuai dengan kode ASCII-nya.
- **Arithmetic Capable**: Karena berbasis nilai numerik ASCII, variabel `char` dapat ditambahkan atau dikurangi (misal: `'A' + 1` menghasilkan `'B'`).

## Example

### code snipet 1
Menyimpan dan menampilkan satu huruf sebagai kode predikat atau nilai akhir mata kuliah.
```cpp
#include <iostream>
using namespace std;

int main() {
  char grade = 'A';
  cout << "Predikat nilai mata kuliah: " << grade << "\n";
  return 0;
}
```

### code snipet 2
Menggunakan nilai numerik ASCII untuk menghasilkan dan menampilkan beberapa simbol atau huruf secara berurutan.
```cpp
#include <iostream>
using namespace std;

int main() {
  char simbol1 = 35; // '#'
  char simbol2 = 64; // '@'
  char huruf = 85;   // 'U'

  cout << "Simbol pagar : " << simbol1 << "\n";
  cout << "Simbol at    : " << simbol2 << "\n";
  cout << "Huruf U      : " << huruf << "\n";
  return 0;
}
```

### code snipet 3
Menerima input satu karakter dari pengguna untuk memilih kode rak buku di perpustakaan.
```cpp
#include <iostream>
using namespace std;

int main() {
  char kodeRak;
  cout << "Masukkan kode rak buku (A/B/C/D): ";
  cin >> kodeRak;

  cout << "Buku berada di rak: " << kodeRak << "\n";
  return 0;
}
```

### code snipet 4
Melakukan operasi aritmatika sederhana pada `char` untuk menggeser huruf ke urutan berikutnya di alfabet.
```cpp
#include <iostream>
using namespace std;

int main() {
  char hurufAwal = 'M';
  char hurufBerikutnya = hurufAwal + 1;

  cout << "Huruf awal       : " << hurufAwal << "\n";
  cout << "Huruf berikutnya : " << hurufBerikutnya << "\n";
  return 0;
}
```

### code snipet 5
Mengonversi sebuah karakter menjadi angka kode ASCII-nya menggunakan *type casting* `int()`.
```cpp
#include <iostream>
using namespace std;

int main() {
  char karakter = 'z';
  int kodeAscii = int(karakter);

  cout << "Karakter   : " << karakter << "\n";
  cout << "Kode ASCII : " << kodeAscii << "\n";
  return 0;
}
```

## Security and Privacy
- **Encoding & Input Validation**: Saat menerima input `char` dari pengguna, pastikan untuk memvalidasi apakah karakter berada dalam rentang yang diizinkan (misalnya hanya `'A'`–`'Z'`) guna mencegah input karakter kontrol yang tidak diinginkan.
- **Avoid Signed/Unsigned Pitfalls**: Pada sebagian sistem, `char` bersifat *signed* (rentang -128 hingga 127), sementara pada sistem lain bisa *unsigned* (0 hingga 255). Mengonversi karakter non-ASCII secara sembarangan dapat menghasilkan nilai negatif yang mengganggu logika program.
- **Single-Byte Limitation**: `char` hanya menyimpan 1 byte sehingga tidak aman digunakan secara langsung untuk karakter Unicode multi-byte (seperti emoji atau huruf non-Latin) tanpa pustaka penanganan teks khusus seperti UTF-8.

## Technical Summary
- **Internal Representation**: Nilai `char` disimpan sebagai bilangan bulat 8-bit. Ketika dikirim ke `std::cout`, objek tersebut memformatnya sebagai karakter yang dapat dibaca manusia berdasarkan tabel ASCII.
- **Escape Sequences**: Karakter khusus yang sulit diketik langsung dapat disimpan ke dalam `char` menggunakan *escape sequence* seperti `'\n'` (baris baru), `'\t'` (tab), atau `'\''` (tanda kutip tunggal).
- **Character Variants**: Selain `char`, C++ menyediakan tipe karakter lebar seperti `wchar_t`, `char16_t`, dan `char32_t` (serta `char8_t` sejak C++20) untuk mendukung pengkodean karakter internasional.

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Keyword**: `char` (tipe data *built-in*).
- **Memory Size**: 1 byte (8 bit).
- **Literal Delimiter**: Tanda kutip tunggal (`'...'`).
- **Header Dependency**: Tidak memerlukan *header* khusus (`<iostream>` hanya diperlukan untuk `cout`/`cin`).

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Mendukung `char`, kode ASCII, dan *escape sequence*. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh dengan tambahan dukungan Unicode (`char8_t`, `char16_t`, `char32_t`). |
| **C (C89/C99/C11/C23)** | Didukung Penuh | Sintaks, ukuran 1 byte, dan representasi ASCII identik dengan C++. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama C++ mendukung `char` secara seragam. |
| **Python / JavaScript** | Konsep Berbeda | Tidak memiliki tipe primitif karakter tunggal terpisah; satu huruf diperlakukan sebagai `string` dengan panjang 1. |

## Reference
- W3Schools. (n.d.). *C++ character data types*. https://www.w3schools.com/cpp/cpp_data_types_char.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
