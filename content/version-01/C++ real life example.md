---
date: 2026-12-30T16:30:00+07:00
title: "C++ real life example"
group: "data types"
sorts: 110
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "digunakan dalam penerapan sehari-hari"
---

## General
Contoh penerapan berbagai tipe data dalam kasus nyata, seperti membuat sistem kasir sederhana untuk menghitung total belanja barang di sebuah toko.

## Attribute
**Tipe Data yang Digunakan:** `int` (jumlah barang), `double` (harga & total), `char` (simbol mata uang), `string` (nama barang).
**Tujuan:** Menunjukkan pemilihan tipe data yang tepat dan efisien sesuai dengan karakteristik datanya.

#include <iostream>
#include <string>
using namespace std;

int main() {
    string itemName = "Kopi Susu";
    int items = 3;
    double costPerItem = 18500.50;
    double totalCost = items * costPerItem;
    char currency = '$'; // Atau bisa gunakan string "Rp "

    cout << "Barang: " << itemName << endl;
    cout << "Jumlah: " << items << endl;
    cout << "Harga satuan: " << currency << costPerItem << endl;
    cout << "Total harga: " << currency << totalCost << endl;
    return 0;
}

## Example

```python 
###  1.Menghitung total belanja
int jumlahBarang = 5;
float hargaSatuan = 12500.50;
char mataUang = 'R'; // Misal representasi Rupiah
float total = jumlahBarang * hargaSatuan;
```

```python
###  2.Profil mahasiswa
string nama = "Dinda";
int nim = 125123;
double ipk = 3.75;
bool aktifKuliah = true;
```

```python
###  3.Informasi produk e-commerce
string produk = "Jaket Kulit";
char ukuran = 'L';
int stok = 10;
bool diskon = false;
```

```python
###  4.Status baterai ponsel
int levelBaterai = 70; // dalam persen
bool sedangDiisi = false; // true jika sedang diisi daya  
```

```python
###  5.Data tiket bioskop
string film = "Avengers: Doomsday";
string kursi = "F6";
float harga = 50000.0;
bool sudahDibayar = true;
```

## Security and Privacy
- Dalam studi kasus nyata (seperti sistem kasir, profil pengguna, atau inventaris), validasi batas input wajib diterapkan agar masukan pengguna tidak merusak status variabel (misalnya harga atau jumlah barang bernilai negatif).
- Hindari pencetakan variabel yang memuat informasi identitas pribadi (Personally Identifiable Information / PII) ke log konsol terbuka tanpa penyamaran (masking).

## Technical Summary
- Penerapan terpadu berbagai tipe data dasar dan komposit (int, double, char, bool, std::string, auto) untuk memodelkan entitas dunia nyata ke dalam struktur program yang terukur.

## Spesifications
- **Komponen Tipe:** Kombinasi tipe numerik presisi (double/float untuk mata uang/pengukuran), bilangan bulat (int untuk kuantitas), teks (std::string untuk nama/deskripsi), dan status (bool untuk ketersediaan).
- **Header Standar:** #include <iostream>, #include <string>, dan opsional #include <iomanip> untuk pemformatan presisi desimal.

## Compability
| Komponen | Keterangan |
| :--- | :--- |
|platform (Windows, Linux, macOS)| pada standar C++11 hingga C++23|

## Reference
- W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
