---
date: 2026-12-30T14:30:00+07:00
title: c++ function parameters - pass structures
group: c++
sorts: 5
terms: programming
owner: nauval putra din cavel
description: explanation and examples of passing structures (struct) to functions by value and by reference in c++.
---

## General

Di dalam C++, kita juga dapat meneruskan sebuah **structure (`struct`)** ke dalam fungsi sebagai parameter. Hal ini sangat berguna ketika kita ingin mengelompokkan beberapa data yang saling berkaitan (seperti merek dan tahun mobil, atau nama dan umur mahasiswa) lalu mengolahnya di dalam satu fungsi tanpa harus mengirimkannya satu per satu sebagai parameter terpisah.

Sebuah `struct` dapat diteruskan dengan dua cara utama:
1. **Pass by value:** Fungsi menerima salinan dari `struct`, sehingga perubahan di dalam fungsi tidak memengaruhi data asli.
2. **Pass by reference (`&`):** Fungsi merujuk langsung ke `struct` asli di memori, sehingga hemat memori dan perubahan di dalam fungsi akan ikut mengubah data asli.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Structures (`struct`), Pass by Value, Pass by Reference (`&`), `const` Reference
* **Tingkat Kesulitan:** Pemula hingga Menengah (Beginner – Intermediate)
* **Catatan:** Gunakan `const StructName&` ketika fungsi hanya perlu membaca isi `struct` berukuran besar agar lebih efisien dan aman dari perubahan yang tidak disengaja.

## Example

### code snipet 1

Contoh dasar dari W3Schools: meneruskan `struct Car` ke dalam fungsi `myFunction` (*pass by value*).

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Car {
  string brand;
  int year;
};

void myFunction(Car c) {
  cout << "Brand: " << c.brand << ", Year: " << c.year << "\n";
}

int main() {
  Car myCar = {"Toyota", 2020};
  myFunction(myCar);
  return 0;
}
```
### code snipet 2
Mengubah nilai anggota struct di dalam fungsi menggunakan pass by reference (&).
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Car {
  string brand;
  int year;
};

void updateYear(Car &c, int newYear) {
  c.year = newYear;
}

int main() {
  Car myCar = {"Honda", 2018};
  updateYear(myCar, 2024);
  cout << myCar.brand << " (" << myCar.year << ")\n";
  return 0;
}
```
### code snipet 3
Menggunakan const reference (const Struct&) untuk membaca data tanpa menyalin objek dan mencegah modifikasi.
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student {
  string name;
  double gpa;
};

void printStudent(const Student &s) {
  cout << "Nama: " << s.name << " | IPK: " << s.gpa << "\n";
}

int main() {
  Student s1 = {"Nauval", 3.85};
  printStudent(s1);
  return 0;
}
```
### code snipet 4
Mengembalikan sebuah struct sebagai nilai kembalian (return value) dari fungsi.
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Point {
  int x;
  int y;
};

Point makePoint(int xVal, int yVal) {
  Point p = {xVal, yVal};
  return p;
}

int main() {
  Point pt = makePoint(10, 20);
  cout << "Titik: (" << pt.x << ", " << pt.y << ")\n";
  return 0;
}
```
### code snipet 5
Meneruskan array dari struct ke dalam sebuah fungsi untuk menampilkan seluruh daftar data.
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Product {
  string name;
  int price;
};

void showProducts(const Product list[], int size) {
  for (int i = 0; i < size; i++) {
    cout << list[i].name << " - Rp" << list[i].price << "\n";
  }
}

int main() {
  Product items[2] = {
    {"Buku", 50000},
    {"Pulpen", 10000}
  };
  showProducts(items, 2);
  return 0;
}
```
## Security and Privacy
Penerusan struct secara langsung tidak memiliki dampak langsung terhadap keamanan atau privasi. Namun, pada aplikasi nyata, pastikan struct yang berisi data sensitif (seperti kredensial atau data pribadi) diteruskan secara terkontrol menggunakan const reference jika hanya perlu dibaca, serta hindari menampilkan informasi sensitif ke log atau layar (cout).
## Technical Summary
 * Pada pass-by-value, seluruh anggota struct disalin ke dalam stack frame fungsi.
 * Pada pass-by-reference, hanya alamat memori yang diikat sebagai alias sehingga efisien untuk struct berukuran besar.
 * Secara bawaan, semua anggota struct di C++ bersifat public.
## Spesifications
 * Standar Bahasa: Kompatibel dengan semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> untuk anggota bertipe std::string).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh pass struct dengan nilai maupun referensi |
| Clang | Kompatibel | Mendukung penuh pass struct dengan nilai maupun referensi |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh pass struct dengan nilai maupun referensi |
| Bahasa C | Sebagian Kompatibel | Mendukung pass by value & pointer, tidak mendukung referensi & |
## Reference
 * W3Schools. (n.d.). C++ function parameters (pass structures). https://www.w3schools.com/cpp/cpp_function_param.asp


