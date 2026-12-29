---
date: 2026-12-24T09:00:00+07:00
title: C++ arrays and loop
group: C++
sorts: 9
terms: "programing"
owner: Adya Adzra Aisyah 
description: Cara menelusuri elemen array di C++ menggunakan for loop dan foreach loop.
---

## General
Isi array bisa dibaca satu per satu memakai `for` loop klasik maupun *foreach loop* (C++11).

## Attribute
- Bahasa: C++
- Topik: Data Structures & Loops — Arrays and Loops
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example


###  code snipet 1
`for` loop pada array `string`
```cpp
string cars[5] = {"Volvo", "BMW", "Ford", "Mazda", "Tesla"};
for (int i = 0; i < 5; i++) {
  cout << cars[i] << "\n";
}
```
penjelasan: Mencetak seluruh isi cars

###  code snipet 2
Menampilkan indeks beserta nilai 
```cpp
string cars[5] = {"Volvo", "BMW", "Ford", "Mazda", "Tesla"};
for (int i = 0; i < 5; i++) {
  cout << i << " = " << cars[i] << "\n";
}
```
penjelasan: Menampilkan nomor posisi di samping tiap elemen.

###  code snipet 3
for loop pada array int
```cpp
int myNumbers[5] = {10, 20, 30, 40, 50};
for (int i = 0; i < 5; i++) {
  cout << myNumbers[i] << "\n";
}
```
penjelasan: Membaca indeks 0 sampai 4.

###  code snipet 4
forech loop pada array int
```cpp
int myNumbers[5] = {10, 20, 30, 40, 50};
for (int num : myNumbers) {
  cout << num << "\n";
}
```
penjelasan: Menelusuri elemen tanpa menulis variabel indeks.
###  code snipet 5
Foreach loop pada array string 
```cpp
string cars[5] = {"Volvo", "BMW", "Ford", "Mazda", "Tesla"};
for (string car : cars) {
  cout << car << "\n";
}
```
penjelasan: Versi ringkas untuk mencetak semua elemen teks.

## Security and Privacy
Jaga batas perulangan agar tidak melewati kapasitas array


## Technical Summary
- for klasik diperlukan saat indeks ingin ditampilkan.
- Foreach loop lebih ringkas untuk pembacaan berurutan.

## Spesifications
- Standar: C++11 atau lebih baru (untuk foreach loop)
- Header: <iostream>, <string>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Terbatas | Hanya mendukung `for` loop klasik |
| C++11 ke atas | Didukung penuh | Mendukung penuh kedua cara |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |


## Reference
W3Schools. (n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp


