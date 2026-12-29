---
date: 2026-12-28T09:00:00+07:00
title: "C++ Multilevel Inheritance"
group: "Inheritance"
sorts: 8
terms: "programming"
owner: Perisa Zahra Alpasa
description: "pewarisan bertingkat dari beberapa generasi kelas"
---
 
## General
### Apa itu?
Sebuah class bisa mewarisi class yang **juga hasil warisan**. Bentuknya seperti kakek, orang tua, lalu cucu.
 
### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Kakek {
  public:
    void rumah() { cout << "Rumah warisan\n"; }
};
 
class Ayah : public Kakek { };
 
class Anak : public Ayah { };
 
int main() {
  Anak a;
  a.rumah();    // berasal dari Kakek
  return 0;
}
```
Output: `Rumah warisan`
 
`Anak` turunan dari `Ayah`, dan `Ayah` turunan dari `Kakek`. Jadi `Anak` ikut mendapat method milik `Kakek`.
 
## Attribute
Rantai induk, anak, dan cucu.
 
## Example
 
### code snippet 1
Tiga tingkat
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { void f(){cout<<"A";} };
struct B : A {};
struct C : B {};
int main(){ C c; c.f(); }
```
Output: `A`
 
### code snippet 2
Atribut tiap tingkat
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int a=1; };
struct B : A { int b=2; };
struct C : B { int c=3; };
int main(){ C x; cout<<x.a+x.b+x.c; }
```
Output: `6`
 
### code snippet 3
Urutan constructor
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { A(){cout<<"1";} };
struct B : A { B(){cout<<"2";} };
struct C : B { C(){cout<<"3";} };
int main(){ C c; }
```
Output: `123`
 
### code snippet 4
Urutan destructor
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { ~A(){cout<<"1";} };
struct B : A { ~B(){cout<<"2";} };
struct C : B { ~C(){cout<<"3";} };
int main(){ C c; }
```
Output: `321`
 
### code snippet 5
Meneruskan nilai ke atas
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int x; A(int v):x(v){} };
struct B : A { B(int v):A(v){} };
struct C : B { C():B(8){} };
int main(){ cout<<C().x; }
```
Output: `8`
 
## Security and Privacy
 
Rantai yang panjang membuat anggota yang terbuka sulit dilacak.
 
## Technical Summary
Constructor berjalan dari class paling atas ke paling bawah, destructor sebaliknya.
 
## Specifications
 
Tidak ada spesifikasi khusus.
 
## Compatibility
 
| Teknologi | Kompatibilitas |
|---|---|
| Java | Mendukung |
| C# | Mendukung |
| Python | Mendukung |
| C | Tidak ada pewarisan |
 
## Reference
 
- W3Schools. (n.d.). *C++ multilevel inheritance*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_inheritance_multilevel.asp
