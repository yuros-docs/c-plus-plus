---
date: 2026-12-30T14:10:00+07:00
title: "C++ comparison operators"
group: "Operators"
sorts: 115
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "membuat perbandingan variabel"
---

## General
Operator perbandingan digunakan untuk membandingkan dua nilai atau variabel. Hasil dari operasi ini selalu berupa nilai boolean: `1` (`true`) atau `0` (`false`).

## Attribute
- `==` (Sama dengan)
- `!=` (Tidak sama dengan)
- `>` (Lebih besar dari)
- `<` (Lebih kecil dari)
- `>=` (Lebih besar atau sama dengan)
- `<=` (Lebih kecil atau sama dengan)

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 5, y = 3;
    cout << boolalpha;
    cout << (x > y) << endl;  // true
    cout << (x == y) << endl; // false
    cout << (x != y) << endl; // true
    return 0;
}
```

## Example
```python 
###  1.Sama dengan (==)"
int a = 10, b = 10;
bool hasil = (a == b); // Output: true (1)
```

```python 
###  2.Tidak sama dengan (!=)"
bool hasil2 = (a != b); // Output: false (0)
```

```python 
###  3.Lebih besar dari (>)"
bool hasil3 = (a > b); // Output: false (0)
```

```python 
###  4.Lebih kecil dari (<)"
bool hasil4 = (a < b); // Output: false (0)
```

```python 
###  5.Lebih besar atau sama dengan (>=)"
bool hasil5 = (a >= b); // Output: true (1)
```

## Security and Privacy
- **Floating-Point Comparison:** Membandingkan `float`/`double` secara langsung dengan `==` tidak aman karena masalah presisi biner (misal `0.1 + 0.2 == 0.3` bisa bernilai `false`). Gunakan toleransi selisih (*epsilon*).
- **Signed vs Unsigned Mismatch:** Membandingkan `-1 < 1u` (signed vs unsigned) akan mengubah `-1` menjadi bilangan positif sangat besar, sehingga menghasilkan `false`.
- **Timing Attacks:** Untuk membandingkan data sensitif seperti *password* atau *hash*, jangan gunakan operator `==` biasa karena berhenti di karakter pertama yang berbeda (*short-circuit*); gunakan fungsi *constant-time comparison*.

## Technical Summary
- **Fungsi Utama:** Mengevaluasi hubungan antara dua nilai atau variabel untuk mengontrol alur percabangan dan perulangan.
- **Tipe Kembalian:** Selalu menghasilkan nilai `bool` (`true` atau `false`).

## Spesifications
- **Daftar Operator:** `==` (sama dengan), `!=` (tidak sama), `>` (lebih besar), `<` (lebih kecil), `>=` (lebih besar/sama), `<=` (lebih kecil/sama).
- **Associativity:** Kiri-ke-Kanan (*Left-to-Right*). Perhatikan bahwa ekspresi `1 < x < 10` di C++ akan dievaluasi sebagai `(1 < x) < 10` (salah secara logika); gunakan `x > 1 && x < 10`.

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
|**Standar C++:**| Operator dasar didukung di semua versi (C++98–C++23)|
|**C++20 Addition:**| Menambahkan *three-way comparison operator* (`<=>` / *spaceship operator*) untuk membandingkan dua nilai dalam satu operasi|

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
