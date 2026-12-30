---
date: 2026-12-30T14:18:00+07:00
title: "C++ code challenge operators"
group: "Operators"
sorts: 118
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "pemahaman fungsi operator"
---

## General
Latihan untuk menguji pemahaman mengenai penggunaan operator aritmatika, assignment, dan perbandingan dalam menghitung kelulusan/diskon belanja.

## Attribute
- **Tugas:** Buat program yang menghitung total harga barang, menambahkan pajak menggunakan `+=`, lalu mengecek apakah totalnya lebih besar dari `100` menggunakan operator perbandingan.
- **Tingkat Kesulitan:** Pemula (Beginner).

```cpp
#include <iostream>
using namespace std;

int main() {
    int itemPrice = 45;
    int quantity = 2;
    int total = itemPrice * quantity; // 90
    total += 15; // Tambah pajak/ongkir -> 105

    bool dapatBonus = (total > 100);
    cout << "Total belanja: " << total << endl;
    cout << "Dapat bonus? " << boolalpha << dapatBonus << endl; // true
    return 0;
}
```

## Example
```python
###  1.Tantangan 1 (Menukar nilai tanpa variabel ketiga menggunakan aritmatika)
int a = 5, b = 10;
a = a + b; // a = 15
b = a - b; // b = 5
a = a - b; // a = 10
```

```python
###  2.Tantangan 2 (Mengecek kelipatan 3 dan 5)
int angka = 15;
bool kelipatan3 = (angka % 3 == 0);
bool kelipatan5 = (angka % 5 == 0);
cout << kelipatan3 << " " << kelipatan5; // Output: 1 1
```

```python
###  3.Tantangan 3 (Mengambil digit terakhir suatu bilangan)
int bilangan = 12345;
int digitTerakhir = bilangan % 10; // Output: 5
```

```python
###  4.Tantangan 4 (Menghitung diskon menggunakan assignment operator)
float hargaAwal = 200.0;
float diskon = 0.15; // 15%
float hargaAkhir = hargaAwal;
hargaAkhir -= hargaAwal * diskon; // Output: 170.0
```

```python
###  5.Tantangan 5 (Cek tahun kabisat sederhana)
int tahun = 2024;
bool kabisat = (tahun % 4 == 0 && tahun % 100 != 0) || (tahun % 400 == 0);
cout << kabisat; // Output: 1
```

## Security and Privacy
- **Validasi Input:** Dalam skenario tantangan nyata (misal menghitung total belanja + pajak), pastikan input harga dan jumlah barang tidak bernilai negatif agar total tidak bisa dimanipulasi.
- **Keamanan Tipe Data:** Gunakan `double` untuk perhitungan harga/pajak desimal agar tidak terjadi kehilangan nilai akibat *integer division*.

## Technical Summary
- **Validasi Input:** Dalam skenario tantangan nyata (misal menghitung total belanja + pajak), pastikan input harga dan jumlah barang tidak bernilai negatif agar total tidak bisa dimanipulasi.
- **Keamanan Tipe Data:** Gunakan `double` untuk perhitungan harga/pajak desimal agar tidak terjadi kehilangan nilai akibat *integer division*.

## Spesifications
- **Komponen yang Diuji:** Deklarasi variabel, perkalian aritmatika, pembaruan nilai dengan `+=`, evaluasi boolean dengan `>`, serta format output `boolalpha`.
- **Kompleksitas Waktu:** $O(1)$ (eksekusi konstan).

## Compability
 | Komponen | Keterangan |
| :--- | :--- |
|**Standar C++:**| Kode tantangan dapat dikompilasi dan dijalankan di semua standar C++ (C++98 hingga C++23)|
|**Platform:**| Lintas platform (Windows, Linux, macOS) pada GCC, Clang, dan MSVC|

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
