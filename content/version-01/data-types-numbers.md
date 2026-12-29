---
date: 2026-12-28T06:04:00+07:00
title: "c++ data types - numbers"
group: "c++"
sorts: 127
terms: "programing"
owner: ahmad baihaqi
description: "a guide to using numeric data types in the C++ programming language, covering `int`, `float`, and `double`, as well as the representation of scientific notation."
---

## General
Dalam bahasa pemrograman C++, tipe data numerik dibagi menjadi dua kelompok utama: **bilangan bulat (*integers*)** yang menggunakan tipe `int` (serta variannya), dan **bilangan desimal (*floating-point numbers*)** yang menggunakan tipe `float` atau `double`.

Pemilihan antara `int`, `float`, dan `double` bergantung pada kebutuhan program: gunakan `int` apabila data berupa angka utuh tanpa koma desimal (seperti jumlah barang atau tahun), sedangkan gunakan `float` atau `double` untuk angka yang memerlukan ketelitian desimal (seperti suhu, berat, atau perhitungan ilmiah). Pada umumnya, `double` lebih disarankan untuk perhitungan desimal karena memiliki tingkat presisi yang lebih tinggi dibandingkan `float`.

## Attribute
- **`int` (Integer)**: Menyimpan bilangan bulat positif atau negatif tanpa komponen desimal (contoh: `100`, `-25`). Umumnya berukuran **4 byte**.
- **`float` (Single Precision)**: Menyimpan angka desimal dengan ketelitian hingga sekitar **6–7 digit** desimal. Berukuran **4 byte** dan biasanya diakhiri huruf `f` pada nilai literal (contoh: `3.14f`).
- **`double` (Double Precision)**: Menyimpan angka desimal dengan ketelitian hingga sekitar **15 digit** desimal. Berukuran **8 byte** dan merupakan standar bawaan (*default*) untuk angka desimal di C++.
- **Scientific Numbers (`e` / `E`)**: Bilangan *floating-point* juga dapat ditulis dalam notasi ilmiah menggunakan huruf `e` atau `E` untuk merepresentasikan pangkat 10 (misal: `2e3` berarti $2 \times 10^3 = 2000$).
- **Arithmetic Support**: Seluruh tipe numerik mendukung operasi matematika dasar seperti penjumlahan (`+`), pengurangan (`-`), perkalian (`*`), dan pembagian (`/`).

## Example

### code snipet 1
Menggunakan tipe data `int` untuk menghitung selisih skor antara dua tim dalam pertandingan.
```cpp
#include <iostream>
using namespace std;

int main() {
  int skorTimA = 78;
  int skorTimB = 64;
  int selisih = skorTimA - skorTimB;

  cout << "Selisih skor pertandingan: " << selisih << " poin\n";
  return 0;
}
```

### code snipet 2
Menggunakan tipe data `float` untuk mengonversi suhu dari derajat Celsius ke Fahrenheit.
```cpp
#include <iostream>
using namespace std;

int main() {
  float celsius = 28.5f;
  float fahrenheit = (celsius * 9.0f / 5.0f) + 32.0f;

  cout << "Suhu dalam Fahrenheit: " << fahrenheit << " F\n";
  return 0;
}
```

### code snipet 3
Menggunakan tipe data `double` untuk menghitung rata-rata indeks prestasi atau nilai desimal yang memerlukan ketelitian lebih tinggi.
```cpp
#include <iostream>
using namespace std;

int main() {
  double nilai1 = 3.75;
  double nilai2 = 3.82;
  double nilai3 = 3.68;
  double rataRata = (nilai1 + nilai2 + nilai3) / 3.0;

  cout << "Rata-rata nilai: " << rataRata << "\n";
  return 0;
}
```

### code snipet 4
Menggunakan notasi ilmiah (*scientific numbers*) dengan huruf `e` dan `E` untuk menyimpan angka yang sangat besar atau sangat kecil.
```cpp
#include <iostream>
using namespace std;

int main() {
  float jarakMeter = 1.5e4f;      // 1.5 x 10^4 = 15000
  double massaGram = 4.2E-3;      // 4.2 x 10^-3 = 0.0042

  cout << "Jarak: " << jarakMeter << " meter\n";
  cout << "Massa: " << massaGram << " gram\n";
  return 0;
}
```

### code snipet 5
Menunjukkan perbedaan antara pembagian bilangan bulat (`int`) yang memotong koma desimal dengan pembagian bilangan desimal (`double`).
```cpp
#include <iostream>
using namespace std;

int main() {
  int bagiInt = 7 / 2;
  double bagiDouble = 7.0 / 2.0;

  cout << "Pembagian int (7 / 2)       : " << bagiInt << "\n";
  cout << "Pembagian double (7.0 / 2.0): " << bagiDouble << "\n";
  return 0;
}
```

## Security and Privacy
- **Integer Overflow Mitigation**: Jika nilai `int` melampaui batas maksimumnya (umumnya `2,147,483,647` pada sistem 32-bit *signed*), nilainya dapat berputar menjadi angka negatif (*undefined behavior*) yang berpotensi merusak logika keamanan atau perhitungan kuota.
- **Division by Zero**: Pastikan pembagi pada operasi numerik tidak pernah bernilai `0` (khususnya saat menggunakan input dinamis) karena dapat menyebabkan program berhenti paksa (*crash*).
- **Precision Loss**: Menghindari penggunaan `float` pada perhitungan sensitif seperti transaksi keuangan atau sistem navigasi; gunakan `double` atau representasi bilangan bulat terkecil (seperti rupiah/sen penuh) untuk akurasi yang terjamin.

## Technical Summary
- **IEEE 754 Standard**: Sebagian besar *compiler* C++ modern merepresentasikan `float` (32-bit) dan `double` (64-bit) menggunakan standar *floating-point* biner IEEE 754.
- **Integer Representation**: Bilangan bulat `int` disimpan menggunakan sistem biner *two's complement* untuk mendukung nilai positif dan negatif secara efisien.
- **Literal Suffixes**: Secara bawaan, angka desimal seperti `3.14` dianggap bertipe `double` oleh *compiler*. Menambahkan akhiran `f` (`3.14f`) memaksanya menjadi literal bertipe `float`.

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Numeric Types**: `int` (4 byte), `float` (4 byte, ~6–7 digit presisi), `double` (8 byte, ~15 digit presisi).
- **Scientific Notation**: Mendukung eksponen berbasis 10 menggunakan karakter `e` atau `E`.
- **Header Dependency**: Tidak memerlukan *header* khusus karena merupakan tipe data bawaan (*built-in types*).

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Mendukung `int`, `float`, `double`, dan notasi ilmiah `e`/`E`. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh dengan tambahan pemisah digit (`1'000'000`) sejak C++14. |
| **C (C89/C99/C11/C23)** | Didukung Penuh | Sintaks dan perilaku `int`, `float`, `double`, serta notasi ilmiah identik dengan C++. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama mengikuti standar IEEE 754 untuk tipe *floating-point*. |
| **Python (`int`, `float`) / Java** | Konsep Serupa | Java memiliki `int`, `float`, `double` yang sangat mirip; Python menggunakan `float` (setara `double`) secara bawaan. |

## Reference
- W3Schools. (n.d.). *C++ numeric data types*. https://www.w3schools.com/cpp/cpp_data_types_numeric.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
