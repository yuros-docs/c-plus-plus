---
date: 2026-12-30T14:40:00+07:00
title: c++ constructors
group: c++
sorts: 14
terms: programming
owner: nauval putra din cavel
description: explanation and examples of constructors in c++, covering default constructors, parameterized constructors, overloading, and member initializer lists.
---

## General

Di dalam C++, **constructor** adalah metode khusus di dalam sebuah *class* yang otomatis dipanggil saat *object* dari *class* tersebut dibuat. Constructor memiliki **nama yang sama persis dengan nama class** dan **tidak memiliki tipe kembalian** (bahkan bukan `void`).

Constructor biasanya dipakai untuk menginisialisasi nilai awal atribut agar *object* berada dalam kondisi valid sejak pertama kali terbentuk.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Constructor, Default Constructor, Parameterized Constructor, Constructor Overloading, Initializer List
* **Tingkat Kesulitan:** Pemula hingga Menengah (Beginner – Intermediate)
* **Catatan:** Gunakan *member initializer list* (`: attr(val)`) untuk inisialisasi yang lebih efisien dan mendukung anggota `const` atau referensi.

## Example

### code snipet 1

Contoh dasar dari W3Schools: *constructor* tanpa parameter (*default constructor*).

```cpp
#include <iostream>
using namespace std;

class MyClass {
public:
  MyClass() {
    cout << "Hello World!";
  }
};

int main() {
  MyClass myObj;
  return 0;
}
```
### code snipet 2
Constructor dengan parameter untuk langsung mengisi nilai atribut saat object dibuat.
```cpp
#include <iostream>
#include <string>
using namespace std;

class Car {
public:
  string brand;
  string model;
  int year;

  Car(string x, string y, int z) {
    brand = x;
    model = y;
    year = z;
  }
};

int main() {
  Car carObj1("BMW", "X5", 1999);
  Car carObj2("Ford", "Mustang", 1969);

  cout << carObj1.brand << " " << carObj1.model << " " << carObj1.year << "\n";
  cout << carObj2.brand << " " << carObj2.model << " " << carObj2.year << "\n";
  return 0;
}
```
### code snipet 3
```cpp
Constructor yang didefinisikan di luar definisi class menggunakan operator ::.
#include <iostream>
#include <string>
using namespace std;

class Car {
public:
  string brand;
  int year;
  Car(string b, int y);
};

Car::Car(string b, int y) {
  brand = b;
  year = y;
}

int main() {
  Car c("Toyota", 2023);
  cout << c.brand << " (" << c.year << ")\n";
  return 0;
}
```
### code snipet 4
```cpp
Constructor overloading (memiliki default constructor sekaligus parameterized constructor).
#include <iostream>
#include <string>
using namespace std;

class User {
public:
  string name;
  User() : name("guest") {}
  User(string n) : name(n) {}
};

int main() {
  User u1;
  User u2("nauval");
  cout << u1.name << ", " << u2.name << "\n";
  return 0;
}
```
### code snipet 5
```cpp
Menggunakan member initializer list dan explicit untuk mencegah konversi implisit yang tidak diinginkan.
#include <iostream>
using namespace std;

class Buffer {
public:
  size_t size;
  explicit Buffer(size_t s) : size(s) {}
};

int main() {
  Buffer buf(1024);
  cout << "Buffer size: " << buf.size << "\n";
  return 0;
}
```
## Security and Privacy
Constructor tidak memiliki dampak langsung terhadap privasi, tetapi konstruksi object yang menerima input eksternal tanpa validasi dapat menimbulkan state tidak valid, alokasi memori berlebih, atau integer overflow (misalnya pada ukuran buffer). Gunakan validasi batas, explicit bila perlu, dan RAII untuk manajemen sumber daya yang aman.
## Technical Summary
 * Jika tidak ada constructor yang ditulis, kompilator dapat menyediakan implicit default constructor (kecuali dinonaktifkan atau terhalang anggota tertentu).
 * Member initializer list menginisialisasi anggota sesuai urutan deklarasinya di dalam class.
 * Kata kunci explicit mencegah single-argument constructor dipakai untuk konversi tipe implisit.
## Spesifications
 * Standar Bahasa: Didukung di semua standar C++ (C++98 hingga C++23; delegating constructor mulai C++11).
 * Header Wajib: <iostream> (dan <string> untuk contoh berbasis teks).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh constructor, overload, dan initializer list |
| Clang | Kompatibel | Mendukung penuh constructor, overload, dan initializer list |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh constructor, overload, dan initializer list |
| Bahasa C | Tidak Kompatibel | C tidak mendukung constructor di dalam struct |
## Reference
 * W3Schools. (n.d.). C++ function return values. https://www.w3schools.com/cpp/cpp_function_return.asp
