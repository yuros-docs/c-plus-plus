---
date: 28, Desember, 2026
title: C++ for loop examples 
group: C++
sorts: 5
terms: "programing"
owner: Adya Adzra Aisyah 
description: Contoh penerapan for loop di C++ untuk deret angka, bilangan genap dan ganjil, pangkat dua, serta tabel perkalian.
---

## General
Bagian ini merangkum beberapa contoh praktis `for` loop di C++, mulai dari hitungan kelipatan sepuluh, bilangan genap dan ganjil, deret pangkat dua hingga 512, sampai tabel perkalian.

## Attribute
- Bahasa: C++
- Topik: Loops — For Loop Examples
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example


###  code snipet 1
Menghitung sampai `100` dengan kelipatan `10`:
```cpp
for (int i = 0; i <= 100; i += 10) {
  cout << i << "\n";
}
```
penjelasan:Nilai i bertambah 10 setiap iterasi 

###  code snipet 2
Mencetak bilangan genap 0 sampai 10
```cpp
for (int i = 0; i <= 10; i = i + 2) {
  cout << i << "\n";
}
```
penjelasan: Menghasilkan 0, 2, 4, 6, 8, 10.

###  code snipet 3
Mencetak bilangan ganjil 1 sampai 10
```cpp
for (int i = 1; i <= 10; i = i + 2) {
  cout << i << "\n";
}
```
output: Menghasilkan 1, 3, 5, 7, 9.###  code snipet 4

###  code snipet 5
Tabel perkalian angka 2
```cpp
int number = 2;
int i;

for (i = 1; i <= 10; i++) {
  cout << number << " x " << i << " = " << number * i << "\n";
}
```
penjelasan: Menampilkan hasil perkalian 2 dengan 1 hingga 10.

## Security and Privacy
Pastikan operator pembaruan sesuai dengan batas akhir agar tidak terjadi infinite loop

## Technical Summary
- Mendukung langkah penjumlahan (+=) maupun perkalian (*=).
- Variabel penghitung boleh dideklarasikan di luar for.
- Sesuai untuk kebutuhan deret angka dan tabel.

## Spesifications
- Standar: C++98 ke atas (disarankan C++11 atau lebih baru)
- Header: <iostream>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
- C++98 / C++03: Mendukung penuh seluruh contoh.
- C++11 ke atas: Kompatibel tanpa perubahan kode.
- Compiler: Berjalan baik di GCC (g++), Clang, dan MSVC.

## Reference

list of reference for documentation compilation, Use APA Style of citation
W3Schools.C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp

