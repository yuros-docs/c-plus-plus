---
date: 2026-12-28T09:00:00+07:00
title: "C++ Access Specifiers"
group: "Classes"
sorts: 18
terms: "programming"
owner: Perisa Zahra Alpasa
description: "pengatur hak akses anggota class"
---

## General
### Apa itu?
Penentu akses mengatur **siapa yang boleh mengakses** anggota class (atribut dan method). Gunanya melindungi data dan merapikan kode.

### Tiga jenisnya
| Kata kunci | Bisa diakses dari |
|---|---|
| `public` | Mana saja, termasuk dari luar class |
| `private` | Hanya dari dalam class itu sendiri |
| `protected` | Dalam class itu dan class turunannya (dibahas di materi Inheritance) |

### Contoh public dan private
```cpp
#include <iostream>
#include <string>
using namespace std;

class Akun {
  public:
    string username;
  private:
    string password;
};

int main() {
  Akun a;
  a.username = "rani";       // boleh
  // a.password = "123";     // ERROR: password itu private
  cout << a.username;
  return 0;
}
```
Output: `rani`

### Yang perlu diingat
- Anggota private masih bisa dipakai lewat method public di class yang sama (lihat materi Encapsulation).
- Kebiasaan yang baik: jadikan atribut **private** sebisa mungkin, supaya tidak diubah sembarangan.
- Kalau tidak menulis penentu akses, semua anggota class **otomatis private**.

```cpp
class Contoh {
  int x;   // private
  int y;   // private
};
```

### Perumpamaan
- **public**: teras rumah, siapa pun boleh ke situ.
- **private**: buku harian terkunci, hanya pemiliknya (atau teman yang dipercaya).
- **protected**: ruang keluarga, hanya pemilik dan anak-anaknya.

## Attribute
public, private, protected. Default class adalah private, default struct adalah public.

## Example

### code snippet 1
public
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { public: int x=1; };
int main(){ A a; cout<<a.x; }
```
Output: `1`

### code snippet 2
private lewat method
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int x=2; public: int lihat(){return x;} };
int main(){ A a; cout<<a.lihat(); }
```
Output: `2`

### code snippet 3
protected di class turunan
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { protected: int x=3; };
class B : public A { public: int lihat(){return x;} };
int main(){ B b; cout<<b.lihat(); }
```
Output: `3`

### code snippet 4
struct default public
```cpp
#include <iostream>
#include <string>
using namespace std;

struct S { int x=4; };
int main(){ S s; cout<<s.x; }
```
Output: `4`

### code snippet 5
Method private
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int rahasia(){return 5;} public: int buka(){return rahasia();} };
int main(){ A a; cout<<a.buka(); }
```
Output: `5`

## Security and Privacy

private mencegah akses tidak sengaja dari kode lain, tetapi bukan enkripsi dan bukan pengamanan data di memori.

## Technical Summary
Pemeriksaan hak akses dilakukan saat kompilasi.

## Specifications

Satu penentu akses berlaku sampai penentu akses berikutnya.

## Compatibility

| Teknologi | Kompatibilitas |
|---|---|
| Java | Punya public, private, protected, dan package-private |
| C# | Punya juga internal |
| Python | Hanya konvensi nama (_ dan __) |
| C | Tidak ada penentu akses |

## Reference

- W3Schools. (n.d.). *C++ access specifiers*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_access_specifiers.asp
