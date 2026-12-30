---
date: 2026-12-30T14:14:00+07:00
title: "C++ precedence operators"
group: "Operators"
sorts: 117
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "menentukan urutan matematika"
---

## General
Operator Precedence menentukan urutan eksekusi operator ketika terdapat lebih dari satu operator dalam satu ekspresi matematika atau logika (mirip konsep KABATAKU dalam matematika).

## Attribute
Urutan prioritas dari yang **tertinggi** ke **terendah**:
1. `()` (Tanda kurung)
2. `*`, `/`, `%` (Perkalian, pembagian, modulus)
3. `+`, `-` (Penjumlahan, pengurangan)
4. `>`, `<`, `>=`, `<=` (Perbandingan relasional)
5. `==`, `!=` (Perbandingan kesamaan)
6. `&&` (Logical AND)
7. `||` (Logical OR)
8. `=`, `+=`, `-=`, dll. (Assignment)

```cpp
#include <iostream>
using namespace std;

int main() {
    int result1 = 2 + 3 * 4;     // 3 * 4 dihitung dulu = 12, lalu + 2 = 14
    int result2 = (2 + 3) * 4;   // (2 + 3) dihitung dulu = 5, lalu * 4 = 20

    cout << "Tanpa kurung: " << result1 << endl;  // Output: 14
    cout << "Dengan kurung: " << result2 << endl; // Output: 20
    return 0;
}
```

## Example
```python
###  1.Perkalian lebih dulu dari penjumlahan
int hasil = 2 + 3 * 4; // 3*4 dikerjakan dulu -> Output: 14
```

```python
###  2.Tanda kurung () memiliki prioritas tertinggi
int hasil2 = (2 + 3) * 4; // 2+3 dikerjakan dulu -> Output: 20
```

```python
###  3.Aritmatika sebelum Perbandingan
int a = 10, b = 5;
bool hasil3 = (a + 5) > (b * 2); // Output: true (1)
```

```python
###  4.Perbandingan sebelum Logika (&&)
bool x = true, y = false;
bool hasil4 = (x && y) || !y; // Output: true (1)
```

```python
###  5.Prioritas && lebih tinggi dari ||
bool p = true, q = false, r = true;
bool hasil5 = p || q && r; // q&&r dikerjakan dulu -> Output: true (1)
```

## Security and Privacy
- **Ambiguitas Logika:** Mengandalkan ingatan prioritas operator pada ekspresi rumit dapat menyebabkan bug kritis pada validasi akses atau kalkulasi finansial (contoh: `a || b && c` dievaluasi sebagai `a || (b && c)`, bukan `(a || b) && c`).
- **Solusi Keamanan:** Selalu gunakan tanda kurung `()` secara eksplisit untuk memperjelas urutan evaluasi bagi compiler maupun programmer lain.

## Technical Summary
- **Fungsi Utama:** Menentukan urutan eksekusi ketika beberapa operator berbeda muncul dalam satu ekspresi tanpa tanda kurung.
- **Associativity:** Jika dua operator memiliki tingkat prioritas (*precedence*) yang sama, *associativity* menentukan arah evaluasinya (kiri-ke-kanan atau kanan-ke-kiri).

## Spesifications
- **Urutan Prioritas (Tertinggi → Terendah):**
  1. `()` (Grouping)
  2. `!`, `++`, `--` (Unary)
  3. `*`, `/`, `%` (Multiplicative)
  4. `+`, `-` (Additive)
  5. `<`, `<=`, `>`, `>=` (Relational)
  6. `==`, `!=` (Equality)
  7. `&&` (Logical AND)
  8. `||` (Logical OR)
  9. `=`, `+=`, `-=`, `*=`, `/=`, `%=` (Assignment)

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
|**Standar C++:**| Aturan *precedence* inti konsisten di semua versi standar C++ (C++98 hingga C++23)|

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
