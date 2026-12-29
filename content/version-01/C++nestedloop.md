---
date: 2026-12-24T09:00:00+07:00
title: C++ nested loop
group: C++
sorts: 3
terms: "programing"
owner: Adya Adzra Aisyah 
description: Cara kerja perulangan bersarang (nested loops) di C++ beserta contoh tabel perkalian sederhana.
---

## General
Nested loop adalah perulangan yang diletakkan di dalam perulangan lain. Setiap satu putaran outer loop akan menjalankan seluruh putaran inner loop hingga tuntas.

## Attribute
- Bahasa: C++
- Topik: Loops — Nested Loops
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++


## Example
 
###  code snipet 1
Perulangan luar (outer loop):
```cpp
for (int i = 1; i <= 2; ++i) {
  cout << "Outer: " << i << "\n";
}
```
penjelasan: Blok ini berjalan dua kali untuk i = 1 dan i = 2.

###  code snipet 2
Perulangan dalam (inner loop)
```cpp
for (int j = 1; j <= 3; ++j) {
  cout << " Inner: " << j << "\n";
}
```
penjelasan: Jika berada di dalam loop luar yang berjalan 2 kali, blok ini akan tereksekusi total 6 kali (2 * 3).

###  code snipet 3
Gabungan outer loop dan inner loop
```cpp
for (int i = 1; i <= 2; ++i) {
  cout << "Outer: " << i << "\n";
  for (int j = 1; j <= 3; ++j) {
    cout << " Inner: " << j << "\n";
  }
}
```
penjelasan: Setiap nilai i menyelesaikan seluruh iterasi j (1 sampai 3) sebelum lanjut ke i berikutnya

###  code snipet 4
```cpp
Tabel perkalian 1 sampai 3

for (int i = 1; i <= 3; i++) {
  for (int j = 1; j <= 3; j++) {
    cout << i * j << " ";
  }
  cout << "\n";
}
```
penjelasan: Mencetak hasil i * j secara mendatar, lalu pindah baris setiap satu baris selesai

###  code snipet 5
Pola keluaran tabel 3x3
```cpp
// 1 2 3
// 2 4 6
// 3 6 9
```
penjelasan: Gambaran susunan baris dan kolom yang dihasilkan oleh contoh tabel perkalian di atas.

## Security and Privacy
Perhitungkan jumlah iterasi berlapis saat mengolah data besar agar waktu eksekusi tidak melonjak.

## Technical Summary
- Total eksekusi inner loop adalah hasil kali jumlah putaran tiap tingkat.
- Berguna untuk mengolah tabel, matriks, dan data multidimensi.
- Gunakan nama indeks berbeda (i, j, k) agar nilai tidak saling menimpa.

## Spesifications
- Standar: C++98 ke atas (disarankan C++11 atau lebih baru)
- Header: <iostream>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Didukung penuh | Mendukung penuh perulangan bersarang |
| C++11 ke atas | Didukung penuh | Kompatibel tanpa perubahan kode |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |


## Reference
W3Schools. (n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp


