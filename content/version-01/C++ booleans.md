---
date: 2026-12-30T15:41:00+07:00
title: "C++ booleans"
group: "data types"
sorts: 106
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "digunakan untuk merepresentasikan nilai kebenaran (logika)"
---

## General
C++ Booleans adalah tipe data dasar (bool) dalam bahasa pemrograman C++ yang hanya dapat menyimpan salah satu dari dua nilai logika: true (benar) atau false (salah). Tipe data ini sangat penting untuk pengambilan keputusan, percabangan (if-else), dan perulangan (while, for).


## Attribute
**Kata Kunci (Keyword):** `bool`
**Nilai yang Diterima:** `true` (1) atau `false` (0)
**Ukuran Memori:** Umumnya 1 byte (8 bit)
**Konversi Otomatis:** Angka `0` dianggap `false`, sedangkan angka selain `0` (positif maupun negatif) dianggap `true`.
**Format Output:** Secara default, `cout` menampilkan `1` untuk `true` dan `0` untuk `false`. Gunakan `std::boolalpha` jika ingin menampilkan teks `"true"` atau `"false"`.

```cpp
#include <iostream>
using namespace std;

int main() {
    // Deklarasi variabel boolean
    bool isCodingFun = true;
    bool isFishTasty = false;

    // Output default (berupa angka 1 dan 0)
    cout << "Output default:" << endl;
    cout << isCodingFun << endl; // Output: 1
    cout << isFishTasty << endl; // Output: 0

    // Output menggunakan boolalpha (berupa teks true/false)
    cout << boolalpha;
    cout << "\nOutput dengan boolalpha:" << endl;
    cout << isCodingFun << endl; // Output: true
    cout << isFishTasty << endl; // Output: false

    // Penggunaan dalam ekspresi perbandingan
    int x = 10, y = 9;
    cout << "\nApakah x > y? " << (x > y) << endl; // Output: true

    return 0;
}
```

## Example
```python
###  1.Deklarasi dasar
bool sedanghujan = true;
bool anginkencang = false;
cout << sedanghujan << " " << anginkencang; // Output: 1 0
```

```python
###  2.Menampilkan teks true/false dengan boolalpha
bool aktif = true;
cout << boolalpha << aktif; // Output: true 
```

```python
###  3.Hasil perbandingan (relasional)
int x = 10, y = 5;
bool apakahLebihBesar = (x > y); // bernilai true (1)
```

```python
###  4.Penggunaan dengan percabangan if
bool punyaTiket = false;
if (punyaTiket) cout << "Boleh masuk";
```

```python
###  5.Operator logika (&&)
bool umurCukup = true, bawaSIM = true;
bool bolehMenyetir = umurCukup && bawaSIM; // bernilai true
```

## Security and Privacy
- Variabel bool yang tidak diinisialisasi menyimpan nilai sampah (garbage value) yang memicu Undefined Behavior (UB) saat dievaluasi dalam percabangan.
- Dalam manajemen memori tingkat rendah, nilai non-nol selain 1 yang dipaksa masuk ke bool melalui type-punning dapat merusak logika kondisional keamanan/autentikasi.
else cout << "Beli tiket dulu"; 

## Technical Summary
- Tipe data fundamental dalam C++ yang digunakan untuk merepresentasikan dua kondisi logika biner: true (evaluasi numerik 1) dan false (evaluasi numerik 0).

## Spesifications
- **Ukuran Memori:** Umumnya 1 byte (8 bit), bergantung pada implementasi arsitektur kompilator (sizeof(bool)).
- **Rentang Nilai:** true (1) atau false (0).
- **Header:** Tipe bawaan bahasa (built-in), tidak memerlukan header tambahan.

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
|Didukung penuh sejak standar C++98 hingga C++23| (Catatan: operator increment ++ pada bool telah dihapus/tidak didukung mulai standar C++17)|

## Reference 
W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
