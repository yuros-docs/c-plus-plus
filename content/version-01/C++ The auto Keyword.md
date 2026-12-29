---
date: 2026-12-27
title: "C++ The auto Keyword"
group: "data types"
sorts: 4
terms: "programing"
owner: Syaufina Rahmadianty
description: "content description"
---

## General
Kata kunci `auto` memungkinkan compiler C++ untuk secara otomatis mendeteksi dan menentukan tipe data dari sebuah variabel berdasarkan nilai awal yang diberikan saat deklarasi. Ini sangat berguna untuk mempersingkat kode yang memiliki tipe data kompleks.

## Attribute
**Kata Kunci (Keyword):** `auto`
**Syarat Wajib:** Variabel **harus langsung diberi nilai** saat dideklarasikan (tidak bisa dibiarkan kosong).
**Sifat:** Tipe data tetap bersifat statis (*static typing*); setelah ditentukan oleh compiler, tipe data tersebut tidak bisa berubah di baris berikutnya.
**Ketersediaan:** Diperkenalkan sejak standar C++11.

## Example

###  Deteksi otomatis bilangan bulat (int)
uto bilangan = 42; // Tipe data otomatis adalah int
cout << bilangan; // Output: 42 

###  Deteksi otomatis bilangan desimal (double)
auto desimal = 3.14; // Tipe data otomatis adalah double
cout << desimal; // Output: 3.14    

###  Deteksi otomatis karakter (char)
auto karakter = 'A'; // Tipe data otomatis adalah char
cout << karakter; // Output: A 

###  Deteksi otomatis boolean (bool)
auto aktif = true; // Tipe data otomatis adalah bool
cout << aktif; // Output: 1 

###  Deteksi otomatis string C++ (std::string)
auto teks = "Hello"; // Tipe data otomatis adalah const char*   
cout << teks; // Output: Hello

## Reference 
W3Schools C++ Tutorial(https://www.w3schools.com/cpp/)