---
date: 2026-12-28T09:00:00+07:00
title: "C++ Destructor"
group: "Constructors"
sorts: 2
terms: "programming"
owner: Perisa Zahra Alpasa
description: "fungsi yang berjalan otomatis saat objek dihancurkan"
---
 
## General
### Apa itu?
Constructor jalan otomatis saat objek **dibuat**. Kebalikannya, **destructor** jalan otomatis saat objek **dihancurkan**.
 
Cara menulisnya: pakai nama yang sama dengan class, lalu tambahkan tanda `~` di depan.
 
### Aturan destructor
- Namanya sama dengan class, diawali `~`.
- Tidak punya tipe kembalian dan tidak punya parameter.
- Satu class hanya boleh punya satu destructor.
- Dipanggil otomatis, jadi kita tidak memanggilnya sendiri.
 
### Kapan destructor dipanggil?
Saat objek keluar dari *scope* (ruang hidupnya). Misalnya objek yang dibuat di dalam fungsi akan hancur ketika fungsi itu selesai. Kalau objek dibuat dengan `new`, ia hancur saat kita memakai `delete`.
 
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Lampu {
  public:
    Lampu()  { cout << "Lampu menyala\n"; }
    ~Lampu() { cout << "Lampu mati\n"; }
};
 
void belajar() {
  Lampu l;
  cout << "Sedang belajar...\n";
}   // l hancur di sini
 
int main() {
  belajar();
  cout << "Tidur\n";
  return 0;
}
```
Output:
```text
Lampu menyala
Sedang belajar...
Lampu mati
Tidur
```
 
### Kegunaannya
Destructor dipakai untuk "beres-beres", paling sering untuk **membebaskan memori** yang dipesan objek dengan `new`. Kalau ditaruh di destructor, kita tidak akan lupa.
 
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Rak {
  public:
    string* buku;
 
    Rak(int jumlah) {
      buku = new string[jumlah];   // pesan memori
    }
    ~Rak() {
      delete[] buku;               // kembalikan memori
      cout << "Memori dibebaskan\n";
    }
};
 
int main() {
  Rak rak(3);
  rak.buku[0] = "Kamus";
  cout << rak.buku[0] << "\n";
  return 0;
}
```
Output:
```text
Kamus
Memori dibebaskan
```
Di `main()` kita tidak perlu menulis `delete[]` lagi.
 
## Attribute
Diawali tanda ~; tanpa parameter dan tipe kembalian; hanya satu per class.
 
## Example
 
### code snippet 1
Destructor dasar
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { ~A(){cout<<"hancur";} };
int main(){ A a; }
```
Output: `hancur`
 
### code snippet 2
Urutan penghancuran
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int n; ~A(){cout<<n;} };
int main(){ A a{1}; A b{2}; }
```
Output: `21`
 
### code snippet 3
Keluar dari blok
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { ~A(){cout<<"selesai blok, ";} };
int main(){ { A a; } cout<<"lanjut"; }
```
Output: `selesai blok, lanjut`
 
### code snippet 4
new dan delete
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { ~A(){cout<<"dihapus";} };
int main(){ A* p=new A; delete p; }
```
Output: `dihapus`
 
### code snippet 5
Membebaskan array
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct D { int* x; D():x(new int[3]{1,2,3}){} ~D(){delete[] x;} };
int main(){ D d; cout<<d.x[2]; }
```
Output: `3`
 
## Security and Privacy
 
Memori yang tidak dibebaskan menyebabkan memory leak. Data sensitif tidak otomatis terhapus dari memori hanya karena objek hancur.
 
## Technical Summary
Objek lokal dihancurkan dengan urutan terbalik dari urutan pembuatannya.
 
## Spesifications
 
Class yang mengelola memori sendiri juga perlu memperhatikan copy constructor dan copy assignment (Rule of Three).
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Java | Tidak ada destructor, memori diurus garbage collector |
| Python | Ada __del__, waktunya tidak selalu pasti |
| C# | Ada finalizer dan IDisposable |
| C | Dibebaskan manual dengan free() |
 
## Reference
 
- W3Schools. (n.d.). *C++ destructors*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_destructors.asp
