---
date: 2026-12-27
title: "C++ string"
group: "data types"
sorts: 3
terms: "programing"
owner: Syaufina Rahmadianty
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

###  Deklarasi dasar 
string nama = "Alice";
cout << nama; // Output: Alice  

###  Menggabungkan string 
string salam = "Halo, ";
string nama2 = "Bob";
cout << salam + nama2; // Output: Halo, Bob

###  Menghitung panjang string (.length())
string kata = "Pemrograman";    
cout << kata.length(); // Output: 12   

###  Mengakses karakter tertentu
string kata2 = "Pemrograman";
cout << kata2[0]; // Output: P      

###  Mengubah karakter tertentu
string teks = "Sama";
teks[0] = 'L'; // Berubah menjadi "Lama"
cout << teks; 

## Reference 
W3Schools C++ Tutorial(https://www.w3schools.com/cpp/)