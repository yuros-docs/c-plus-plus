---
date: 2026-12-30 14:37:00+0700
title: c++ classes/objects
group: c++
sorts: 12
terms: programming
owner: nauval putra din cavel
description: explanation and examples of creating classes and instantiating multiple objects in c++.
---

## General

Di dalam C++, **class** adalah tipe data buatan pengguna (*user-defined type*) yang berfungsi sebagai cetak biru (*blueprint*) untuk mendefinisikan atribut (variabel anggota) dan perilaku (fungsi anggota). **Object** adalah wujud nyata (*instance*) dari sebuah *class* yang dialokasikan di memori.

Satu *class* dapat digunakan untuk membuat banyak *object* yang masing-masing memiliki salinan nilai atributnya sendiri (kecuali atribut `static`).

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Class, Object, Member Variables, Access Specifier (`public`)
* **Tingkat Kesulitan:** Pemula (Beginner)
* **Catatan:** Gunakan huruf kapital di awal nama *class* (misalnya `MyClass`) sebagai konvensi penamaan yang umum di C++.

## Example

### code snipet 1

Contoh dasar dari W3Schools: membuat *class* `MyClass` dan satu *object* `myObj`.

```cpp
#include <iostream>
using namespace std;

class MyClass {
public:
  int myNum;
  string myString;
};

int main() {
  MyClass myObj;
  myObj.myNum = 15;
  myObj.myString = "Some text";

  cout << myObj.myNum << "\n";
  cout << myObj.myString;
  return 0;
}
```
### code snipet 2
```cpp
Membuat beberapa object dari satu class Car dengan nilai atribut yang berbeda.
#include <iostream>
#include <string>
using namespace std;

class Car {
public:
  string brand;
  string model;
  int year;
};

int main() {
  Car carObj1;
  carObj1.brand = "BMW";
  carObj1.model = "X5";
  carObj1.year = 1999;

  Car carObj2;
  carObj2.brand = "Ford";
  carObj2.model = "Mustang";
  carObj2.year = 1969;

  cout << carObj1.brand << " " << carObj1.model << " " << carObj1.year << "\n";
  cout << carObj2.brand << " " << carObj2.model << " " << carObj2.year << "\n";
  return 0;
}
```
### code snipet 3
```cpp
Inisialisasi atribut object menggunakan brace initialization (C++11+).
#include <iostream>
#include <string>
using namespace std;

class Book {
public:
  string title;
  int pages;
};

int main() {
  Book b1{"Clean Code", 464};
  cout << b1.title << " (" << b1.pages << " pages)\n";
  return 0;
}
```
### code snipet 4
```cpp
Menyimpan beberapa object ke dalam std::vector untuk diproses secara berulang.
#include <iostream>
#include <string>
#include <vector>
using namespace std;

class Student {
public:
  string name;
  int score;
};

int main() {
  vector<Student> students = {
    {"Nauval", 92},
    {"Alya", 88}
  };

  for (const auto& s : students) {
    cout << s.name << ": " << s.score << "\n";
  }
  return 0;
}
```
### code snipet 5
```cpp
Menggunakan pointer ke object dengan operator panah (->) untuk mengakses atribut.
#include <iostream>
#include <string>
using namespace std;

class Item {
public:
  string name;
  int qty;
};

int main() {
  Item item{"SSD", 1};
  Item* ptr = &item;
  ptr->qty = 3;

  cout << ptr->name << " x" << ptr->qty << "\n";
  return 0;
}
```
## Security and Privacy
Pembuatan class dan object tidak memiliki dampak langsung terhadap keamanan atau privasi. Namun, mengekspos seluruh atribut sebagai public dapat memudahkan modifikasi data yang tidak tervalidasi pada sistem yang lebih besar; pertimbangkan enkapsulasi bila atribut perlu dijaga konsistensinya.
## Technical Summary
 * Ukuran object bergantung pada tata letak (layout), alignment, dan padding dari atribut anggotanya.
 * Object lokal di main() berada di stack dan otomatis hancur saat keluar dari scope.
 * Akses anggota object menggunakan operator . (atau -> untuk pointer).
## Spesifications
 * Standar Bahasa: Didukung di semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> untuk atribut bertipe std::string).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh class dan object |
| Clang | Kompatibel | Mendukung penuh class dan object |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh class dan object |
| Bahasa C | Tidak Kompatibel | C hanya memiliki struct tanpa access specifier public/private |
## Reference
 * W3Schools. (n.d.). C++ function return values. https://www.w3schools.com/cpp/cpp_function_return.asp
