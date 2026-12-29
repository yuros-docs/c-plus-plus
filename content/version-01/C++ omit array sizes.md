---
date: 2026-12-29T09:00:00+07:00
title: C++ omit array sizes
group: C++
sorts: 10
terms: "programing"
owner: Adya Adzra Aisyah 
description: Penjelasan pengosongan ukuran array saat inisialisasi serta pengenalan singkat vector di C++.
---

## General
Ukuran array tidak wajib ditulis jika nilainya langsung diisi saat deklarasi, tetapi wajib ada bila pengisian dilakukan terpisah. Jika ukuran perlu berubah-ubah, gunakan `std::vector`.

## Attribute
- Bahasa: C++
- Topik: Data Structures — Omit Array Size & Vectors Intro
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example

###  code snipet 1
Ukuran otomatis dari nilai awal
```cpp
string cars[] = {"Volvo", "BMW", "Ford"};
```
penjelasan: Compiler otomatis menetapkan ukuran 3.

###  code snipet 2
Mengisi elemen setelah deklarasi
```cpp
string cars[5];
cars[0] = "Volvo";
cars[1] = "BMW";
cars[2] = "Ford";
cars[3] = "Mazda";
cars[4] = "Tesla";
```
penjelasan: Berhasil karena ukuran 5 sudah ditentukan di awal.

###  code snipet 3
Kesalahan bila ukuran dan nilai awal sama-sama kosong
```cpp
string cars[];
cars[0] = "Volvo";
// error: array size missing in 'cars'
```
penjelasan: Kode tidak dapat dikompilasi

###  code snipet 4
batas tetap pada array
```cpp
string cars[3] = {"Volvo", "BMW", "Ford"};
cars[3] = "Tesla";
```
penjelasan: Array statis tidak bisa ditambah elemen baru.

###  code snipet 5
Ukuran dinamis dengan vector 
```cpp
vector<string> cars = {"Volvo", "BMW", "Ford"};
cars.push_back("Tesla");
```
penjelasan: push_back() menambahkan elemen baru ke bagian akhir.

## Security and Privacy
Hindari menulis nilai di luar ukuran array statis.

## Technical Summary
- Array memiliki ukuran tetap; std::vector fleksibel.
- Deklarasi tanpa ukuran dan tanpa nilai awal tidak sah

## Spesifications
- Standar: C++98 ke atas (C++11+ untuk inisialisasi daftar vector)
- Header: <string>, <vector>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Terbatas | Inisialisasi daftar `vector` belum tersedia |
| C++11 ke atas | Didukung penuh | Mendukung penuh seluruh contoh |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |


## Reference
W3Schools. (n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp


