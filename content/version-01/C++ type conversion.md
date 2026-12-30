---
date: 2026-12-30T14:21:00+07:00
title: "C++ type conversion"
group: "type conversion"
sorts: 119
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "konversi nilai-nilai"
---

## General
Type Conversion adalah proses mengubah nilai dari satu tipe data ke tipe data lainnya. Di C++, terdapat dua jenis konversi: **Implicit Conversion** (dilakukan otomatis oleh compiler) dan **Explicit Conversion / Type Casting** (dilakukan secara manual oleh programmer).

## Attribute
- **Implicit Conversion (Otomatis):** Terjadi saat memindahkan nilai dari tipe data kecil ke tipe data lebih besar (misal `int` ke `double`), atau sebaliknya (berisiko kehilangan data desimal).
- **Explicit Conversion (Manual):** Menggunakan sintaks C-style seperti `(double)x` atau C++ modern seperti `static_cast<double>(x)`.
- **Masalah Umum:** Membagi dua `int` (`5 / 2`) akan menghasilkan `2`, bukan `2.5`, kecuali salah satunya dikonversi ke `double`/`float`.

```cpp
#include <iostream>
using namespace std;

int main() {
    // 1. Implicit Conversion (otomatis)
    double myDouble = 9; // int 9 otomatis menjadi 9.0
    cout << "Implicit: " << myDouble << endl;

    // 2. Explicit Conversion (manual)
    int num1 = 5;
    int num2 = 2;
    double wrongDivision = num1 / num2;                    // Hasil: 2 (desimal hilang)
    double correctDivision = static_cast<double>(num1) / num2; // Hasil: 2.5

    cout << "Tanpa casting: " << wrongDivision << endl;    // Output: 2
    cout << "Dengan casting: " << correctDivision << endl; // Output: 2.5
    return 0;
}
```

## Example
```python
###  1.Implicit Conversion (int ke double otomatis)
int a = 10;
double b = a; // a otomatis dikonversi ke double
cout << b; // Output: 10.0
```

```python
###  2.Implicit Conversion (double ke int, kehilangan angka belakang koma)
double c = 10.7;
int d = c; // c otomatis dikonversi ke int, kehilangan bagian desimal
cout << d; // Output: 10
```

```python
###  3.Explicit Conversion dengan C-style cast
int e = (int)c; // c diubah tipe menjadi int
cout << e; // Output: 10
```

```python
###  4.Explicit Conversion dengan static_cast
int f = static_cast<int>(c); // c diubah tipe menjadi int
cout << f; // Output: 10    
```

```python
###  5.Konversi char ke int (mendapatkan kode ASCII)
char g = 'A';
int h = g; // g diubah tipe menjadi int
cout << h; // Output: 65
```

## Security and Privacy
- **Loss of Precision & Data Truncation:** Mengonversi tipe data besar ke kecil (misalnya `double` ke `int`, atau `long long` ke `int`) secara diam-diam akan memotong nilai desimal atau membuang bit atas (*truncation*), yang dapat merusak integritas data.
- **Signed/Unsigned Mismatch:** Membandingkan atau mengonversi bilangan `int` negatif ke `unsigned int` akan mengubah nilai negatif menjadi bilangan positif yang sangat besar (*wrap-around*), berpotensi menyebabkan *buffer overflow* atau *infinite loop*.
- **C-Style Cast Danger:** Hindari penggunaan *C-style cast* seperti `(int)x` pada kode kritis karena melewati pengecekan keamanan tipe data dari compiler. Gunakan `static_cast<T>(x)` agar lebih aman dan eksplisit.

## Technical Summary
- **Implicit Conversion (Standard Conversion):** Dilakukan otomatis oleh compiler saat ekspresi melibatkan tipe data yang berbeda (mengikuti aturan *integral promotion* dan *usual arithmetic conversions*).
- **Explicit Conversion (Type Casting):** Dilakukan secara sadar oleh programmer untuk memaksa perubahan tipe data. C++ menyediakan empat operator casting modern: `static_cast`, `dynamic_cast`, `const_cast`, dan `reinterpret_cast`.
- **Dampak Performa:** Konversi antar tipe bilangan bulat (`int` ke `long`) biasanya memiliki *overhead* yang sangat kecil atau nol, sedangkan konversi antara `int` dan `double`/`float` membutuhkan instruksi CPU khusus (FPU/SSE).

## Spesifications
- **Hirarki Promosi Tipe (Dari rendah ke tinggi):**
  `bool` → `char` → `short` → `int` → `unsigned int` → `long` → `unsigned long` → `long long` → `float` → `double` → `long double`.
- **Sintaks Casting Resmi C++:**
  - `static_cast<tipe_tujuan>(ekspresi)`: Digunakan untuk konversi tipe data standar yang aman saat *compile-time* (seperti `int` ke `double`).
  - `(tipe_tujuan)ekspresi`: Sintaks *C-style* (warisan bahasa C).

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
|**Compiler:**| Kompatibel penuh dengan **GCC**, **Clang**, **MSVC (Microsoft Visual C++)**, dan compiler C++ modern lainnya|
|**Arsitektur Sistem (32-bit vs 64-bit):**| Hasil operasi aritmatika dan konversi tipe data dapat berbeda pada tipe `int`, `long`, dan `size_t` tergantung model data OS/arsitektur (misalnya *LLP64* pada Windows vs *LP64* pada Linux/macOS)| Gunakan tipe data berukuran pasti dari header `<cstdint>` (seperti `int32_t`, `int64_t`) untuk memastikan kompatibilitas lintas platform|

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
