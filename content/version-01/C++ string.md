---
date: 2026-12-30T15:55:00+07:00
title: "C++ string"
group: "data types"
sorts: 108
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "digunakan untuk membuat suatu urutan"
---

## General
Tipe data `string` digunakan untuk menyimpan urutan karakter (teks/kalimat). Berbeda dengan `char`, `string` bukanlah tipe data primitif bawaan, melainkan bagian dari Standard Template Library (STL) yang membutuhkan header `<string>`. Teks harus diapit oleh tanda kutip ganda (`" "`).

## Attribute
**Kata Kunci (Keyword):** `string` (atau `std::string`)
**Header Wajib:** `#include <string>`
**Format Penulisan:** Menggunakan tanda kutip ganda (contoh: `"Hello World"`).
**Fitur Utama:** Dapat digabungkan (concatenation) dengan operator `+`, dan panjangnya bisa dicek menggunakan `.length()` atau `.size()`.

## Example
```python
###  1.Deklarasi dasar 
string nama = "Alice";
cout << nama; // Output: Alice  
```

```python
###  2.Menggabungkan string 
string salam = "Halo, ";
string nama2 = "Bob";
cout << salam + nama2; // Output: Halo, Bob
```

```python
###  3.Menghitung panjang string (.length())
string kata = "Pemrograman";    
cout << kata.length(); // Output: 12   
```

```python
###  4.Mengakses karakter tertentu
string kata2 = "Pemrograman";
cout << kata2[0]; // Output: P      
```

```python
###  5.Mengubah karakter tertentu
string teks = "Sama";
teks[0] = 'L'; // Berubah menjadi "Lama"
cout << teks; 
```
## Security and Privacy:
- Penggunaan fungsi C-string lama (strcpy, gets, sprintf) berisiko tinggi menyebabkan stack/heap buffer overflow; std::string memitigasi risiko ini melalui alokasi memori dinamis yang terkelola otomatis
- Data sensitif (seperti kata sandi atau token) yang disimpan dalam std::string dapat tertinggal di memori heap setelah dealokasi; diperlukan pembersihan memori eksplisit (seperti OPENSSL_cleanse atau penimpaan manual) sebelum objek dihancurkan.

## Technical Summary:
- Kelas kontainer sekuensial dari Standard Template Library (STL) yang merepresentasikan dan memanipulasi rangkaian karakter dengan manajemen ukuran dan memori dinamis secara otomatis.

## Specifications:
- Header Wajib: #include <string>Kompleksitas Operasi: Akses elemen indeks $O(1)$, penyisipan di akhir (amortized) $O(1)$, pencarian substring $O(N \cdot M)$.Optimasi: Mendukung Small String Optimization (SSO) untuk menghindari alokasi heap pada string pendek.

## Compatibility:
| Komponen | Keterangan |
| :--- | :--- |
|C++23| Penambahan metode modern seperti std::string_view hadir pada C++17, serta .starts_with() dan .ends_with() pada C++20|

## Reference 
W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
