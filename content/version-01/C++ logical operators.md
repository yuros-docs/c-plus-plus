---
date: 2026-12-30T14:11:00+07:00
title: "C++ logical operators"
group: "Operators"
sorts: 116
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "menggabungkan ekspresi boolean antar variabel"
---

## General
Operator logika digunakan untuk menggabungkan atau membalikkan dua atau lebih ekspresi boolean untuk menentukan logika antar variabel atau kondisi.

## Attribute
- `&&` (Logical AND) — Mengembalikan `true` jika **kedua** kondisi benar.
- `||` (Logical OR) — Mengembalikan `true` jika **salah satu** kondisi benar.
- `!` (Logical NOT) — Membalikkan hasil boolean (`true` menjadi `false`, dan sebaliknya).

```cpp
#include <iostream>
using namespace std;

int main() {
    int umur = 22;
    bool punyaSIM = true;

    cout << boolalpha;
    cout << "Boleh menyetir (AND): " << (umur >= 17 && punyaSIM) << endl; // true
    cout << "Salah satu benar (OR): " << (umur < 17 || punyaSIM) << endl;  // true
    cout << "Kebalikan punyaSIM (NOT): " << (!punyaSIM) << endl;           // false
    return 0;
}
```

## Example
```python 
###  1.AND (&&)
bool a = true, b = false;
bool hasil = a && b; // Output: false (0)
```

```python 
###  2.OR (||)
bool hasil2 = a || b; // Output: true (1)
```

```python 
###  3.OT (!)
bool hasil3 = !a; // Output: false (0)
```

```python 
###  4.Kombinasi && dengan variabel boolean
bool punyaKTP = true, umurCukup = false;
cout << (punyaKTP && umurCukup); // Output: 0 (false)
```

```python 
###  5.Kombinasi || dan !
bool libur = false, sakit = true;
bool tidakMasuk = libur || !(!sakit); // Output: 1 (true)
```

## Security and Privacy
- **Short-Circuit Evaluation:** Operator `&&` dan `||` berhenti mengevaluasi sisi kanan jika hasil sudah pasti dari sisi kiri. Ini sangat penting untuk keamanan, misalnya `if (ptr != nullptr && ptr->isValid())` mencegah *null pointer dereference*.
- **Logical vs Bitwise Mistake:** Tertukar antara `&&`/`||` (logika) dengan `&`/`|` (bitwise) dapat menyebabkan evaluasi seluruh sisi ekspresi (tidak ada *short-circuit*) dan menghasilkan nilai boolean yang salah.

## Technical Summary
- **Fungsi Utama:** Menggabungkan atau membalikkan kondisi boolean dalam struktur kontrol program.
- **Konversi Otomatis:** Nilai numerik selain `0` dianggap `true`, dan `0` dianggap `false` saat dievaluasi oleh operator logika.

## Spesifications
- **Daftar Operator:** `&&` (AND), `||` (OR), `!` (NOT).
- **Alternative Tokens:** C++ secara resmi menyediakan kata kunci `and`, `or`, dan `not` sebagai pengganti simbol.
- **Associativity:** Kiri-ke-Kanan untuk `&&` dan `||`; Kanan-ke-Kiri untuk `!`.

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
|**Standar C++:**| Didukung penuh di semua versi (C++98 hingga C++23)|
|**Compiler:**| Kompatibel dengan GCC, Clang, dan MSVC. (Catatan: pada MSVC versi lama, penggunaan kata kunci alternatif `and`/`or`/`not` terkadang memerlukan header `<ciso646>` atau flag `/permissive-`)|

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
