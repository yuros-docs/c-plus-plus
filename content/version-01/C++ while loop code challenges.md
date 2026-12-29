---
date: 2026-12-29T09:00:00+07:00
title: C++ while loop code challenge 
group: C++
sorts: 11
terms: "programing"
owner: Adya Adzra Aisyah 
description: Latihan menyusun while loop di C++ untuk menghitung angka 1 sampai 5 di dalam main().
---

## General
Latihan ini meminta penyusunan `while` loop di dalam `main()` untuk mencetak angka `1` sampai `5` secara berurutan.

## Attribute
- Bahasa: C++
- Topik: Loops — While Loop Code Challenge (Count from 1 to 5)
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example

###  code snipet 1
Langkah 1 — deklarasi dan nilai awal:
```cpp
int i = 1;
```
penjelasan: Menyiapkan variabel int bernama i dengan nilai awal 1. 

###  code snipet 2
Langkah 2 kondisi perulangan 
```cpp
while (i <= 5) {
```
penjelasan: Menjalankan blok while selama nilai i kurang dari atau sama dengan 5.

###  code snipet 3
Langkah 3 mencetak nilai 
```cpp
  cout << i << "\n";
```
  penjelasan: Menampilkan nilai i pada setiap putaran di dalam perulangan. 

###  code snipet 4
Langkah 4 — menaikkan nilai i
```cpp
  i++;
}
```
penjelasan: Menambah i sebesar 1 pada tiap iterasi agar kondisi berhenti tercapai

###  code snipet 5
Susunan lengkap di dalam main()
```cpp
#include <iostream>
using namespace std;

int main() {
  int i = 1;

  while (i <= 5) {
    count<< i << "\n";
    i++;
  }

  return 0;
}
```
penjelasan: Menggabungkan keempat instruksi menjadi program C++ yang utuh.

## Security and Privacy
Pastikan kenaikan i++ tetap ada di dalam loop agar tidak memicu infinite loop.

## Technical Summary
- Menguji pemahaman inisialisasi, kondisi berhenti, keluaran, dan pembaruan pada while loop.  
- Mengembalikan 0 dari main() menandakan eksekusi berjalan normal. 

## Spesifications
- Standar: C++98 ke atas (disarankan C++11 atau lebih baru)
- Header: <iostream>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Didukung penuh | Mendukung penuh |
| C++11 ke atas | Didukung penuh | Mendukung penuh |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |


## Reference
W3Schools.(n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp



