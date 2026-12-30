---
date: 2026-12-30T14:05:00+07:00
title: "C++ assignment operators"
group: "Operators"
sorts: 114
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "membuat nilai sebuah variabel"
---

## General
Operator penugasan (*assignment*) digunakan untuk memberikan atau memperbarui nilai ke dalam sebuah variabel. Operator gabungan (*compound assignment*) menggabungkan operasi aritmatika dengan penugasan.

## Attribute
- `=` (Penugasan dasar: `x = 5`)
- `+=` (Sama dengan `x = x + 3`)
- `-=` (Sama dengan `x = x - 3`)
- `*=` (Sama dengan `x = x * 3`)
- `/=` (Sama dengan `x = x / 3`)
- `%=` (Sama dengan `x = x % 3`)

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10;
    x += 5; // Sekarang x = 15
    x -= 3; // Sekarang x = 12
    x *= 2; // Sekarang x = 24

    cout << "Nilai akhir x: " << x << endl; // Output: 24
    return 0;
}
```

## Example
```python
###  Penugasan dasar (=)
int x = 10; // Output: 10
```

```python
###  2.Penugasan dengan penjumlahan (+=)
int y = 10;
y += 5; // Output: 15
```

```python
###  3.Penugasan dengan pengurangan (-=)
int z = 10;
z -= 3; // Output: 7   
```

```python
###  4.Penugasan dengan perkalian (*=)
int w = 10;
w *= 5; // Output: 50
```

```python
###  5.Penugasan dengan pembagian (/=)
int v = 10;     
v /= 2; // Output: 5
```

## Security and Privacy
- **Kesalahan `=` vs `==`:** Menggunakan assignment (`=`) di dalam kondisi `if (x = 5)` akan menimpa nilai `x` dan selalu menghasilkan `true` (selama bukan `0`), berisiko menyebabkan *authentication bypass*.
- **Implicit Narrowing:** Memberikan nilai tipe besar ke variabel tipe kecil (misal `int x = 3.9;`) dapat membuang data tanpa peringatan.
- **Self-Assignment:** Pada objek kompleks/kustom, menugaskan objek ke dirinya sendiri (`a = a`) harus ditangani dengan aman agar tidak merusak memori.

## Technical Summary
- **Fungsi Utama:** Menyimpan atau memperbarui nilai di dalam sebuah lokasi memori (variabel).
- **Compound Assignment:** Operator gabungan seperti `+=`, `-=`, `*=` mengevaluasi operand kiri hanya sekali, sehingga lebih efisien dibandingkan menulis `x = x + y` secara terpisah.

## Spesifications
- **Daftar Operator:** `=`, `+=`, `-=`, `*=`, `/=`, `%=` (serta bitwise: `&=`, `|=`, `^=`, `<<=`, `>>=`).
- **Associativity:** Kanan-ke-Kiri (*Right-to-Left*), sehingga memungkinkan *chained assignment* seperti `a = b = c = 0;`.
- **Nilai Kembalian:** Mengembalikan referensi ke variabel di sisi kiri (*lvalue*).

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
|**Standar C++:**| Didukung penuh di semua versi (C++98 hingga C++23)|
|**Compiler:**| Kompatibel penuh dengan GCC, Clang, dan MSVC| Hampir semua compiler modern akan mengeluarkan *warning* jika mendeteksi `=` di dalam `if` (gunakan flag `-Wall`)|

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
