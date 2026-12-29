---
date: 2026-12-28T09:00:00+07:00
title: "C++ Polymorphism"
group: "Polymorphism"
sorts: 16
terms: "programing"
owner: Perisa Zahra Alpasa
description: "nama method sama dengan perilaku berbeda"
---

## General
### Apa itu?
Polimorfisme artinya **"banyak bentuk"**. Ini muncul saat beberapa class berhubungan lewat pewarisan.

Class-class itu punya method dengan **nama yang sama**, tetapi masing-masing menjalankannya dengan **caranya sendiri**.

### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;

class Bentuk {
  public:
    void gambar() { cout << "Menggambar bentuk\n"; }
};

class Lingkaran : public Bentuk {
  public:
    void gambar() { cout << "Menggambar lingkaran\n"; }
};

class Persegi : public Bentuk {
  public:
    void gambar() { cout << "Menggambar persegi\n"; }
};

int main() {
  Bentuk b;
  Lingkaran l;
  Persegi p;

  b.gambar();
  l.gambar();
  p.gambar();
  return 0;
}
```
Output:
```text
Menggambar bentuk
Menggambar lingkaran
Menggambar persegi
```
Di sini method dipanggil langsung dari objeknya, jadi C++ tahu versi mana yang dipakai. Kalau dipanggil lewat **pointer milik class induk**, hasilnya bisa beda. Untuk itu dibutuhkan *virtual function* (materi berikutnya).

## Attribute
Pewarisan dan method dengan nama yang sama.

## Example

### code snippet 1
Method sama, hasil beda
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { void s(){cout<<"A";} };
struct B : A { void s(){cout<<"B";} };
int main(){ A a; B b; a.s(); b.s(); }
```
Output: `AB`

### code snippet 2
Memanggil versi induk
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { void s(){cout<<"induk ";} };
struct B : A { void s(){A::s(); cout<<"anak";} };
int main(){ B b; b.s(); }
```
Output: `induk anak`

### code snippet 3
Dua turunan
```cpp
#include <iostream>
#include <string>
using namespace std;

struct H { void s(){} };
struct K : H { void s(){cout<<"meong ";} };
struct J : H { void s(){cout<<"guk";} };
int main(){ K k; J j; k.s(); j.s(); }
```
Output: `meong guk`

### code snippet 4
Lewat referensi tanpa virtual
```cpp
#include <iostream>
#include <string>
using namespace std;

struct A { void s(){cout<<"A";} };
struct B : A { void s(){cout<<"B";} };
int main(){ B b; A& r=b; r.s(); }
```
Output: `A`

### code snippet 5
Function overloading
```cpp
#include <iostream>
#include <string>
using namespace std;

void cetak(int){cout<<"int ";}
void cetak(double){cout<<"double";}
int main(){ cetak(1); cetak(1.5); }
```
Output: `int double`

## Security and Privacy

Tidak ada dampak khusus.

## Technical Summary
Tanpa virtual, method dipilih saat kompilasi berdasarkan tipe variabelnya.

## Spesifications

Tidak ada spesifikasi khusus.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Java | Method instance otomatis bisa dioverride |
| C# | Perlu virtual dan override |
| Python | Mendukung secara dinamis |
| C | Ditiru dengan function pointer |

## Reference

- W3Schools. (n.d.). *C++ polymorphism*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_polymorphism.asp
