---
date: 2026-12-30T14:01:00+07:00
title: "C++ arithmetic operators"
group: "Operators"
sorts: 113
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "membuat operasi dari matematika dasar"
---

## General
Operator aritmatika digunakan untuk melakukan operasi matematika dasar pada variabel atau nilai numerik

## Attribute
- `+` (Penjumlahan)
- `-` (Pengurangan)
- `*` (Perkalian)
- `/` (Pembagian — menghasilkan bilangan bulat jika kedua operand bertipe `int`)
- `%` (Modulus — menghasilkan sisa hasil bagi, hanya untuk tipe integer)
- `++` (Increment — menambah nilai sebanyak 1)
- `--` (Decrement — mengurangi nilai sebanyak 1)

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10, y = 3;
    cout << "Tambah: " << (x + y) << endl;   // 13
    cout << "Kurang: " << (x - y) << endl;   // 7
    cout << "Kali: "   << (x * y) << endl;   // 30
    cout << "Bagi: "   << (x / y) << endl;   // 3 (integer division)
    cout << "Modulus: "<< (x % y) << endl;   // 1
    return 0;
}
```

## Example
```python
###  1.Penjumlahan (+)
int hasil = 15 + 5; // Output: 20
```

```python
###  2.Pengurangan (-)
int hasil2 = 15 - 5; // Output: 10
```

```python
###  3.Perkalian (*)
int hasil3 = 15 * 5; // Output: 75
```

```python
###  4.Pembagian (/)
int hasil4 = 15 / 5; // Output: 3
```

```python
###  5.Modulus (%)
int hasil5 = 15 % 5; // Output: 0
```

## Security and Privacy
- **Signed Integer Overflow/Underflow:** Melakukan penjumlahan, pengurangan, atau perkalian yang melampaui batas tipe `int` merupakan *Undefined Behavior (UB)* yang dapat merusak logika program atau dimanfaatkan untuk *exploit*.
- **Division/Modulus by Zero:** Membagi atau mencari sisa bagi dengan `0` menyebabkan program *crash* (`SIGFPE`). Selalu lakukan validasi pembagi sebelum operasi dijalankan.
- **Integer Division Truncation:** Pembagian dua bilangan bulat (misal `5 / 2 = 2`) menghilangkan angka desimal, yang dapat menyebabkan kesalahan perhitungan keuangan atau kuota.

## Technical Summary 
- **Fungsi Utama:** Melakukan operasi matematika dasar (`+`, `-`, `*`, `/`, `%`) serta penambahan/pengurangan satu nilai (`++`, `--`).
- **Perilaku Tipe Data:** Operator `%` (modulus) hanya dapat digunakan pada tipe bilangan bulat (*integer*). Jika dua operand memiliki tipe berbeda (misal `int` dan `double`), compiler akan mempromosikan tipe yang lebih kecil ke tipe yang lebih besar.

## Spesifications
- **Daftar Operator:** `+` (tambah), `-` (kurang), `*` (kali), `/` (bagi), `%` (modulus), `++` (increment), `--` (decrement).
- **Associativity:** Kiri-ke-Kanan (*Left-to-Right*) untuk biner (`+`, `-`, `*`, `/`, `%`); Kanan-ke-Kiri (*Right-to-Left*) untuk *prefix* (`++x`, `--x`).
- **Operand:** Tipe numerik (`int`, `float`, `double`, dll.).

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
| *Standar C++* | Didukung penuh di semua versi (C++98 hingga C++23) |
| *Perubahan Penting* | Pada C++17, urutan evaluasi postfix/prefix pada beberapa ekspresi diperketat untuk mengurangi Undefined Behavior |


## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
