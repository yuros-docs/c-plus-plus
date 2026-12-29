---
date: 2026-12-27
title: "C++ characters"
group: "data types"
sorts: 2
terms: "programing"
owner: Syaufina Rahmadianty
description: "digunakan untuk menyimpan suatu karakter"
---

## General
Tipe data `char` digunakan untuk menyimpan **satu** karakter tunggal (huruf, angka, atau simbol). Di C++, karakter harus diapit oleh tanda kutip tunggal (`' '`). Secara internal, komputer menyimpan karakter sebagai angka bulat berdasarkan tabel kode ASCII.

## Attribute
**Kata Kunci (Keyword):** `char`
**Ukuran Memori:** 1 byte (8 bit)
**Format Penulisan:** Menggunakan tanda kutip tunggal (contoh: `'A'`, `'b'`, `'7'`, `'!'`).
**Nilai Alternatif:** Dapat diisi menggunakan angka kode ASCII (contoh: `char a = 65;` akan menghasilkan `'A'`).

## Example

###  Menyimpan huruf tunggal
char huruf = 'A';
cout << huruf; // Output: A 

###  Menyimpan simbol
char simbol = '!';
cout << simbol; // Output: !      

###  Menggunakan kode ASCII
char kodeASCII = 65; // kode ASCII untuk 'A'
cout << kodeASCII; // Output: A 

###  Menyimpan digit sebagai karakter
char digit = '5';
cout << digit; // Output: 5 

###  Mengubah huruf kecil ke besar (ASCII arithmetic)
char kecil = 'b';
char besar = kecil - 32; // Output: 'B'
cout << besar; // Output: B 

## Reference 
W3Schools C++ Tutorial(https://www.w3schools.com/cpp/)