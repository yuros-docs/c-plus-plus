---
date: 2026-12-28T09:00:00+07:00
title: "C++ Friend Functions"
group: "Classes"
sorts: 15
terms: "programming"
owner: Perisa Zahra Alpasa
description: "fungsi luar class yang boleh mengakses data private"
---

## General
### Apa itu?
Biasanya anggota `private` hanya bisa diakses lewat getter dan setter. Ada satu pengecualian: **friend function**, yaitu fungsi yang **bukan anggota class** tetapi diizinkan membaca data private class tersebut.

### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;

class Dompet {
  private:
    int uang;

  public:
    Dompet(int u) { uang = u; }

    friend void cekIsi(Dompet d);   // daftarkan sebagai "teman"
};

void cekIsi(Dompet d) {             // ditulis di luar class
  cout << "Isi dompet: " << d.uang;
}

int main() {
  Dompet d(75000);
  cekIsi(d);
  return 0;
}
```
Output: `Isi dompet: 75000`

### Penjelasan
- `cekIsi()` **dideklarasikan** di dalam class dengan kata `friend`, tetapi **ditulis** di luar class.
- Walau bukan anggota `Dompet`, ia tetap bisa membaca `uang`.
- Di `main()`, kita buat objek lalu memanggil fungsinya seperti fungsi biasa.

## Attribute
Kata kunci friend, ditulis di dalam class yang memberi izin.

## Example

### code snippet 1
Membaca data private
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int x=1; friend void f(A); };
void f(A a){cout<<a.x;}
int main(){ f(A()); }
```
Output: `1`

### code snippet 2
Mengubah lewat referensi
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int x=0; public: int get(){return x;} friend void isi(A&); };
void isi(A& a){a.x=9;}
int main(){ A a; isi(a); cout<<a.get(); }
```
Output: `9`

### code snippet 3
Menggabungkan dua objek
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int x; public: A(int v):x(v){} friend int jumlah(A,A); };
int jumlah(A a,A b){return a.x+b.x;}
int main(){ cout<<jumlah(A(2),A(3)); }
```
Output: `5`

### code snippet 4
Friend class
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int x=7; friend class B; };
class B { public: int intip(A a){return a.x;} };
int main(){ B b; cout<<b.intip(A()); }
```
Output: `7`

### code snippet 5
Friend untuk operator <<
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int x=5; friend ostream& operator<<(ostream&,const A&); };
ostream& operator<<(ostream& o,const A& a){return o<<a.x;}
int main(){ cout<<A(); }
```
Output: `5`

## Security and Privacy

Friend melonggarkan enkapsulasi karena bisa membaca data private. Gunakan seperlunya.

## Technical Summary
Pertemanan tidak diwariskan, tidak otomatis dua arah, dan tidak menular.

## Spesifications

Selain fungsi, sebuah class juga bisa dijadikan friend.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Java | Tidak ada friend, ada akses package |
| C# | Tidak ada friend, ada internal |
| Python | Tidak diperlukan karena tidak ada private sejati |
| C | Tidak ada class |

## Reference

- W3Schools. (n.d.). *C++ friend functions*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_friend_function.asp
