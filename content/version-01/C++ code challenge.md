---
date: 2026-12-28
title: "C++ code challenge"
group: "data types"
sorts: 6
terms: "programing"
owner: Syaufina Rahmadianty
description: "menguji tantangan berbagai tipe data"
---

## General
Latihan untuk menguji pemahaman dalam mendeklarasikan berbagai tipe data yang tepat untuk menyimpan profil singkat seorang mahasiswa dan menampilkannya ke layar.

## Attribute
**Tugas:** Buat variabel untuk Nama (`string`), Umur (`int`), IPK (`double`), Grade (`char`), dan Status Lulus (`bool`), lalu tampilkan semua nilainya.
**Tingkat Kesulitan:** Pemula (Beginner).

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string nama = "Siti";
    int umur = 20;
    double ipk = 3.85;
    char grade = 'A';
    bool isLulus = true;

    cout << "Nama: " << nama << "\n";
    cout << "Umur: " << umur << "\n";
    cout << "IPK: " << ipk << "\n";
    cout << "Grade: " << grade << "\n";
    cout << "Lulus: " << boolalpha << isLulus << "\n";
    return 0;
}
## Example

###  1.Tantangan 1 (Konversi tipe data & output)
int a = 5, b = 2;
 float hasil = (float)a / b; // Type casting 
cout << hasil; // Output: 2.5

###  2.Tantangan 2 (Memeriksa bilangan genap dengan bool)
int angka = 8;
bool genap = (angka % 2 == 0);
cout << genap; // Output: 1

###  3.Tantangan 3 (Mengubah huruf terakhir string)
string nama = "Rina";
nama[nama.length() - 1] = 'i';
cout << nama; // Output: Rini

###  4.Tantangan 4 (Menjumlahkan 3 karakter angka)
char digit1 = '5', digit2 = '3', digit3 = '7';
int jumlah = (digit1 - '0') + (digit2 - '0') + (digit3 - '0');
cout << jumlah; // Output: 15

###  5.Tantangan 4 (Menjumlahkan 3 karakter angka)
auto r = 7;
auto pi = 3.14;
auto luas = pi * r * r;
cout << luas; // Output: 153.86

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/)