---
date: 2026-12-30T15:50:00+07:00
title: "C++ characters"
group: "data types"
sorts: 107
terms: "programing"
owner: "Syaufina Rahmadianty"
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
```python
###  1.Menyimpan huruf tunggal
char huruf = 'A';
cout << huruf; // Output: A 
```

```python
###  2.Menyimpan simbol
char simbol = '!';
cout << simbol; // Output: !      
```

```python
###  Menggunakan kode ASCII
char kodeASCII = 65; // kode ASCII untuk 'A'
cout << kodeASCII; // Output: A 
```

```python
###  Menyimpan digit sebagai karakter
char digit = '5';
cout << digit; // Output: 5 
```

```python
###  Mengubah huruf kecil ke besar (ASCII arithmetic)
char kecil = 'b';
char besar = kecil - 32; // Output: 'B'
cout << besar; // Output: B 
```
## Security and Privacy:
- Kerentanan signedness (signed char vs unsigned char): nilai karakter di atas 127 pada signed char bernilai negatif, yang dapat memicu buffer underflow atau kesalahan indeks array jika digunakan tanpa casting ke unsigned char.
- Pengelolaan array karakter gaya C (C-style char array) rentan terhadap buffer overflow jika tidak disertai batas panjang eksplisit dan null-terminator (\0).

## Technical Summary:
- Tipe data integral berukuran kecil yang dirancang untuk menyimpan satu karakter tunggal berdasarkan tabel pengkodean karakter (umumnya ASCII) serta nilai bilangan bulat kecil.

## Specifications:
- Ukuran Memori: Tepat 1 byte (minimal 8 bit sesuai standar CHAR_BIT).
- Rentang Nilai: -128 hingga 127 (signed) atau 0 hingga 255 (unsigned).
- Varian Lanjutan: wchar_t, char8_t (C++20), char16_t (C++11), char32_t (C++11).

## Compatibility:
| Komponen | Keterangan |
| :--- | :--- |
|char dan wchar_t didukung penuh sejak C++98 hingga C++23| Dukungan Unicode spesifik ditambahkan pada C++11 (char16_t, char32_t) dan C++20 (char8_t)|

## Reference 
W3Schools C++ Tutorial(https://www.w3schools.com/cpp/) (2024)
