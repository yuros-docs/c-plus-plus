---
date: 2026-12-30T14:33:00+07:00
title: c++ scope
group: c++
sorts: 8
terms: programming
owner: nauval putra din cavel
description: explanation and examples of variable scope in c++, covering local scope, global scope, and naming conflicts.
---

## General

Dalam pemrograman C++, variabel hanya dapat diakses di dalam wilayah tempat variabel tersebut dibuat. Wilayah inilah yang disebut dengan **scope** (ruang lingkup).

Ada dua jenis utama *scope* dalam C++:
1. **Local Scope:** Variabel yang dibuat di dalam sebuah fungsi (atau blok kode `{}`) hanya dapat digunakan di dalam fungsi atau blok tersebut.
2. **Global Scope:** Variabel yang dibuat di luar semua fungsi disebut variabel global dan dapat diakses dari mana saja, baik dari dalam fungsi maupun di luar fungsi.

Jika kamu membuat dua variabel dengan nama yang sama—satu di dalam fungsi (lokal) dan satu di luar fungsi (global)—C++ akan menganggap keduanya sebagai dua variabel yang terpisah. Di dalam fungsi, variabel lokal akan diutamakan daripada variabel global (*shadowing*).

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Local Scope, Global Scope, Variable Shadowing, Block Scope
* **Tingkat Kesulitan:** Pemula (Beginner)
* **Rekomendasi Praktik Terbaik:** Sebisa mungkin hindari penggunaan variabel global yang berlebihan karena dapat membuat kode sulit dilacak dan rentan terhadap perubahan nilai yang tidak disengaja.

## Example

### code snipet 1

Contoh dasar **Local Scope**: variabel `x` dibuat di dalam `myFunction()` sehingga hanya bisa diakses di sana.

```cpp
#include <iostream>
using namespace std;

void myFunction() {
  // Variabel lokal milik myFunction()
  int x = 5;
  cout << x;
}

int main() {
  myFunction();
  return 0;
}
```
### code snipet 2
```cpp
Contoh dasar Global Scope: variabel x dibuat di luar semua fungsi sehingga bisa diakses dari myFunction() maupun main().
#include <iostream>
using namespace std;

// Variabel global
int x = 5;

void myFunction() {
  // Bisa menggunakan x di sini
  cout << x << "\n";
}

int main() {
  myFunction();
  // Juga bisa menggunakan x di sini
  cout << x;
  return 0;
}
```
### code snipet 3
```cpp
Penamaan Variabel yang Sama (Shadowing): variabel lokal x di dalam fungsi tidak mengubah nilai variabel global x.
#include <iostream>
using namespace std;

// Variabel global
int x = 5;

void myFunction() {
  // Variabel lokal dengan nama yang sama
  int x = 22;
  cout << x << "\n"; // Mencetak 22
}

int main() {
  myFunction();
  cout << x; // Mencetak 5
  return 0;
}
```
### code snipet 4
```cpp
Mengubah nilai variabel global dari dalam sebuah fungsi.
#include <iostream>
using namespace std;

int x = 5;

void myFunction() {
  cout << ++x << "\n"; // Menaikkan nilai x global menjadi 6 dan mencetaknya
}

int main() {
  myFunction();
  cout << x; // Mencetak 6 (nilai global sudah berubah)
  return 0;
}
```
### code snipet 5
```cpp
Contoh Block Scope: variabel yang dideklarasikan di dalam blok if hanya hidup di dalam blok kurung kurawal tersebut.
#include <iostream>
using namespace std;

int main() {
  int angka = 10;

  if (angka > 5) {
    int pesan = 100; // Hanya berlaku di dalam blok if
    cout << "Di dalam if: " << pesan << "\n";
  }

  cout << "Di luar if: " << angka << "\n";
  return 0;
}
```
## Security and Privacy
Penggunaan variabel global dapat menimbulkan risiko pada keamanan dan kestabilan aplikasi berskala besar karena bagian mana pun dari program dapat memodifikasi nilainya secara tidak sengaja (atau dieksploitasi oleh modul lain). Menggunakan local scope membantu menjaga enkapsulasi data dan meminimalkan efek samping (side effects).
## Technical Summary
 * Variabel lokal dialokasikan di memori stack dan otomatis dihapus saat fungsi atau blok berakhir.
 * Variabel global dialokasikan di area memori statis (static storage duration) dan bertahan selama program berjalan.
 * Operator :: (scope resolution operator) dapat digunakan di C++ untuk mengakses variabel global jika terdapat variabel lokal dengan nama yang sama.
## Spesifications
 * Standar Bahasa: Didukung di semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> untuk operasi input/output standar.
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh local, global, dan block scope |
| Clang | Kompatibel | Mendukung penuh local, global, dan block scope |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh local, global, dan block scope |
| Bahasa C | Kompatibel | Konsep local dan global scope serupa (tanpa operator ::) |
## Reference
 * W3Schools. (n.d.). C++ scope. https://www.w3schools.com/cpp/cpp_scope.asp


