DOKUMENTASI 7 c++ function overloading
---
date: 2026-12-30 14:32:00 +0700
title: c++ function overloading
group: c++
sorts: 7
terms: programming
owner: nauval putra din cavel
description: explanation and examples of function overloading in c++, allowing multiple functions to share the same name with different parameters.
---

## General

Dalam bahasa pemrograman C++, **function overloading** memungkinkan beberapa fungsi memiliki **nama yang sama** selama memiliki **parameter yang berbeda** (baik berbeda dalam jumlah parameter maupun tipe data parameternya).

Sebagai contoh, daripada mendefinisikan dua fungsi berbeda untuk menjumlahkan bilangan bulat (`plusFuncInt`) dan bilangan desimal (`plusFuncDouble`), kita cukup membuat dua fungsi bernama `plusFunc` dengan tipe parameter yang berbeda. Kompilator C++ akan secara otomatis memilih fungsi mana yang tepat untuk dipanggil berdasarkan argumen yang diberikan.

> **Catatan:** Dua fungsi tidak dapat di-*overload* jika hanya berbeda pada tipe nilai kembalian (*return type*) saja. Perbedaannya harus terletak pada daftar parameternya.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Polymorphism (*compile-time*), Function Signature, Parameters, Data Types
* **Tingkat Kesulitan:** Pemula hingga Menengah (Beginner – Intermediate)
* **Aturan Penting:** Fungsi yang di-*overload* harus memiliki perbedaan pada jumlah parameter, tipe data parameter, atau urutan tipe data parameternya.

## Example

### code snipet 1

Contoh dasar dari W3Schools: *overload* fungsi `plusFunc` untuk tipe data `int` dan `double`.

```cpp
#include <iostream>
using namespace std;

int plusFunc(int x, int y) {
  return x + y;
}

double plusFunc(double x, double y) {
  return x + y;
}

int main() {
  int myNum1 = plusFunc(8, 5);
  double myNum2 = plusFunc(4.3, 6.26);
  cout << "Int: " << myNum1 << "\n";
  cout << "Double: " << myNum2;
  return 0;
}

code snipet 2
Function overloading berdasarkan jumlah parameter yang berbeda (2 parameter vs 3 parameter).
#include <iostream>
using namespace std;

int plusFunc(int x, int y) {
  return x + y;
}

int plusFunc(int x, int y, int z) {
  return x + y + z;
}

int main() {
  cout << "2 angka: " << plusFunc(5, 10) << "\n";
  cout << "3 angka: " << plusFunc(5, 10, 15) << "\n";
  return 0;
}

code snipet 3
Function overloading untuk menampilkan berbagai tipe data (int, double, dan string) menggunakan satu nama fungsi printValue.
#include <iostream>
#include <string>
using namespace std;

void printValue(int x) {
  cout << "Integer: " << x << "\n";
}

void printValue(double x) {
  cout << "Double: " << x << "\n";
}

void printValue(string x) {
  cout << "String: " << x << "\n";
}

int main() {
  printValue(42);
  printValue(3.14);
  printValue("Halo C++");
  return 0;
}

code snipet 4
Function overloading berdasarkan urutan tipe parameter yang berbeda.
#include <iostream>
#include <string>
using namespace std;

void showInfo(string nama, int umur) {
  cout << nama << " berusia " << umur << " tahun.\n";
}

void showInfo(int umur, string nama) {
  cout << "Umur " << umur << " tahun: " << nama << ".\n";
}

int main() {
  showInfo("Budi", 20);
  showInfo(22, "Siti");
  return 0;
}

code snipet 5
Contoh kasus nyata: menghitung luas berbagai bangun datar menggunakan satu nama fungsi hitungLuas (persegi dan persegi panjang).
#include <iostream>
using namespace std;

// Luas persegi
int hitungLuas(int sisi) {
  return sisi * sisi;
}

// Luas persegi panjang
int hitungLuas(int panjang, int lebar) {
  return panjang * lebar;
}

int main() {
  cout << "Luas persegi (sisi 5): " << hitungLuas(5) << "\n";
  cout << "Luas persegi panjang (5x10): " << hitungLuas(5, 10) << "\n";
  return 0;
}

Security and Privacy
Konsep function overloading tidak memiliki dampak langsung terhadap keamanan atau privasi karena proses pemilihan fungsi terjadi sepenuhnya pada waktu kompilasi (compile-time). Namun, pengembang perlu berhati-hati agar tidak terjadi ambiguity error (kompilator bingung memilih fungsi mana yang dipanggil akibat konversi tipe implisit) yang dapat membuat kode gagal dikompilasi atau memanggil logika yang tidak diinginkan.
Technical Summary
 * Function overloading merupakan bentuk polimorfisme statis (compile-time polymorphism).
 * Kompilator C++ menggunakan teknik name mangling di balik layar untuk membedakan nama fungsi yang sama berdasarkan daftar tipe parameternya.
 * Overload tidak berlaku jika fungsi hanya dibedakan dari tipe kembaliannya (return type).
Spesifications
 * Standar Bahasa: Didukung di semua standar C++ (mulai dari C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> jika menggunakan parameter bertipe string).
Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh function overloading |
| Clang | Kompatibel | Mendukung penuh function overloading |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh function overloading |
| Bahasa C | Tidak Kompatibel | Bahasa C standar tidak mendukung function overloading |
Reference
 * W3Schools – C++ Function Overloading: https://www.w3schools.com/cpp/cpp_function_overloading.asp

Ketik **lanjut** untuk **DOKUMENTASI 8 *c++ scope***.

