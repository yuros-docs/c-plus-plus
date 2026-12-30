---
date: 2026-12-28T09:00:00+07:00
title: "C++ Constructor Overloading"
group: "Constructors"
sorts: 101
terms: "programming"
owner: Perisa Zahra Alpasa
description: "cara membuat lebih dari satu konstruktor dalam satu kelas"
---
 
## General
### Apa itu?
Satu class boleh punya **lebih dari satu constructor**. Ini namanya *constructor overloading*.
 
Syaratnya, tiap constructor harus beda di **jumlah parameter** atau **tipe parameternya**. Dari situ compiler tahu constructor mana yang harus dipakai saat objek dibuat.
 
### Kenapa dipakai?
- Cara membuat objek jadi lebih fleksibel.
- Objek bisa diisi nilai bawaan (default) atau nilai pilihan kita.
- Mengurangi kode yang diulang-ulang.
 
### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Buku {
  public:
    string judul;
    string penulis;
 
    Buku() {                        // tanpa parameter
      judul = "Belum ada";
      penulis = "Belum ada";
    }
 
    Buku(string j, string p) {      // dengan 2 parameter
      judul = j;
      penulis = p;
    }
};
 
int main() {
  Buku a;
  Buku b("Laskar Pelangi", "Andrea Hirata");
 
  cout << a.judul << " - " << a.penulis << "\n";
  cout << b.judul << " - " << b.penulis << "\n";
  return 0;
}
```
Output:
```text
Belum ada - Belum ada
Laskar Pelangi - Andrea Hirata
```
`a` memakai constructor pertama karena tidak diberi data. `b` memakai constructor kedua karena diberi dua data.
 
## Attribute
Nama constructor sama dengan nama class; tanpa tipe kembalian; dibedakan lewat jumlah atau tipe parameter.
 
## Example
 
### code snippet 1
Tanpa dan dengan satu parameter
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct K { K(){cout<<"kosong";} K(int x){cout<<x;} };
int main(){ K a; K b(5); }
```
Output: `kosong5`
 
### code snippet 2
Beda tipe parameter
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct K { K(int){cout<<"int ";} K(string){cout<<"string";} };
int main(){ K a(1); K b(string("x")); }
```
Output: `int string`
 
### code snippet 3
Beda jumlah parameter
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct Kotak { int luas; Kotak(int s){luas=s*s;} Kotak(int p,int l){luas=p*l;} };
int main(){ Kotak a(3), b(2,5); cout<<a.luas<<" "<<b.luas; }
```
Output: `9 10`
 
### code snippet 4
Delegating constructor
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct User { string nama; User(string n):nama(n){} User():User("Tamu"){} };
int main(){ User u; cout<<u.nama; }
```
Output: `Tamu`
 
### code snippet 5
Array objek
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct Item { int n; Item():n(0){} Item(int x):n(x){} };
int main(){ Item d[2]={Item(), Item(7)}; cout<<d[0].n<<" "<<d[1].n; }
```
Output: `0 7`
 
## Security and Privacy
 
Pastikan setiap constructor mengisi semua atribut, karena atribut yang belum diisi bisa berisi nilai acak.
 
## Technical Summary
Compiler memilih constructor saat kompilasi berdasarkan argumen yang diberikan.
 
## Spesifications
 
Sejak C++11, satu constructor bisa memanggil constructor lain (delegating constructor).
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Java | Mendukung |
| C# | Mendukung |
| Python | Tidak langsung, biasanya pakai parameter default |
| C | Tidak ada class |
 
## Reference
 
- W3Schools. (n.d.). *C++ constructor overloading*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_constructors_overloading.asp
