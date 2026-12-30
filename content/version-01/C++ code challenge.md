---
date: 2026-12-30T15:30:00+07:00
title: "C++ code challenge"
group: "data types"
sorts: 111
terms: "programing"
owner: "Syaufina Rahmadianty"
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
```

## Example
```python
###  1.Tantangan 1 (Konversi tipe data & output)
int a = 5, b = 2;
 float hasil = (float)a / b; // Type casting 
cout << hasil; // Output: 2.5
```

```python
###  2.Tantangan 2 (Memeriksa bilangan genap dengan bool)
int angka = 8;
bool genap = (angka % 2 == 0);
cout << genap; // Output: 1
```

```python
###  3.Tantangan 3 (Mengubah huruf terakhir string)
string nama = "Rina";
nama[nama.length() - 1] = 'i';
cout << nama; // Output: Rini
```

```python
###  4.Tantangan 4 (Menjumlahkan 3 karakter angka)
char digit1 = '5', digit2 = '3', digit3 = '7';
int jumlah = (digit1 - '0') + (digit2 - '0') + (digit3 - '0');
cout << jumlah; // Output: 15
```

```python
###  5.Tantangan 4 (Menjumlahkan 3 karakter angka)
auto r = 7;
auto pi = 3.14;
auto luas = pi * r * r;
cout << luas; // Output: 153.86
```
## Security and Privacy
- Variabel bool yang tidak diinisialisasi menyimpan nilai sampah (garbage value) yang memicu Undefined Behavior (UB) saat dievaluasi dalam percabangan.
- Dalam manajemen memori tingkat rendah, nilai non-nol selain 1 yang dipaksa masuk ke bool melalui type-punning dapat merusak logika kondisional keamanan/autentikasi.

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
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
