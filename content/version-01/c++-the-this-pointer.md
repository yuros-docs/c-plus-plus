---
date: 2026-12-28T09:00:00+07:00
title: "C++ The this Pointer"
group: "Classes"
sorts: 3
terms: "programming"
owner: Perisa Zahra Alpasa
description: "penunjuk ke objek yang sedang digunakan"
---
 
## General
### Masalahnya
Nama parameter akan lebih jelas kalau sama dengan nama atribut. Tapi kalau kita menulis `nama = nama;`, yang mana atribut dan yang mana parameter?
 
### Solusinya
Di dalam class, `this` adalah pointer yang menunjuk ke **objek yang sedang dipakai**. Jadi `this->nama` pasti berarti atribut milik objek.
 
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Mahasiswa {
  public:
    string nama;
    int semester;
 
    Mahasiswa(string nama, int semester) {
      this->nama = nama;          // atribut = parameter
      this->semester = semester;
    }
};
 
int main() {
  Mahasiswa m("Rani", 3);
  cout << m.nama << " semester " << m.semester;
  return 0;
}
```
Output: `Rani semester 3`
 
> Tanpa `this->`, baris `nama = nama;` hanya mengisi parameter dengan dirinya sendiri. Atributnya tidak berubah.
 
### Operator panah `->`
Karena `this` adalah pointer, kita tidak memakai titik, tapi tanda panah `->` (tanda kurang + lebih besar). Panah ini cara singkat untuk "buka pointer lalu pakai titik". Dua baris ini artinya sama:
 
```cpp
this->nama = nama;
(*this).nama = nama;
```
Setiap mengakses anggota lewat pointer, pakai `->` karena lebih pendek dan mudah dibaca.
 
### `this` di method lain
`this` bisa dipakai di semua method, bukan hanya constructor.
 
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Tabungan {
  public:
    int saldo = 0;
 
    void setor(int saldo) {
      this->saldo += saldo;
    }
};
 
int main() {
  Tabungan t;
  t.setor(10);
  t.setor(5);
  cout << t.saldo;
  return 0;
}
```
Output: `15`
 
Kalau nama parameter dan atribut sudah berbeda, `this` tidak wajib. Banyak programmer tetap memakainya supaya jelas bahwa yang diubah adalah atribut objek.
 
## Attribute
Kata kunci this, operator panah ->, dan dereference *this.
 
## Example
 
### code snippet 1
Membedakan atribut dan parameter
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int n; A(int n){this->n=n;} };
int main(){ A a(4); cout<<a.n; }
```
Output: `4`
 
### code snippet 2
Bentuk (*this)
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int n; void set(int n){(*this).n=n;} };
int main(){ A a; a.set(8); cout<<a.n; }
```
Output: `8`
 
### code snippet 3
Method berantai
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct H { int n=0; H& tambah(int x){n+=x; return *this;} };
int main(){ H h; h.tambah(2).tambah(3); cout<<h.n; }
```
Output: `5`
 
### code snippet 4
Membandingkan alamat objek
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { bool sama(A* o){return this==o;} };
int main(){ A a; cout<<a.sama(&a); }
```
Output: `1`
 
### code snippet 5
Menyalin objek saat ini
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int n=5; A salin(){return *this;} };
int main(){ A a; cout<<a.salin().n; }
```
Output: `5`
 
## Security and Privacy
 
Tidak ada dampak langsung. Hindari menyimpan this untuk dipakai setelah objeknya hancur.
 
## Technical Summary
this tersedia di method non-static. Method static tidak punya this.
 
## Specifications
 
Mengembalikan *this memungkinkan pemanggilan method berantai.
 
## Compatibility
 
| Teknologi | Kompatibilitas |
|---|---|
| Java | this berupa referensi, pakai titik |
| C# | this berupa referensi |
| Python | Memakai self yang ditulis sebagai parameter |
| JavaScript | this bergantung pada cara fungsi dipanggil |
 
## Reference
 
- W3Schools. (n.d.). *C++ the this pointer*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_this.asp
