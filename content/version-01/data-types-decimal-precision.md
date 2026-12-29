---
date: 2026-12-28T06:12:00+07:00
title: "c++ data types - decimal precision"
group: "c++"
sorts: 128
terms: "programing"
owner: ahmad baihaqi
description: "a guide on how to set the precision of floating-point numbers in C++ output using the `fixed` and `setprecision()` manipulators from the `<iomanip>` header."
---

## General
Secara bawaan (*default*), ketika kamu menampilkan angka desimal (*floating-point*) seperti `float` atau `double` menggunakan `cout` di C++, program hanya akan menampilkan maksimal **6 digit signifikan** (sering kali membulatkan atau memotong angka di belakang koma). Hal ini terkadang kurang sesuai untuk kebutuhan tertentu, seperti menampilkan harga mata uang yang selalu butuh 2 angka di belakang koma, atau hasil pengukuran ilmiah yang membutuhkan banyak angka desimal.

Untuk mengontrol jumlah digit di belakang koma secara tepat, C++ menyediakan manipulator **`fixed`** dan **`setprecision(n)`** yang terdapat di dalam *header* **`<iomanip>`**.

## Attribute
- **Header (`<iomanip>`)**: Pustaka standar (*Input/Output Manipulators*) yang wajib disertakan untuk menggunakan `setprecision()`.
- **`fixed`**: Manipulator aliran (*stream manipulator*) yang memaksa angka desimal ditampilkan dalam notasi desimal biasa (bukan notasi ilmiah seperti `1.23e+05`).
- **`setprecision(n)`**: Ketika dikombinasikan dengan `fixed`, parameter `n` menentukan secara pasti **jumlah digit di belakang koma** yang akan ditampilkan.
- **Persistent State**: Pengaturan `fixed` dan `setprecision(n)` bersifat melekat pada `cout`, artinya akan terus berlaku untuk semua keluaran angka desimal berikutnya sampai diubah kembali.
- **Automatic Rounding**: Nilai desimal yang melebihi batas presisi akan dibulatkan secara otomatis saat ditampilkan (tidak mengubah nilai asli di dalam variabel).

## Example

### code snipet 1
Menampilkan harga barang dengan tepat 2 angka di belakang koma (format standar mata uang).
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
  double totalBelanja = 125000.5;
  cout << fixed << setprecision(2);

  cout << "Total belanja: Rp" << totalBelanja << "\n";
  return 0;
}
```

### code snipet 2
Membandingkan keluaran satu angka desimal yang sama dalam berbagai tingkat presisi (0, 2, dan 4 angka di belakang koma).
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
  double hasilUkur = 12.34567;

  cout << "Default     : " << hasilUkur << "\n";
  cout << fixed;
  cout << "Presisi 0   : " << setprecision(0) << hasilUkur << "\n";
  cout << "Presisi 2   : " << setprecision(2) << hasilUkur << "\n";
  cout << "Presisi 4   : " << setprecision(4) << hasilUkur << "\n";
  return 0;
}
```

### code snipet 3
Menghitung dan menampilkan persentase kehadiran dengan 1 angka di belakang koma.
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
  double hadir = 13.0;
  double totalPertemuan = 16.0;
  double persentase = (hadir / totalPertemuan) * 100.0;

  cout << fixed << setprecision(1);
  cout << "Persentase kehadiran: " << persentase << "%\n";
  return 0;
}
```

### code snipet 4
Menampilkan nilai konversi satuan jarak (kilometer ke mil) dengan presisi 3 angka di belakang koma.
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
  double jarakKm = 42.195;
  double faktorKonversi = 0.621371;
  double jarakMil = jarakKm * faktorKonversi;

  cout << fixed << setprecision(3);
  cout << "Jarak dalam mil: " << jarakMil << " mi\n";
  return 0;
}
```

### code snipet 5
Menggunakan `double` untuk menampilkan banyak angka desimal (hingga 10 digit) dibanding `float` yang mulai kehilangan ketelitian setelah 6–7 digit.
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
  float nilaiFloat = 3.1415926535f;
  double nilaiDouble = 3.1415926535;

  cout << fixed << setprecision(10);
  cout << "float  : " << nilaiFloat << "\n";
  cout << "double : " << nilaiDouble << "\n";
  return 0;
}
```

## Security and Privacy
- **Display vs. Stored Value Integrity**: Manipulator `setprecision()` hanya mengubah **tampilan output** di layar, bukan nilai asli di dalam memori. Pada sistem keuangan, mengandalkan pembulatan tampilan saja dapat menyebabkan selisih perhitungan total (akumulasi pembulatan).
- **Precision Loss Risk**: Menampilkan `float` dengan `setprecision(15)` akan memunculkan digit acak/tidak akurat setelah digit ke-7 karena keterbatasan kapasitas penyimpanan biner 32-bit.
- **Avoid Misleading Outputs**: Pastikan jumlah angka di belakang koma yang ditampilkan sesuai dengan tingkat ketelitian instrumen atau aturan bisnis agar tidak memberikan informasi yang menyesatkan kepada pengguna.

## Technical Summary
- **Manipulator Behavior**: Tanpa `fixed`, `setprecision(n)` mengatur **jumlah total digit signifikan** (baik di depan maupun di belakang koma). Dengan `fixed`, `n` hanya menghitung digit **di belakang titik desimal**.
- **Rounding Mode**: Secara bawaan, C++ menggunakan pembulatan ke nilai terdekat (*round-to-nearest*) saat memformat output melalui `std::cout`.
- **Stream Flags**: `std::fixed` mengatur *flag* `std::ios_base::fixed` pada objek `cout` dan dapat dikembalikan ke kondisi awal menggunakan `cout.unsetf(ios_base::fixed)` atau `defaultfloat` (C++11 ke atas).

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Required Header**: `<iomanip>` (untuk `setprecision`) dan `<iostream>` (untuk `cout` dan `fixed`).
- **Key Manipulators**: `std::fixed`, `std::setprecision(int n)`, `std::defaultfloat` (C++11+).
- **Supported Types**: `float`, `double`, dan `long double`.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Mendukung `fixed` dan `setprecision()` dari `<iomanip>`. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Mendukung tambahan `defaultfloat`, `hexfloat`, serta `std::format` (mulai C++20). |
| **C (C89/C99/C11/C23)** | Tidak Didukung Langsung | Bahasa C menggunakan *format specifier* `%.2f` di dalam fungsi `printf()`. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama C++ mendukung manipulator `<iomanip>` secara seragam. |
| **Python / Java** | Konsep Serupa | Python menggunakan f-string (`f"{x:.2f}"`), sedangkan Java menggunakan `System.out.printf("%.2f", x)`. |

## Reference
- W3Schools. (n.d.). *C++ decimal precision*. https://www.w3schools.com/cpp/cpp_data_types_dec.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
