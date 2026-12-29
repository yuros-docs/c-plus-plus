---
date: 2026-12-28T09:00:00+07:00
title: "C++ Inheritance Access Specifiers"
group: "Inheritance"
sorts: 110
terms: "programming"
owner: Perisa Zahra Alpasa
description: "hak akses anggota kelas induk pada kelas turunan"
---
 
## General
### Pengingat
Ada tiga penentu akses. Sejauh ini yang sering dipakai adalah `public` (bisa diakses dari luar) dan `private` (hanya di dalam class).
 
Yang ketiga, `protected`, mirip `private`, tetapi **class turunan boleh mengaksesnya**.
 
### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class Karyawan {
  protected:
    int gaji;
};
 
class Programmer : public Karyawan {
  public:
    int bonus;
    void setGaji(int g) { gaji = g; }     // boleh, karena turunan
    int getGaji() { return gaji; }
};
 
int main() {
  Programmer p;
  p.setGaji(5000);
  p.bonus = 1000;
  cout << "Gaji: " << p.getGaji() << "\n";
  cout << "Bonus: " << p.bonus << "\n";
  return 0;
}
```
Output:
```text
Gaji: 5000
Bonus: 1000
```
Kalau di `main()` ditulis `p.gaji = 5000;`, akan error karena `main()` berada di luar class.
 
## Attribute
protected, serta jenis pewarisan public, protected, dan private.
 
## Example
 
### code snippet 1
protected
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class A { protected: int g=1; };
class B : public A { public: int get(){return g;} };
int main(){ cout<<B().get(); }
```
Output: `1`
 
### code snippet 2
Pewarisan public
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int x=2; };
struct B : public A {};
int main(){ cout<<B().x; }
```
Output: `2`
 
### code snippet 3
Pewarisan protected
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int x=3; };
class B : protected A { public: int get(){return x;} };
int main(){ cout<<B().get(); }
```
Output: `3`
 
### code snippet 4
Pewarisan private
```cpp
#include <iostream>
#include <string>
using namespace std;
 
struct A { int x=4; };
class B : private A { public: int get(){return x;} };
int main(){ cout<<B().get(); }
```
Output: `4`
 
### code snippet 5
private induk lewat method
```cpp
#include <iostream>
#include <string>
using namespace std;
 
class A { int x=5; public: int getX(){return x;} };
class B : public A {};
int main(){ cout<<B().getX(); }
```
Output: `5`
 
## Security and Privacy
 
protected membuka data kepada semua class turunan, termasuk yang dibuat orang lain.
 
## Technical Summary
Anggota private induk tetap ada di objek anak, tetapi tidak bisa diakses langsung.
 
## Specifications
 
Jenis pewarisan menentukan batas akses anggota warisan di class anak.
 
## Compatibility
 
| Teknologi | Kompatibilitas |
|---|---|
| Java | protected juga bisa diakses satu package |
| C# | Punya protected dan protected internal |
| Python | Hanya konvensi nama |
| C | Tidak ada |
 
## Reference
 
- W3Schools. (n.d.). *C++ inheritance access*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_inheritance_access.asp
