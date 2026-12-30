DOKUMENTASI 6 c++ function parameters - real-life example
---
date: 2026-12-30 14:31:00 +0700
title: c++ function parameters - real-life example
group: c++
sorts: 6
terms: programming
owner: nauval putra din cavel
description: real-life example of using function parameters in c++ to convert fahrenheit to celsius.
---

## General

Dalam pemrograman C++, **parameter fungsi** memungkinkan kita meneruskan data (nilai) ke dalam sebuah fungsi agar dapat diproses secara dinamis. Pada contoh kasus nyata (*real-life example*) dari W3Schools, parameter fungsi digunakan untuk membuat sebuah program konverter suhu yang mengubah nilai dari **Fahrenheit** ke **Celsius**.

Dengan menggunakan fungsi `toCelsius(float fahrenheit)`, kita tidak perlu menulis ulang rumus konversi suhu setiap kali ingin menghitung nilai baru. Cukup panggil fungsi tersebut dan masukkan angka suhu Fahrenheit sebagai argumen.

Rumus konversi yang digunakan adalah:
`(5.0 / 9.0) * (fahrenheit - 32.0)`

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Function, Parameter, Argument, Return Value (`float`)
* **Tipe Data:** `float` (bilangan desimal untuk hasil perhitungan suhu yang akurat)
* **Tingkat Kesulitan:** Pemula (Beginner)
* **Catatan:** Menggunakan `5.0 / 9.0` (bukan `5 / 9`) agar pembagian dilakukan dalam tipe data *floating-point*, bukan pembagian bilangan bulat (*integer division*) yang akan menghasilkan nilai `0`.

## Example

### code snipet 1

Contoh dasar dari W3Schools: fungsi untuk mengonversi suhu Fahrenheit ke Celsius.

```cpp
#include <iostream>
using namespace std;

// Fungsi untuk mengubah Fahrenheit ke Celsius
float toCelsius(float fahrenheit) {
  return (5.0 / 9.0) * (fahrenheit - 32.0);
}

int main() {
  // Menentukan nilai Fahrenheit
  float f_value = 98.8;

  // Memanggil fungsi dengan nilai Fahrenheit sebagai argumen
  float result = toCelsius(f_value);

  // Menampilkan nilai Fahrenheit
  cout << "Fahrenheit: " << f_value << "\n";

  // Menampilkan hasil konversi
  cout << "Convert Fahrenheit to Celsius: " << result << "\n";

  return 0;
}

code snipet 2
Memanggil fungsi toCelsius secara langsung di dalam cout dengan berbagai nilai tanpa menyimpan ke variabel terlebih dahulu.
#include <iostream>
using namespace std;

float toCelsius(float fahrenheit) {
  return (5.0 / 9.0) * (fahrenheit - 32.0);
}

int main() {
  cout << "0 F = " << toCelsius(0) << " C\n";
  cout << "32 F = " << toCelsius(32) << " C\n";
  cout << "100 F = " << toCelsius(100) << " C\n";
  return 0;
}

code snipet 3
Menerima input suhu Fahrenheit dari pengguna melalui cin lalu meneruskannya sebagai parameter.
#include <iostream>
using namespace std;

float toCelsius(float fahrenheit) {
  return (5.0 / 9.0) * (fahrenheit - 32.0);
}

int main() {
  float suhuF;
  cout << "Masukkan suhu dalam Fahrenheit: ";
  cin >> suhuF;

  cout << "Suhu dalam Celsius: " << toCelsius(suhuF) << " C\n";
  return 0;
}

code snipet 4
Menggunakan perulangan (loop) untuk menampilkan tabel konversi suhu menggunakan fungsi berparameter.
#include <iostream>
using namespace std;

float toCelsius(float fahrenheit) {
  return (5.0 / 9.0) * (fahrenheit - 32.0);
}

int main() {
  for (int f = 32; f <= 212; f += 30) {
    cout << f << " F = " << toCelsius(f) << " C\n";
  }
  return 0;
}

code snipet 5
Contoh pengembangan menggunakan lebih dari satu parameter: memilih arah konversi satuan suhu melalui parameter kedua.
#include <iostream>
using namespace std;

float konversiSuhu(float nilai, char dariSatuan) {
  if (dariSatuan == 'F' || dariSatuan == 'f') {
    return (5.0 / 9.0) * (nilai - 32.0);
  } else {
    return (nilai * 9.0 / 5.0) + 32.0;
  }
}

int main() {
  cout << "98.8 F ke C: " << konversiSuhu(98.8, 'F') << "\n";
  cout << "37 C ke F: " << konversiSuhu(37, 'C') << "\n";
  return 0;
}

Security and Privacy
Konsep parameter fungsi pada contoh ini tidak memiliki dampak langsung terhadap keamanan atau privasi karena hanya memproses angka sederhana secara lokal di memori. Namun, dalam pengembangan aplikasi nyata (seperti pada code snipet 3), input dari pengguna melalui cin sebaiknya divalidasi untuk mencegah kesalahan tipe data atau perilaku program yang tidak terduga (misalnya jika pengguna memasukkan huruf, bukan angka).
Technical Summary
 * Fungsi toCelsius menerima satu parameter bertipe float dan mengembalikan satu nilai bertipe float (pass-by-value).
 * Salinan nilai f_value dikirim ke parameter fahrenheit, sehingga variabel asli di dalam main() tidak ikut berubah.
 * Penggunaan literal 5.0 dan 9.0 memaksa kompilator melakukan operasi floating-point division.
Spesifications
 * Standar Bahasa: Kompatibel dengan semua standar C++ (C++98, C++11, C++14, C++17, C++20, C++23).
 * Header Wajib: <iostream> untuk operasi input/output standar (cout dan cin).
Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Berjalan di Linux, macOS, dan Windows (MinGW) |
| Clang | Kompatibel | Mendukung penuh sintaks dasar fungsi dan float |
| MSVC (Visual Studio) | Kompatibel | Berjalan tanpa perubahan kode |
| C Standard Library | Perlu Penyesuaian | C menggunakan printf/scanf alih-alih cout/cin |
Reference
 * W3Schools – C++ Function Parameters Real-Life Example: https://www.w3schools.com/cpp/cpp_function_param_examples.asp
 * W3Schools – C++ Functions: https://www.w3schools.com/cpp/cpp_functions.asp

