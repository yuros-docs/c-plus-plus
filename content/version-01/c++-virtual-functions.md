---
date: 2026-12-28T09:00:00+07:00
title: "C++ Virtual Functions"
group: "Polymorphism"
sorts: 112
terms: "programming"
owner: Perisa Zahra Alpasa
description: "fungsi kelas induk yang dapat ditimpa oleh kelas anak"
---
 
## General
### Apa itu?
*Virtual function* adalah method di class induk yang bisa **ditimpa (override)** oleh class anak. Ini bagian penting dari polimorfisme.
 
### Tanpa `virtual`
C++ memilih fungsi berdasarkan **tipe pointernya**, bukan objek aslinya.
 
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Hewan {
  public:
    void suara() { cout << "Suara hewan\n"; }
};
 
class Kucing : public Hewan {
  public:
    void suara() { cout << "Meong\n"; }
};
 
int main() {
  Kucing k;
  Hewan* h = &k;    // pointer induk menunjuk objek anak
  h->suara();
  return 0;
}
```
Output: `Suara hewan` (padahal objeknya kucing)
 
### Dengan `virtual`
C++ melihat **objek aslinya**.
 
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Hewan {
  public:
    virtual void suara() { cout << "Suara hewan\n"; }
};
 
class Kucing : public Hewan {
  public:
    void suara() override { cout << "Meong\n"; }
};
 
int main() {
  Kucing k;
  Hewan* h = &k;
  h->suara();
  return 0;
}
```
Output: `Meong`
 
### Catatan
- Kata `virtual` cukup ditulis di class **induk**.
- `override` di class anak boleh tidak ditulis, tapi disarankan. Kalau nama atau parameternya salah ketik, compiler akan memberi tahu.
 
### Kenapa pakai `->`?
`h` adalah pointer, bukan objek. Untuk mengakses anggota lewat pointer dipakai `->`, singkatan dari `(*h).suara()`.
 
## Attribute
Kata kunci virtual dan override.
 
## Example
 
### code snippet 1
Override dasar
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { virtual void s(){cout<<"A";} };
struct B : A { void s() override {cout<<"B";} };
int main(){ B b; A* p=&b; p->s(); }
```
Output: `B`
 
### code snippet 2
Lewat referensi
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { virtual void s(){cout<<"A";} };
struct B : A { void s() override {cout<<"B";} };
void f(A& a){a.s();}
int main(){ B b; f(b); }
```
Output: `B`
 
### code snippet 3
Kumpulan objek
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { virtual void s(){cout<<"A";} };
struct B : A { void s() override {cout<<"B";} };
int main(){ A a; B b; A* d[]={&a,&b}; for(A* p:d) p->s(); }
```
Output: `AB`
 
### code snippet 4
Virtual destructor
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { virtual ~A(){cout<<"A";} };
struct B : A { ~B() override {cout<<"B ";} };
int main(){ A* p=new B; delete p; }
```
Output: `B A`
 
### code snippet 5
Memanggil versi induk
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { virtual void s(){cout<<"induk ";} };
struct B : A { void s() override {A::s(); cout<<"anak";} };
int main(){ B b; A* p=&b; p->s(); }
```
Output: `induk anak`
 
## Security and Privacy
 
Menghapus objek turunan lewat pointer induk tanpa virtual destructor adalah perilaku tidak terdefinisi dan bisa menyebabkan kebocoran memori.
 
## Technical Summary
Pemanggilan ditentukan saat program berjalan, umumnya lewat tabel virtual, dengan sedikit biaya tambahan.
 
## Specifications
 
override tersedia sejak C++11.
 
## Compatibility
 
| Teknologi | Kompatibilitas |
|---|---|
| Java | Method otomatis virtual |
| C# | virtual dan override |
| Python | Semua method bisa ditimpa |
| C | Ditiru dengan function pointer |
 
## Reference
 
- W3Schools. (n.d.). *C++ virtual functions*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_virtual_functions.asp
