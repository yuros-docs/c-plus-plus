---
date: 2026-12-28T09:00:00+07:00
title: "C++ Inheritance"
group: "Inheritance"
sorts: 107
terms: "programming"
owner: Perisa Zahra Alpasa
description: "kelas anak memakai ulang anggota kelas induk"
---
 
## General
### Apa itu?
Pewarisan membuat sebuah class bisa **memakai ulang** atribut dan method milik class lain. Kode jadi lebih rapi dan tidak dobel.
 
- **Base class (induk)**: class yang mewariskan.
- **Derived class (anak)**: class yang menerima warisan.
 
Untuk mewarisi, pakai tanda `:`.
 
### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Hewan {                        // induk
  public:
    string jenis = "Mamalia";
    void makan() { cout << "Nyam nyam\n"; }
};
 
class Kucing : public Hewan {        // anak
  public:
    string nama = "Mochi";
};
 
int main() {
  Kucing k;
  k.makan();                         // warisan dari Hewan
  cout << k.jenis << " " << k.nama;
  return 0;
}
```
Output:
```text
Nyam nyam
Mamalia Mochi
```
 
### Kapan dipakai?
Saat membuat class baru yang butuh isi dari class yang sudah ada, sehingga tidak perlu menulis ulang.
 
## Attribute
Base class, derived class, tanda titik dua (:).
 
## Example
 
### code snippet 1
Mewarisi method
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { void halo(){cout<<"halo";} };
struct B : A {};
int main(){ B b; b.halo(); }
```
Output: `halo`
 
### code snippet 2
Mewarisi atribut
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int x=2; };
struct B : A { int y=3; };
int main(){ B b; cout<<b.x+b.y; }
```
Output: `5`
 
### code snippet 3
Memanggil constructor induk
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int x; A(int v):x(v){} };
struct B : A { B():A(6){} };
int main(){ cout<<B().x; }
```
Output: `6`
 
### code snippet 4
Urutan constructor
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { A(){cout<<"induk ";} };
struct B : A { B(){cout<<"anak";} };
int main(){ B b; }
```
Output: `induk anak`
 
### code snippet 5
Menambah method di anak
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int x=4; };
struct B : A { int dobel(){return x*2;} };
int main(){ cout<<B().dobel(); }
```
Output: `8`
 
## Security and Privacy
 
Anggota public di induk ikut terbuka di anak. Periksa apa saja yang diwariskan.
 
## Technical Summary
Constructor induk berjalan lebih dulu daripada constructor anak.
 
## Specifications
 
Constructor induk bisa dipanggil lewat initializer list.
 
## Compatibility
 
| Teknologi | Kompatibilitas |
|---|---|
| Java | Memakai extends |
| C# | Memakai tanda titik dua |
| Python | class Anak(Induk) |
| C | Tidak ada pewarisan |
 
## Reference
 
- W3Schools. (n.d.). *C++ inheritance*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_inheritance.asp
