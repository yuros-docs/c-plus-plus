---
date: 2026-12-28T09:00:00+07:00
title: "C++ Abstract Classes"
group: "Polymorphism"
sorts: 113
terms: "programming"
owner: Perisa Zahra Alpasa
description: "kelas dengan fungsi virtual murni sebagai kerangka"
---

## General
### Pure virtual function
Kadang method di class induk tidak punya isi yang masuk akal. Contohnya, "bentuk" itu luasnya berapa? Tergantung bentuknya.

Method seperti ini bisa dibuat **pure virtual**: tidak punya isi, cukup ditulis `= 0`.

```cpp
virtual void luas() = 0;
```

### Apa itu abstract class?
Class yang punya **minimal satu** pure virtual function disebut *abstract class*.

- Class turunannya harus membuat versinya sendiri untuk fungsi tersebut.
- Abstract class **tidak bisa dibuat objeknya** karena belum lengkap. Objek hanya bisa dibuat dari class turunan.

### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;

class Bentuk {
  public:
    virtual void luas() = 0;
};

class Persegi : public Bentuk {
  public:
    void luas() override { cout << "Luas = sisi x sisi\n"; }
};

int main() {
  // Bentuk b;        // ERROR: Bentuk itu abstract class
  Persegi p;
  p.luas();
  return 0;
}
```
Output: `Luas = sisi x sisi`

## Attribute
Pure virtual function ditulis dengan = 0.

## Example

### code snippet 1
Dasar
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { virtual void f()=0; };
struct B : A { void f() override {cout<<"B";} };
int main(){ B b; b.f(); }
```
Output: `B`

### code snippet 2
Pointer abstract class
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { virtual void f()=0; };
struct B : A { void f() override {cout<<"B";} };
int main(){ B b; A* p=&b; p->f(); }
```
Output: `B`

### code snippet 3
Nilai kembalian
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Bentuk { virtual int luas()=0; };
struct Persegi : Bentuk { int luas() override {return 16;} };
int main(){ Persegi p; cout<<p.luas(); }
```
Output: `16`

### code snippet 4
Method biasa di abstract class
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { virtual string nama()=0; void sapa(){cout<<"Halo "<<nama();} };
struct B : A { string nama() override {return "Rani";} };
int main(){ B b; b.sapa(); }
```
Output: `Halo Rani`

### code snippet 5
Dua pure virtual
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { virtual void a()=0; virtual void b()=0; };
struct B : A { void a() override {cout<<"a";} void b() override {cout<<"b";} };
int main(){ B x; x.a(); x.b(); }
```
Output: `ab`

## Security and Privacy

Gunakan virtual destructor bila objek turunan dihapus lewat pointer induk.

## Technical Summary
Turunan yang belum mengisi semua pure virtual function juga menjadi abstract.

## Specifications

Tidak ada spesifikasi khusus.

## Compatibility

| Teknologi | Kompatibilitas |
|---|---|
| Java | abstract class dan interface |
| C# | abstract class dan interface |
| Python | Modul abc |
| C | Tidak ada |

## Reference

- W3Schools. (n.d.). *C++ abstract classes*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_abstract_classes.asp
