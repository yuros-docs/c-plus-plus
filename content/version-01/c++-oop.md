---
date: 2026-12-30T14:36:00+07:00
title: c++ oop
group: c++
sorts: 11
terms: programming
owner: nauval putra din cavel
description: overview and examples of object-oriented programming (oop) principles in c++, including classes, objects, encapsulation, inheritance, and polymorphism.
---

## General

**Object-Oriented Programming (OOP)** adalah paradigma pemrograman di C++ yang mengorganisasikan kode ke dalam **class** dan **object**. Pendekatan ini membantu memodelkan entitas dunia nyata (seperti mobil, akun pengguna, atau pesanan) dengan menggabungkan data (atribut) dan perilaku (metode) dalam satu kesatuan.

Keunggulan utama OOP meliputi keterbacaan kode yang lebih baik, kemudahan pemeliharaan (*DRY — Don't Repeat Yourself*), serta penggunaan ulang komponen melalui empat pilar utama: *encapsulation*, *inheritance*, *polymorphism*, dan *abstraction*.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Class, Object, Encapsulation, Inheritance, Polymorphism, Abstraction
* **Tingkat Kesulitan:** Pemula hingga Menengah (Beginner – Intermediate)
* **Catatan:** C++ mendukung paradigma prosedural maupun OOP sehingga keduanya dapat dikombinasikan sesuai kebutuhan proyek.

## Example

### code snipet 1

Contoh dasar mendefinisikan *class* dan membuat *object* di C++.
```cpp
#include <iostream>
#include <string>
using namespace std;

class Car {
public:
  string brand;
  int year;
};

int main() {
  Car myCar;
  myCar.brand = "Toyota";
  myCar.year = 2022;

  cout << myCar.brand << " (" << myCar.year << ")\n";
  return 0;
}
```
### code snipet 2
```cpp
Contoh encapsulation dengan menyembunyikan atribut di private dan mengaksesnya lewat getter/setter.
#include <iostream>
using namespace std;

class BankAccount {
private:
  int balance;

public:
  BankAccount(int initial) : balance(initial) {}

  void deposit(int amount) {
    if (amount > 0) balance += amount;
  }

  int getBalance() const {
    return balance;
  }
};

int main() {
  BankAccount acc(1000);
  acc.deposit(500);
  cout << "Saldo: " << acc.getBalance() << "\n";
  return 0;
}
```
### code snipet 3
```cpp
Contoh inheritance (pewarisan) dari base class Animal ke derived class Dog.
#include <iostream>
using namespace std;

class Animal {
public:
  void eat() {
    cout << "Eating...\n";
  }
};

class Dog : public Animal {
public:
  void bark() {
    cout << "Woof!\n";
  }
};

int main() {
  Dog d;
  d.eat();
  d.bark();
  return 0;
}
```
### code snipet 4
```cpp
Contoh polymorphism menggunakan fungsi virtual dan override.
#include <iostream>
using namespace std;

class Shape {
public:
  virtual void draw() const {
    cout << "Drawing shape\n";
  }
  virtual ~Shape() = default;
};

class Circle : public Shape {
public:
  void draw() const override {
    cout << "Drawing circle\n";
  }
};

int main() {
  Shape* s = new Circle();
  s->draw();
  delete s;
  return 0;
}
```
### code snipet 5
```cpp
Contoh abstraction melalui abstract class dengan pure virtual function.
#include <iostream>
using namespace std;

class Payment {
public:
  virtual void pay(int amount) = 0;
  virtual ~Payment() = default;
};

class CardPayment : public Payment {
public:
  void pay(int amount) override {
    cout << "Paid " << amount << " using card\n";
  }
};

int main() {
  Payment* p = new CardPayment();
  p->pay(250000);
  delete p;
  return 0;
}
```
## Security and Privacy
OOP tidak otomatis menjamin keamanan, tetapi enkapsulasi (private/protected) membantu membatasi akses langsung ke state internal objek dan mengurangi risiko manipulasi data yang tidak valid. Tetap terapkan validasi input, manajemen lifetime memori (sebaiknya gunakan smart pointer daripada new/delete manual), serta access control yang tepat.
## Technical Summary
 * Class bertindak sebagai cetak biru (blueprint), sedangkan object adalah instance konkret di memori.
 * Access specifier di C++ terdiri dari public, protected, dan private.
 * Polymorphism dinamis memanfaatkan virtual table (vtable) dan virtual pointer (vptr).
## Spesifications
 * Standar Bahasa: Didukung di semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> untuk atribut teks).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh fitur OOP C++ |
| Clang | Kompatibel | Mendukung penuh fitur OOP C++ |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh fitur OOP C++ |
| Bahasa C | Tidak Kompatibel | C tidak memiliki fitur class, inheritance, atau virtual bawaan |
## Reference
 * W3Schools. (n.d.). C++ function return values. https://www.w3schools.com/cpp/cpp_function_return.asp

