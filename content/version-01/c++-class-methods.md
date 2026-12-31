---
date: 2026-12-30T14:39:00+07:00
title: "c++ class methods"
group: "c++"
sorts: 13
terms: "programming"
owner: nauval putra din cavel
description: "explanation and examples of defining class methods inside and outside a class definition in c++."
---

## General

Di dalam C++, **class methods** adalah fungsi yang didefinisikan di dalam sebuah *class* untuk merepresentasikan perilaku atau operasi yang dapat dilakukan oleh *object* dari *class* tersebut.

Ada dua cara utama mendefinisikan *method*:
1. **Inside definition:** Menulis langsung isi fungsi di dalam definisi *class*.
2. **Outside definition:** Mendeklarasikan prototipe fungsi di dalam *class*, lalu menulis implementasinya di luar *class* menggunakan **scope resolution operator** (`::`).

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Class Methods, Member Functions, Scope Resolution Operator (`::`), `const` Methods
* **Tingkat Kesulitan:** Pemula (Beginner)
* **Catatan:** Memisahkan deklarasi dan definisi *method* (terutama di file `.h` dan `.cpp`) membantu menjaga struktur proyek C++ tetap rapi.

## Example

### code snipet 1

Contoh dasar dari W3Schools: mendefinisikan *method* `myMethod()` di dalam *class*.

```cpp
#include <iostream>
using namespace std;

class MyClass {
public:
  void myMethod() {
    cout << "Hello World!";
  }
};

int main() {
  MyClass myObj;
  myObj.myMethod();
  return 0;
}
```
### code snipet 2
```cpp
Mendefinisikan method di luar class menggunakan operator ::.
#include <iostream>
using namespace std;

class MyClass {
public:
  void myMethod();
};

void MyClass::myMethod() {
  cout << "Hello World!";
}

int main() {
  MyClass myObj;
  myObj.myMethod();
  return 0;
}
```
### code snipet 3
```cpp
Method dengan parameter untuk mengolah data yang diberikan saat pemanggilan.
#include <iostream>
using namespace std;

class Car {
public:
  int speed(int maxSpeed);
};

int Car::speed(int maxSpeed) {
  return maxSpeed;
}

int main() {
  Car myObj;
  cout << myObj.speed(200) << "\n";
  return 0;
}
```
### code snipet 4
```cpp
Method yang mengakses dan memodifikasi atribut internal milik object.
#include <iostream>
#include <string>
using namespace std;

class Counter {
private:
  int value = 0;

public:
  void increment(int step = 1) {
    value += step;
  }

  int getValue() const {
    return value;
  }
};

int main() {
  Counter c;
  c.increment(3);
  cout << "Counter: " << c.getValue() << "\n";
  return 0;
}
```
### code snipet 5
```cpp
Method const yang menjamin tidak mengubah state object dan dapat dipanggil pada const object.
#include <iostream>
#include <string>
using namespace std;

class User {
public:
  string username;

  void printInfo() const {
    cout << "User: " << username << "\n";
  }
};

int main() {
  const User u{"nauval"};
  u.printInfo();
  return 0;
}
```
## Security and Privacy
Definisi class methods tidak memiliki dampak langsung terhadap keamanan atau privasi. Namun, method yang memodifikasi state sensitif sebaiknya memvalidasi argumen terlebih dahulu, dan method baca-saja sebaiknya ditandai const untuk mencegah mutasi tak sengaja.
## Technical Summary
 * Setiap non-static method menerima pointer tersembunyi this yang menunjuk ke object pemanggil.
 * Definisi di luar class wajib menyertakan prefix ClassName::.
 * Method yang didefinisikan langsung di dalam class secara implisit bersifat inline.
## Spesifications
 * Standar Bahasa: Didukung di semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> untuk contoh berbasis teks).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh class methods dan :: |
| Clang | Kompatibel | Mendukung penuh class methods dan :: |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh class methods dan :: |
| Bahasa C | Tidak Kompatibel | C tidak memiliki member function di dalam struct |
## Reference
 * W3Schools. (n.d.). C++ function return values. https://www.w3schools.com/cpp/cpp_function_return.asp


