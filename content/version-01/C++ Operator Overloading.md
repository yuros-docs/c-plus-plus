---
date: 2026-12-28T09:00:00+07:00
title: "C++ Operator Overloading"
group: "Operators"
sorts: 14
terms: "programing"
owner: Perisa Zahra Alpasa
description: "menentukan arti operator untuk objek buatan sendiri"
---

## General
### Apa itu?
Operator `+` bisa punya arti berbeda: menjumlahkan angka, atau menyambung string. Tapi untuk class buatan kita, C++ belum tahu artinya.

Dengan *operator overloading*, **kita yang menentukan** apa yang dilakukan operator pada objek. Caranya membuat method bernama `operator` diikuti simbolnya, misalnya `operator+`.

### Menjumlahkan objek (`+`)
```cpp
#include <iostream>
#include <string>
using namespace std;

class Uang {
  public:
    int jumlah;
    Uang(int jumlah) { this->jumlah = jumlah; }

    Uang operator+(Uang lain) {
      return Uang(jumlah + lain.jumlah);
    }
};

int main() {
  Uang a(1000), b(500);
  Uang c = a + b;      // sama dengan a.operator+(b)
  cout << c.jumlah;
  return 0;
}
```
Output: `1500`

### Membandingkan objek (`==`)
Method-nya mengembalikan `bool` (benar/salah).

```cpp
#include <iostream>
#include <string>
using namespace std;

class Uang {
  public:
    int jumlah;
    Uang(int jumlah) { this->jumlah = jumlah; }

    bool operator==(Uang lain) {
      return jumlah == lain.jumlah;
    }
};

int main() {
  Uang a(1000), b(1000);
  cout << (a == b ? "Sama" : "Beda");
  return 0;
}
```
Output: `Sama`

### Mencetak objek (`<<`)
Fungsi ini ditulis **di luar class**, karena yang ada di sebelah kiri `<<` adalah `cout`, bukan objek kita.

```cpp
#include <iostream>
#include <string>
using namespace std;

class Uang {
  public:
    int jumlah;
    Uang(int jumlah) { this->jumlah = jumlah; }
};

ostream& operator<<(ostream& out, Uang u) {
  out << "Rp" << u.jumlah;
  return out;          // supaya bisa disambung << lagi
}

int main() {
  Uang a(1000);
  cout << a << "\n";
  return 0;
}
```
Output: `Rp1000`

### Saran
Pakai operator overloading hanya kalau artinya jelas. Kalau membingungkan, lebih baik buat method biasa dengan nama yang jelas.

## Attribute
Kata kunci operator diikuti simbol operatornya.

## Example

###  code snipet 1
Operator +
```cpp
#include <iostream>
#include <string>
using namespace std;

struct P { int x; P operator+(P o){return {x+o.x};} };
int main(){ P a{1}, b{2}; cout<<(a+b).x; }
```
Output: `3`

###  code snipet 2
Operator ==
```cpp
#include <iostream>
#include <string>
using namespace std;

struct P { int x; bool operator==(P o){return x==o.x;} };
int main(){ P a{1}, b{1}; cout<<(a==b); }
```
Output: `1`

###  code snipet 3
Operator <<
```cpp
#include <iostream>
#include <string>
using namespace std;

struct P { int x; };
ostream& operator<<(ostream& o,P p){return o<<"P="<<p.x;}
int main(){ cout<<P{3}; }
```
Output: `P=3`

###  code snipet 4
Operator -
```cpp
#include <iostream>
#include <string>
using namespace std;

struct P { int x; P operator-(P o){return {x-o.x};} };
int main(){ P a{9}, b{4}; cout<<(a-b).x; }
```
Output: `5`

###  code snipet 5
Operator <
```cpp
#include <iostream>
#include <string>
using namespace std;

struct P { int x; bool operator<(P o){return x<o.x;} };
int main(){ P a{1}, b{2}; cout<<(a<b); }
```
Output: `1`

## Security and Privacy

Operator yang perilakunya tidak wajar bisa menyesatkan pembaca kode. Jangan mencetak data rahasia lewat operator <<.

## Technical Summary
Tidak bisa membuat operator baru atau mengubah urutan prioritas operator. Operator :: . .* ?: dan sizeof tidak bisa di-overload.

## Spesifications

Operator << untuk ostream ditulis sebagai fungsi di luar class.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Java | Tidak mendukung |
| C# | Mendukung |
| Python | Memakai method seperti __add__ |
| C | Tidak mendukung |

## Reference

- W3Schools. (n.d.). *C++ operator overloading*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_operator_overloading.asp
