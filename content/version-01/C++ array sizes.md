---
date: 2026-12-28T09:00:00+07:00
title: C++ array sizes
group: C++
sorts: 12
terms: "programing"
owner: Adya Adzra Aisyah 
description: Cara menghitung ukuran byte dan jumlah elemen array memakai operator sizeof() di C++.
---

## General
Operator `sizeof()` menghitung ukuran memori dalam byte. Untuk mengetahui jumlah elemen array statis, bagi ukuran total array dengan ukuran elemen pertamanya.

## Attribute
- Bahasa: C++
- Topik: Data Structures & Loops — Array Size
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example


###  code snipet 1
Ukuran dalam byte
```cpp
int myNumbers[5] = {10, 20, 30, 40, 50};
cout << sizeof(myNumbers);

penjelasan: Menghasilkan 20 byte apabila int berukuran 4 byte.
```
###  code snipet 2
Jumlah elemen array
```cpp
int myNumbers[5] = {10, 20, 30, 40, 50};
int getArrayLength = sizeof(myNumbers) / sizeof(myNumbers[0]);
cout << getArrayLength;
```
penjelasan: menghasilkan 5
###  code snipet 3
Batas tetap pada for
```cpp
int myNumbers[5] = {10, 20, 30, 40, 50};
for (int i = 0; i < 5; i++) {
  cout << myNumbers[i] << "\n";
}
```
penjelasan: Kurang praktis jika jumlah elemen berubah.

###  code snipet 4
Batas menyesuaikan sizeof()
```cpp
int myNumbers[5] = {10, 20, 30, 40, 50};
for (int i = 0; i < sizeof(myNumbers) / sizeof(myNumbers[0]); i++) {
  cout << myNumbers[i] << "\n";
}
```
penjelasan: Otomatis mengikuti panjang array statis.

###  code snipet 5
Alternatif dengan foreach loop
```cpp
int myNumbers[5] = {10, 20, 30, 40, 50};
for (int num : myNumbers) {
  cout << num << "\n";
}
```
penjelasan: tidak perlu menghitung panjang array secara manual.

## Security and Privacy
Rumus sizeof() tidak berlaku pada pointer.

## Technical Summary
Rumus sizeof() tidak bekerja pada pointer hasil konversi array.

## Spesifications
- Standar: C++98 ke atas (C++11+ untuk foreach)
- Header: <iostream>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Tidak didukung | Tanpa dukungan *foreach loop* |
| C++11 ke atas | Didukung penuh | Mendukung penuh seluruh contoh |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |


## Reference
W3Schools.(n.d.). C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp


