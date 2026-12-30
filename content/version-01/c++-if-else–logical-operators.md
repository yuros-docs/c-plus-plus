---
date: 2026-12-28T09:00:00+07:00
title: "C++ If-Else"
group: "C++ If-Else –  Logical Operators"
sorts: 57
terms: "C++"
owner: "Selina Arissa" 
description: "Materi ini membahas penggunaan logical operators dalam C++ untuk menggabungkan atau membalikkan beberapa kondisi dalam pengambilan keputusan menggunakan if dan else"
---

## General

Logical Operators adalah operator logika yang digunakan untuk menggabungkan atau membalikkan kondisi dalam pemrograman C++. Operator ini membantu program menentukan keputusan berdasarkan satu atau lebih kondisi.

Terdapat tiga logical operators yang digunakan dalam materi ini, yaitu:

- AND (`&&`) digunakan ketika semua kondisi harus bernilai true agar hasilnya true.
- OR (`||`) digunakan ketika minimal salah satu kondisi bernilai true agar hasilnya true.
- NOT (`!`) digunakan untuk membalikkan hasil suatu kondisi. Jika kondisi awalnya true, hasilnya menjadi false, begitu juga sebaliknya.

Logical operators biasanya digunakan bersama pernyataan `if`, `else`, dan `else if` untuk membuat keputusan yang lebih kompleks.

## Attribute

- `&&` : Operator Logical AND yang menggabungkan dua kondisi. Kedua kondisi harus benar agar menghasilkan true.
- `||` : Operator Logical OR yang menggabungkan dua kondisi. Salah satu kondisi saja sudah cukup untuk menghasilkan true.
- `!` : Operator Logical NOT yang membalikkan nilai suatu kondisi.
- `if` : Pernyataan untuk menjalankan kode apabila kondisi yang ditentukan bernilai true.
- `else` : Pernyataan untuk menjalankan kode apabila kondisi pada if bernilai false.
- `int` : Tipe data untuk menyimpan bilangan bulat.
- `bool` : Tipe data untuk menyimpan nilai true atau false.
- `cout` : Perintah untuk menampilkan output ke layar.
- `a`, `b`, `c` : Variabel yang digunakan untuk menyimpan nilai bilangan bulat.
- `isLoggedIn` : Variabel boolean yang menunjukkan apakah pengguna sudah login.
- `isAdmin` : Variabel boolean yang menunjukkan apakah pengguna memiliki hak akses sebagai admin.
- `securityLevel` : Variabel integer yang menunjukkan tingkat keamanan pengguna.

## Example

Contoh berikut menunjukkan penggunaan logical operators untuk menggabungkan dan membalikkan kondisi. Contoh juga memperlihatkan bagaimana operator logika digunakan dalam pengambilan keputusan program.

### code snipet 1

#include <iostream>
using namespace std;

int main() {
  int a = 200;
  int b = 33;
  int c = 500;

  if (a > b && c > a) {
    cout << "Both conditions are true";
  }

  return 0;
}

Penjelasan:
Program menggunakan operator AND (&&) untuk memeriksa dua kondisi sekaligus. Kondisi pertama memeriksa apakah a lebih besar dari b, sedangkan kondisi kedua memeriksa apakah c lebih besar dari a. Karena kedua kondisi benar, program menampilkan pesan.

Output:
```text
Both conditions are true
```

### code snipet 2

#include <iostream>
using namespace std;

int main() {
  int a = 200;
  int b = 33;
  int c = 500;

  if (a > b || a > c) {
    cout << "At least one condition is true";
  }

  return 0;
}

Penjelasan:
Program menggunakan operator OR (||). Operator ini hanya membutuhkan salah satu kondisi bernilai benar. Pada contoh tersebut, a > b bernilai true, sedangkan a > c bernilai false. Karena salah satu kondisi benar, pesan tetap ditampilkan.

Output:

```text
At least one condition is true
```

### code snipet 3

#include <iostream>
using namespace std;

int main() {
  int a = 33;
  int b = 200;

  if (!(a > b)) {
    cout << "a is NOT greater than b";
  }

  return 0;
}

Penjelasan:
Program menggunakan operator NOT (!) untuk membalikkan hasil kondisi. Kondisi a > b sebenarnya bernilai false karena 33 tidak lebih besar dari 200. Setelah dibalik menggunakan NOT, hasilnya menjadi true sehingga program menampilkan pesan.

Output:

```text
a is NOT greater than b
```

### code snipet 4

# include <iostream>
using namespace std;

int main() {
  bool isLoggedIn = true;
  bool isAdmin = false;
  int securityLevel = 3;

  if (isLoggedIn && (isAdmin || securityLevel <= 2)) {
    cout << "Access granted.";
  } else {
    cout << "Access denied.";
  }

  return 0;
}

Penjelasan:
Contoh ini menggambarkan penggunaan logical operators dalam sistem keamanan. Pengguna harus sudah login dan memenuhi salah satu syarat, yaitu menjadi admin atau memiliki tingkat keamanan 1 atau 2. Pada contoh ini pengguna sudah login, tetapi bukan admin dan memiliki security level 3. Oleh karena itu, akses ditolak.

Output:

```text
Access denied.
```

### code snipet 5

#include <iostream>
using namespace std;

int main() {
  bool isLoggedIn = true;
  bool isAdmin = true;
  int securityLevel = 3;

  if (isLoggedIn && (isAdmin || securityLevel <= 2)) {
    cout << "Access granted.";
  } else {
    cout << "Access denied.";
  }

  return 0;
}

Penjelasan:
Contoh ini merupakan variasi dari contoh sebelumnya. Pengguna sudah login dan memiliki status sebagai admin. Walaupun security level bernilai 3, kondisi tetap terpenuhi karena salah satu kondisi di dalam operator OR bernilai true, yaitu isAdmin. Dengan demikian, pengguna mendapatkan akses.

Output:

```text
Access granted.
```

## Security and Privacy
None

## Technical Summary
Logical operators digunakan untuk menggabungkan atau membalikkan kondisi dalam C++. Operator `&&` membutuhkan semua kondisi bernilai true, `||` membutuhkan minimal satu kondisi true, sedangkan `!` membalikkan hasil kondisi.

## Spesifications
None

## Compability
None

## Reference
W3Schools. (n.d.). C++ logical operators in conditions. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_conditions_logical.asp
