---
date: 28, Desember, 2026
title: C++ array real life examples 
group: C++
sorts: 13
terms: "programing"
owner: Adya Adzra Aisyah 
description: Contoh penggunaan array di C++ untuk menghitung rata-rata usia dan mencari nilai minimum atau maksimum.
---

## General
Bagian ini mencontohkan pengolahan data numerik pada array, seperti menghitung rata-rata usia dan mencari nilai terendah maupun tertinggi.


## Attribute
- Bahasa: C++
- Topik: Data Structures — Arrays Real-Life Examples
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example


###  code snipet 1
Menghitung rata-rata usia:
```cpp
int ages[8] = {20, 22, 18, 35, 48, 26, 87, 70};
float avg, sum = 0;
int length = sizeof(ages) / sizeof(ages[0]);
for (int age : ages) {
  sum += age;
}
avg = sum / length;
cout << "The average age is: " << avg << "\n";
```
penjelasan: Menjumlahkan seluruh nilai lalu membagi dengan banyaknya elemen.

###  code snipet 2
mencari usia terendah 
```cpp
int ages[8] = {20, 22, 18, 35, 48, 26, 87, 70};
int lowestAge = ages[0];
for (int age : ages) {
  if (lowestAge > age) {
    lowestAge = age;
  }
}
cout << "The lowest age is: " << lowestAge << "\n";
```
penjelasan: Memperbarui lowestAge setiap menemukan angka yang lebih kecil.

###  code snipet 3
Akumulasi dan panjang array
```cpp
int length = sizeof(ages) / sizeof(ages[0]);
for (int age : ages) {
  sum += age;
}
```
penjelasan: Menjaga pembagi tetap akurat sesuai ukuran array.

###  code snipet 4
Logika pencarian minimum
```cpp
int lowestAge = ages[0];
for (int age : ages) {
  if (lowestAge > age) {
    lowestAge = age;
  }
}
```
penjelasan: Menjadikan elemen pertama sebagai pembanding awal.

###  code snipet 5
mencari usia tertinggi 
```cpp
int ages[8] = {20, 22, 18, 35, 48, 26, 87, 70};
int highestAge = ages[0];
for (int age : ages) {
  if (highestAge < age) {
    highestAge = age;
  }
}
cout << "The highest age is: " << highestAge << "\n";
```
penjelasan: Variasi pencarian nilai maksimum

## Security and rivacy
Pastikan array tidak kosong sebelum mengakses ages[0].

## Technical Summary
- Pakai float atau double agar hasil rata-rata tidak terpotong.
- Ambil elemen pertama sebagai titik awal perbandingan.

## Spesifications
- Standar: C++11 atau lebih baru
- Header: <iostream>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
- C++98 / C++03: Ganti foreach dengan for klasik.
- C++11 ke atas: Mendukung penuh seluruh contoh.
- Compiler: Berjalan baik di GCC (g++), Clang, dan MSVC.

## Reference
W3Schools. C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp

