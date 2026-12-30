---
date: 2026-12-28T09:00:00+07:00
title: "C++ Multiple Inheritance"
group: "Inheritance"
sorts: 8
terms: "programing"
owner: Perisa Zahra Alpasa
description: "satu class mewarisi lebih dari satu induk"
---

## General
### Apa itu?
Satu class bisa mewarisi **lebih dari satu induk**. Nama induknya dipisah dengan koma.

### Contoh
Jam pintar bisa menunjukkan waktu sekaligus menghitung langkah.

```cpp
#include <iostream>
#include <string>
using namespace std;

class Jam {
  public:
    void lihatWaktu() { cout << "Pukul 07.00\n"; }
};

class Pedometer {
  public:
    void hitungLangkah() { cout << "500 langkah\n"; }
};

class SmartWatch : public Jam, public Pedometer { };

int main() {
  SmartWatch s;
  s.lihatWaktu();       // dari Jam
  s.hitungLangkah();    // dari Pedometer
  return 0;
}
```
Output:
```text
Pukul 07.00
500 langkah
```
`SmartWatch` tidak punya method sendiri, tapi bisa memakai method dari kedua induknya.

## Attribute
Daftar induk dipisah koma.

## Example

### code snippet 1
Dua induk
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { void a(){cout<<"A";} };
struct B { void b(){cout<<"B";} };
struct C : A, B {};
int main(){ C c; c.a(); c.b(); }
```
Output: `AB`

### code snippet 2
Menggabungkan atribut
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { int x=1; };
struct B { int y=2; };
struct C : A, B {};
int main(){ C c; cout<<c.x+c.y; }
```
Output: `3`

### code snippet 3
Nama sama
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { void f(){cout<<"A";} };
struct B { void f(){cout<<"B";} };
struct C : A, B {};
int main(){ C c; c.A::f(); c.B::f(); }
```
Output: `AB`

### code snippet 4
Urutan constructor
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { A(){cout<<"A";} };
struct B { B(){cout<<"B";} };
struct C : A, B {};
int main(){ C c; }
```
Output: `AB`

### code snippet 5
Virtual inheritance
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { int x=5; };
struct B : virtual A {};
struct C : virtual A {};
struct D : B, C {};
int main(){ cout<<D().x; }
```
Output: `5`

## Security and Privacy

Tidak ada dampak khusus, tetapi anggota dari semua induk ikut masuk ke class anak.

## Technical Summary
Nama anggota yang sama di dua induk menimbulkan ambiguitas, diselesaikan dengan ::.

## Spesifications

Diamond problem diselesaikan dengan virtual inheritance.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Java | Tidak untuk class, hanya interface |
| C# | Tidak untuk class, hanya interface |
| Python | Mendukung |
| C | Tidak ada pewarisan |

## Reference

- W3Schools. (n.d.). *C++ multiple inheritance*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_inheritance_multiple.asp
