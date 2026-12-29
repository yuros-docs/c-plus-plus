---
date: 2026-12-29T09:00:00+07:00
title: "C++ Operator Overloading"
group: "Polymorphism"
sorts: 114
terms: "programming"
owner: Perisa Zahra Alpasa
description: "menentukan cara kerja operator pada objek kelas buatan sendiri"
---
 
## General
### Apa itu?
Operator `+` bekerja berbeda tergantung tipe datanya: menjumlahkan angka atau menggabungkan teks. Untuk class buatan sendiri, C++ belum tahu arti `+`. Dengan **operator overloading**, kita yang menentukan apa yang dilakukan operator pada objek class tersebut.
 
Caranya, buat method bernama `operator` diikuti simbolnya, misalnya `operator+`.
 
### Menjumlahkan objek dengan `+`
```cpp
#include <iostream>
using namespace std;
 
class Poin {
  public:
    int x, y;
    Poin(int x, int y) { this->x = x; this->y = y; }
    Poin operator+(Poin lain) { return Poin(x + lain.x, y + lain.y); }
};
 
int main() {
  Poin p1(1, 2), p2(3, 4);
  Poin p3 = p1 + p2;
  cout << p3.x << ", " << p3.y;
  return 0;
}
```
Output: `4, 6`
 
`p1 + p2` sama dengan memanggil `p1.operator+(p2)`. Nilai `x` dan `y` dijumlahkan lalu dikembalikan sebagai objek baru.
 
### Membandingkan objek dengan `==`
Operator `==` bisa ditimpa untuk menentukan kapan dua objek dianggap sama. Hasilnya bertipe `bool`.
 
```cpp
#include <iostream>
using namespace std;
 
class Poin {
  public:
    int x, y;
    Poin(int x, int y) { this->x = x; this->y = y; }
    bool operator==(Poin lain) { return x == lain.x && y == lain.y; }
};
 
int main() {
  Poin p1(1, 2), p2(1, 2);
  cout << (p1 == p2 ? "Sama" : "Berbeda");
  return 0;
}
```
Output: `Sama`
 
### Mencetak objek dengan `<<`
Agar `cout` bisa mencetak objek, operator `<<` dibuat sebagai fungsi **di luar class**, karena sisi kirinya adalah `cout`, bukan objek kita.
 
```cpp
#include <iostream>
using namespace std;
 
struct Poin { int x, y; };
 
ostream& operator<<(ostream& out, Poin p) {
  out << "(" << p.x << ", " << p.y << ")";
  return out;
}
 
int main() {
  Poin p{4, 6};
  cout << p << "\n";
  return 0;
}
```
Output: `(4, 6)`
 
Fungsi menerima aliran output dan objek, menulis objek ke aliran, lalu mengembalikan aliran tersebut agar `<<` bisa disambung lagi.
 
**Tips:** timpa operator hanya jika artinya jelas, misalnya `+` untuk menjumlahkan dua poin. Jika membingungkan, pakai method biasa dengan nama yang jelas.
 
## Attribute
Kata kunci operator, simbol +, ==, <<, dan tipe ostream.
 
## Example
 
### code snippet 1
Pengurangan
```cpp
#include <iostream>
using namespace std;
 
struct A { int n; A operator-(A o){ return {n-o.n}; } };
int main(){ A a{9}, b{4}; cout<<(a-b).n; }
```
Output: `5`
 
### code snippet 2
Perkalian dengan angka
```cpp
#include <iostream>
using namespace std;
 
struct A { int n; A operator*(int k){ return {n*k}; } };
int main(){ A a{3}; cout<<(a*4).n; }
```
Output: `12`
 
### code snippet 3
Perbandingan lebih kecil
```cpp
#include <iostream>
using namespace std;
 
struct Buku { int tahun; bool operator<(Buku o){ return tahun<o.tahun; } };
int main(){ Buku a{1999}, b{2020}; cout<<(a<b); }
```
Output: `1`
 
### code snippet 4
Menambah dan menyimpan
```cpp
#include <iostream>
using namespace std;
 
struct A { int n; A& operator+=(int k){ n+=k; return *this; } };
int main(){ A a{2}; a+=5; cout<<a.n; }
```
Output: `7`
 
### code snippet 5
Mencetak objek
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct Buku { string judul; };
ostream& operator<<(ostream& out, const Buku& b){ return out<<"Buku: "<<b.judul; }
int main(){ cout<<Buku{"Kamus"}; }
```
Output: `Buku: Kamus`
 
## Security and Privacy
 
Operator yang perilakunya tidak sesuai dugaan bisa menimbulkan bug. Saat menimpa `<<`, jangan ikut mencetak data sensitif.
 
## Technical Summary
Operator yang ditimpa adalah fungsi bernama operator diikuti simbolnya, baik sebagai method maupun fungsi di luar class.
 
## Specifications
 
Minimal satu operand harus bertipe buatan pengguna. Jumlah operand dan urutan prioritas operator tidak bisa diubah.
 
## Compatibility
 
| Teknologi | Kompatibilitas |
|---|---|
| Java | Tidak mendukung |
| C# | Mendukung |
| Python | Lewat method khusus seperti `__add__` |
| C | Tidak mendukung |
 
## Reference
 
- W3Schools. (n.d.). *C++ operator overloading*. Retrieved December 29, 2026, from https://www.w3schools.com/cpp/cpp_operator_overloading.asp
