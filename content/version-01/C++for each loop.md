---
date: 2026-12-24T09:00:00+07:00
title: C++ the for each loop
group: C++
sorts: 4
terms: "programing"
owner: Adya Adzra Aisyah 
description: Penggunaan range-based for loop (foreach loop) di C++11 untuk menelusuri array dan string.
---

## General
Foreach loop atau range-based for loop memudahkan penelusuran elemen di dalam array maupun `string` secara berurutan tanpa perlu menulis variabel indeks.

## Attribute
Bahasa: C++
- Topik: Loops — The foreach Loop
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

### Example

###  code snipet 1
Sintaks dasar
```cpp
for (type variableName : arrayName) {
  // code block to be executed
}
```
penjelasan: Tentukan tipe data elemen, nama variabel sementara, tanda titik dua, lalu koleksi yang ingin ditelusuri.

###  code snipet 2
menelusuri array int
```cpp
int myNumbers[5] = {10, 20, 30, 40, 50};
for (int num : myNumbers) {
  cout << num << "\n";
}
```
penjelasan: Tiap angka di dalam myNumbers disalin ke num lalu ditampilkan satu per baris

###  code snipet 3
Menelusuri array string
```cpp
string cars[5] = {"Volvo", "BMW", "Ford", "Mazda", "Tesla"};
for (string car : cars) {
  cout << car << "\n";
}
```
penjelasan: Membaca seluruh isi array cars dari elemen pertama sampai terakhir

###  code snipet 4
Menelusuri karakter pada string
```cpp
string word = "Hello";
for (char c : word) {
  cout << c << "\n";
}
```
penjelasan: Mencetak setiap huruf (H, e, l, l, o) secara terpisah

###  code snipet 5
Membaca elemen dengan referensi konstan
```cpp
string cars[5] = {"Volvo", "BMW", "Ford", "Mazda", "Tesla"};
for (const string& car : cars) {
  cout << car << "\n";
}
```
penjelasan: Menghindari penyalinan ulang objek string saat iterasi hanya digunakan untuk membaca nilai

## Security and Privacy
Pertimbangkan pemakaian referensi (& atau const&) ketika bekerja dengan elemen berukuran besar

## Technical Summary
- didukung pada standar C++11.
- Mengurangi risiko salah tulis batas indeks.
- Berlaku untuk array statis, std::string, dan kontainer standar.

## Spesifications
- Standar: C++11 atau lebih baru
- Header: <iostream>, <string>
- Namespace: std
Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Tidak didukung | Gunakan `for` loop berbasis indeks |
| C++11 ke atas | Didukung penuh | Mendukung penuh *range-based for loop* |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC dengan standar C++11 atau lebih baru |


## Reference
W3Schools. (n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp


