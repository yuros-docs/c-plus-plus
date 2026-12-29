---
date: 2026-12-29T09:00:00+07:00
title: C++ arrays
group: C++
sorts: 8
terms: "programing"
owner: Adya Adzra Aisyah 
description: Dasar penggunaan array di C++ meliputi deklarasi, pengisian nilai, akses indeks, dan perubahan elemen.
---

## General
Array dipakai untuk menyimpan banyak nilai bertipe sama dalam satu variabel. Nomor indeks selalu dimulai dari `0`.

## Attribute
- Bahasa: C++
- Topik: Data Structures — Arrays
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example


###  code snipet 1
Deklarasi array `string`:
```cpp
string cars[4];
```
penjelasan: Menyiapkan tempat untuk empat teks.

###  code snipet 2
insialisasi array string 
```cpp
string cars[4] = {"Volvo", "BMW", "Ford", "Mazda"};
```
penjelasan: Mengisi keempat elemen secara langsung.

###  code snipet 3
insialisasi array int
```cpp
int myNum[3] = {10, 20, 30};
```
penjelasan: menyimpan bilangan bulat 

###  code snipet 4
mengakses elemen pertama 
```cpp
int myNum[3] = {10, 20, 30};
```
penjelasan:Menampilkan "Volvo". 

###  code snipet 5
mengubah isi elemen 
```cpp
string cars[4] = {"Volvo", "BMW", "Ford", "Mazda"};
cars[0] = "Opel";
cout << cars[0];
```
penjelasan: Mengganti "Volvo" menjadi "Opel".

## Security and Privacy
Pastikan indeks yang diakses selalu di dalam batas ukuran array.

## Technical Summary
- Indeks dimulai dari 0.
- Tanda kurung siku [] dipakai untuk deklarasi, akses, dan pembaruan nilai.

## Spesifications
- Standar: C++98 ke atas (disarankan C++11 atau lebih baru)
- Header: <iostream>, <string>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Didukung penuh | Mendukung penuh |
| C++11 ke atas | Didukung penuh | Mendukung penuh |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |



## Reference
W3Schools. (n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp


