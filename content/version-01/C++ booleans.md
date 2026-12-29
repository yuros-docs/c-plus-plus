---
date: 2026-12-27
title: "C++ booleans"
group: "data types"
sorts: 1
terms: "programing"
owner: Syaufina Rahmadianty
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

## Example
###  Deklarasi dasar
bool sedanghujan = true;
bool anginkencang = false;
cout << sedanghujan << " " << anginkencang; // Output: 1 0

###  Menampilkan teks true/false dengan boolalpha
bool aktif = true;
cout << boolalpha << aktif; // Output: true 

###  Hasil perbandingan (relasional)
int x = 10, y = 5;
bool apakahLebihBesar = (x > y); // bernilai true (1)

###  Penggunaan dengan percabangan if
bool punyaTiket = false;
if (punyaTiket) cout << "Boleh masuk";
else cout << "Beli tiket dulu"; 

###  Operator logika (&&)
bool umurCukup = true, bawaSIM = true;
bool bolehMenyetir = umurCukup && bawaSIM; // bernilai true

## Reference 
W3Schools C++ Tutorial(https://www.w3schools.com/cpp/)