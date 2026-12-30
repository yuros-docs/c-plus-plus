---
date: 2026-12-30T15:14:00+07:00
title: "C++ operators"
group: "Operators"
sorts: 112
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "membuat suatu variable dalam operasi tertentu"
---

## General
Operator adalah simbol khusus yang digunakan untuk melakukan operasi tertentu pada satu atau lebih nilai/variabel (disebut *operand*). C++ mengelompokkan operator ke dalam beberapa kategori utama: Arithmetic, Assignment, Comparison, dan Logical.

## Attribute
**Kategori Utama:** Arithmetic, Assignment, Comparison, Logical.
- **Berdasarkan Jumlah Operand:** Unary (1 operand, misal `++x`), Binary (2 operand, misal `x + y`), Ternary (3 operand, misal `kondisi ? a : b`).

```cpp
#include <iostream>
using namespace std;

int main() {
    int sum1 = 100 + 50;        // 150 (operasi nilai dengan nilai)
    int sum2 = sum1 + 250;      // 400 (operasi variabel dengan nilai)
    int sum3 = sum2 + sum2;     // 800 (operasi variabel dengan variabel)

    cout << sum1 << ", " << sum2 << ", " << sum3 << endl;
    return 0;
}
```

## Example
```python
###  1.Operator pada dua nilai konstan
int x = 40 + 50; // Output: 90
```

```python
###  2.Operator antara variabel dan nilai
int sum1 = 40 + 50;
int sum2 = sum1 + 110; // Output: 300
```

```python
###  3.Operator antar variabel
int sum1 = 100, sum2 = 200;
int sum3 = sum1 + sum2; // Output: 300
```

```python
###  4.Operator Unary (- untuk membalik tanda)
int a = 10;
int b = -a; // Output: -10
```

```python
###  5.Operator Ternary (? : sebagai if-else singkat)
int c = 10, d = 20;
int e = (c > d) ? c : d; // Output: 20  
```

## Security and Privacy
**Integer Overflow & Underflow:** Operasi aritmatika pada tipe `int` yang melebihi batas maksimum/minimumnya menyebabkan *signed integer overflow*, yang merupakan **Undefined Behavior (UB)** di C++. Ini dapat memicu celah keamanan (seperti melewati pengecekan batas memori/autentikasi).
- **Division by Zero:** Pembagian (`/`) atau modulus (`%`) dengan angka `0` akan menyebabkan program *crash* (exception/SIGFPE) atau *Undefined Behavior*. Selalu validasi pembagi sebelum operasi dilakukan.
- **Kesalahan Operator (`=` vs `==`):** Menggunakan operator assignment (`=`) alih-alih comparison (`==`) di dalam kondisi `if` dapat mengubah nilai variabel secara tidak sengaja dan membuka celah logika keamanan (misalnya *authentication bypass*).
- **Short-Circuit Evaluation:** Operator logika `&&` dan `||` berhenti mengevaluasi ekspresi begitu hasilnya sudah pasti. Ini dapat dimanfaatkan untuk keamanan (misal: `ptr != nullptr && ptr->isValid()` untuk mencegah *null pointer dereference*).
- **Kesalahan Precedence:** Mengabaikan urutan prioritas operator tanpa tanda kurung `()` dapat mengubah logika validasi keamanan atau perhitungan finansial.

## Technical Summary
**Fungsi Utama:** Memanipulasi nilai/variabel, melakukan kalkulasi matematis, membandingkan kondisi, serta mengatur alur logika program.
- **Mekanisme Evaluasi:** Dieksekusi berdasarkan aturan **Precedence** (prioritas) dan **Associativity** (arah evaluasi: umumnya kiri-ke-kanan, kecuali assignment dan unary yang kanan-ke-kiri).
- **Optimasi:** Operator logika `&&` dan `||` mendukung *short-circuiting* untuk efisiensi eksekusi

## Spesifications
| Kategori | Simbol | Jenis Operand | Nilai Kembalian |
| :--- | :--- | :--- | :--- |
| **Arithmetic** | `+`, `-`, `*`, `/`, `%`, `++`, `--` | Numerik (`%` hanya integer) | Numerik |
| **Assignment** | `=`, `+=`, `-=`, `*=`, `/=`, `%=` | Variabel (Lvalue) & Nilai | Referensi ke Lvalue |
| **Comparison** | `==`, `!=`, `>`, `<`, `>=`, `<=` | Numerik / Pointer / Objek | `bool` (`true`/`false`) |
| **Logical** | `&&`, `\|\|`, `!` | Boolean / dapat dikonversi ke `bool` | `bool` (`true`/`false`) |

**Aturan Associativity Penting:**
Kiri-ke-Kanan (*Left-to-Right*): `*`, `/`, `%`, `+`, `-`, `<`, `<=`, `>`, `>=`, `==`, `!=`, `&&`, `||`.
Kanan-ke-Kiri (*Right-to-Left*): `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `!`, `++`/`--` (prefix).

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
|**Operators (Arithmetic, Assignment, Comparison, Logical, Precedence):**| Didukung secara penuh di **semua standar C++** (C++98, C++03, C++11, C++14, C++17, C++20, C++23)|
|**C++20 Addition (Comparison):**| Memperkenalkan *Three-way comparison operator* (`<=>` / *spaceship operator*) untuk menyederhanakan perbandingan antar objek|
|**Type Conversion (`static_cast`, dll.):**| Didukung di **semua standar C++** sejak C++98. Fitur *brace initialization* (`int x{3.5};`) yang mencegah *narrowing conversion* (kehilangan data otomatis) diperkenalkan sejak **C++11**|

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
