---
date: 2026-12-30T16:25:00+07:00
title: "C++ The auto Keyword"
group: "data types"
sorts: 109
terms: "programing"
owner: "Syaufina Rahmadianty"
description: "mendeteksi variabel secara otomatis"
---

## General
Kata kunci `auto` memungkinkan compiler C++ untuk secara otomatis mendeteksi dan menentukan tipe data dari sebuah variabel berdasarkan nilai awal yang diberikan saat deklarasi. Ini sangat berguna untuk mempersingkat kode yang memiliki tipe data kompleks.

## Attribute
**Kata Kunci (Keyword):** `auto`
**Syarat Wajib:** Variabel **harus langsung diberi nilai** saat dideklarasikan (tidak bisa dibiarkan kosong).
**Sifat:** Tipe data tetap bersifat statis (*static typing*); setelah ditentukan oleh compiler, tipe data tersebut tidak bisa berubah di baris berikutnya.
**Ketersediaan:** Diperkenalkan sejak standar C++11.

## Example

```python
###  1.Deteksi otomatis bilangan bulat (int)
uto bilangan = 42; // Tipe data otomatis adalah int
cout << bilangan; // Output: 42 
```

```python
###  2.Deteksi otomatis bilangan desimal (double)
auto desimal = 3.14; // Tipe data otomatis adalah double
cout << desimal; // Output: 3.14    
```

```python
###  2.Deteksi otomatis karakter (char)
auto karakter = 'A'; // Tipe data otomatis adalah char
cout << karakter; // Output: A 
```

```python
###  4.Deteksi otomatis boolean (bool)
auto aktif = true; // Tipe data otomatis adalah bool
cout << aktif; // Output: 1 
```

```python
###  5.Deteksi otomatis string C++ (std::string)
auto teks = "Hello"; // Tipe data otomatis adalah const char*   
cout << teks; // Output: Hello
```

## Security and Privacy
- Mengurangi risiko implicit narrowing conversion dan ketidaksesuaian tipe data (seperti tertukarnya int dan size_t pada iterasi kontainer besar) yang dapat memicu integer overflow.
- Penggunaan auto tanpa penentu referensi (auto& atau const auto&) pada objek besar berpotensi menyalin data sensitif secara tidak sengaja di memori.

## Technical Summary
- Penentu tipe data (type specifier) yang menginstruksikan kompilator untuk menyimpulkan tipe data variabel secara otomatis pada waktu kompilasi (compile-time type deduction) berdasarkan nilai inisialisasinya.

## Spesifications
- **Waktu Evaluasi:** 100% pada waktu kompilasi (compile-time); tidak ada overhead performa saat program berjalan (runtime).
- **Syarat Wajib:** Variabel yang dideklarasikan dengan auto wajib langsung diinisialisasi saat deklarasi.

## Compability
| Komponen | Keterangan |
| :--- | :--- |
|C++11 hingga C++23|mendukung return type deduction di C++14 dan parameter fungsi di C++20|

## Reference 
W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
