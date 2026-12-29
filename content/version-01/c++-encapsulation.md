---
date: 2026-12-28T09:00:00+07:00
title: "C++ Encapsulation"
group: "Classes"
sorts: 5
terms: "programing"
owner: Perisa Zahra Alpasa
description: "menyembunyikan data dengan private, getter, dan setter"
---

## General---
date: 2026-12-28T09:00:00+07:00
title: "C++ Encapsulation"
group: "Classes"
sorts: 17
terms: "programming"
owner: Perisa Zahra Alpasa
description: "menyembunyikan data dengan private, getter, dan setter"
---

## General
### Apa itu?
Enkapsulasi artinya **menyembunyikan data penting** agar tidak diakses langsung.

Caranya:
1. Jadikan atribut `private`.
2. Kalau orang lain perlu membaca atau mengubahnya, sediakan method `public` bernama **getter** (mengambil nilai) dan **setter** (mengisi nilai).

### Perumpamaan
Nilai ujian disimpan di sistem kampus. Mahasiswa tidak bisa mengubahnya sendiri. Perubahan hanya lewat jalur resmi, yaitu dosen. Data tersembunyi, dan hanya cara tertentu yang boleh mengaksesnya.

### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;

class Nilai {
  private:
    int skor;

  public:
    void setSkor(int s) {   // setter
      skor = s;
    }
    int getSkor() {         // getter
      return skor;
    }
};

int main() {
  Nilai n;
  n.setSkor(90);
  cout << n.getSkor();
  return 0;
}
```
Output: `90`

Penjelasan:
- `skor` bersifat private, jadi tidak bisa diakses langsung.
- `setSkor()` mengisi nilainya.
- `getSkor()` mengembalikan nilainya.

### Kenapa penting?
- Kita punya kendali lebih atas data.
- Satu bagian kode bisa diubah tanpa merusak bagian lain.
- Data lebih aman.

## Attribute
Atribut private, method getter, dan method setter.

## Example

### code snippet 1
Getter dan setter
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int x=0; public: void set(int v){x=v;} int get() const {return x;} };
int main(){ A a; a.set(3); cout<<a.get(); }
```
Output: `3`

### code snippet 2
Validasi di setter
```cpp
#include <iostream>
#include <string>
using namespace std;

class Umur { int u=0; public: void set(int v){ if(v>=0) u=v; } int get(){return u;} };
int main(){ Umur a; a.set(-5); cout<<a.get(); }
```
Output: `0`

### code snippet 3
Data hanya bisa dibaca
```cpp
#include <iostream>
#include <string>
using namespace std;

class Id { const int n; public: Id(int v):n(v){} int get() const {return n;} };
int main(){ Id i(10); cout<<i.get(); }
```
Output: `10`

### code snippet 4
Saldo dengan aturan
```cpp
#include <iostream>
#include <string>
using namespace std;

class Bank { int s=100; public: bool tarik(int x){ if(x<=0||x>s) return false; s-=x; return true;} int saldo(){return s;} };
int main(){ Bank b; b.tarik(30); cout<<b.saldo(); }
```
Output: `70`

### code snippet 5
Password tidak dibuka
```cpp
#include <iostream>
#include <string>
using namespace std;

class Akun { string pw="abc"; public: bool cocok(const string& x) const {return x==pw;} };
int main(){ Akun a; cout<<a.cocok("abc"); }
```
Output: `1`

## Security and Privacy

Setter bisa memvalidasi input sehingga data tidak diisi nilai yang salah. Jangan buat getter untuk data rahasia seperti password.

## Technical Summary
Getter yang tidak mengubah objek sebaiknya diberi const.

## Specifications

Tidak ada spesifikasi khusus.

## Compatibility

| Teknologi | Kompatibilitas |
|---|---|
| Java | Pola getter dan setter yang sama |
| C# | Memakai property |
| Python | Memakai @property |
| C | Ditiru dengan opaque pointer |

## Reference

- W3Schools. (n.d.). *C++ encapsulation*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_encapsulation.asp

### Apa itu?
Enkapsulasi artinya **menyembunyikan data penting** agar tidak diakses langsung.

Caranya:
1. Jadikan atribut `private`.
2. Kalau orang lain perlu membaca atau mengubahnya, sediakan method `public` bernama **getter** (mengambil nilai) dan **setter** (mengisi nilai).

### Perumpamaan
Nilai ujian disimpan di sistem kampus. Mahasiswa tidak bisa mengubahnya sendiri. Perubahan hanya lewat jalur resmi, yaitu dosen. Data tersembunyi, dan hanya cara tertentu yang boleh mengaksesnya.

### Contoh
```cpp
#include <iostream>
#include <string>
using namespace std;

class Nilai {
  private:
    int skor;

  public:
    void setSkor(int s) {   // setter
      skor = s;
    }
    int getSkor() {         // getter
      return skor;
    }
};

int main() {
  Nilai n;
  n.setSkor(90);
  cout << n.getSkor();
  return 0;
}
```
Output: `90`

Penjelasan:
- `skor` bersifat private, jadi tidak bisa diakses langsung.
- `setSkor()` mengisi nilainya.
- `getSkor()` mengembalikan nilainya.

### Kenapa penting?
- Kita punya kendali lebih atas data.
- Satu bagian kode bisa diubah tanpa merusak bagian lain.
- Data lebih aman.

## Attribute
Atribut private, method getter, dan method setter.

## Example

###  code snipet 1
Getter dan setter
```cpp
#include <iostream>
#include <string>
using namespace std;

class A { int x=0; public: void set(int v){x=v;} int get() const {return x;} };
int main(){ A a; a.set(3); cout<<a.get(); }
```
Output: `3`

###  code snipet 2
Validasi di setter
```cpp
#include <iostream>
#include <string>
using namespace std;

class Umur { int u=0; public: void set(int v){ if(v>=0) u=v; } int get(){return u;} };
int main(){ Umur a; a.set(-5); cout<<a.get(); }
```
Output: `0`

###  code snipet 3
Data hanya bisa dibaca
```cpp
#include <iostream>
#include <string>
using namespace std;

class Id { const int n; public: Id(int v):n(v){} int get() const {return n;} };
int main(){ Id i(10); cout<<i.get(); }
```
Output: `10`

###  code snipet 4
Saldo dengan aturan
```cpp
#include <iostream>
#include <string>
using namespace std;

class Bank { int s=100; public: bool tarik(int x){ if(x<=0||x>s) return false; s-=x; return true;} int saldo(){return s;} };
int main(){ Bank b; b.tarik(30); cout<<b.saldo(); }
```
Output: `70`

###  code snipet 5
Password tidak dibuka
```cpp
#include <iostream>
#include <string>
using namespace std;

class Akun { string pw="abc"; public: bool cocok(const string& x) const {return x==pw;} };
int main(){ Akun a; cout<<a.cocok("abc"); }
```
Output: `1`

## Security and Privacy

Setter bisa memvalidasi input sehingga data tidak diisi nilai yang salah. Jangan buat getter untuk data rahasia seperti password.

## Technical Summary
Getter yang tidak mengubah objek sebaiknya diberi const.

## Spesifications

Tidak ada spesifikasi khusus.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Java | Pola getter dan setter yang sama |
| C# | Memakai property |
| Python | Memakai @property |
| C | Ditiru dengan opaque pointer |

## Reference

- W3Schools. (n.d.). *C++ encapsulation*. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_encapsulation.asp
