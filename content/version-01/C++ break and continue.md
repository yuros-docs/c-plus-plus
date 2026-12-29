---
date: 2026-12-29T09:00:00+07:00
title: C++ brak and continue 
group: C++
sorts: 7
terms: "programming"
owner: Adya Adzra Aisyah 
description: Cara memakai break dan continue untuk mengatur alur for loop dan while loop di C++.
---

## General
`break` langsung menghentikan perulangan, sedangkan `continue` hanya melewati satu putaran yang sedang berjalan lalu lanjut ke putaran berikutnya.


## Attribute
- Bahasa: C++
- Topik: Loops — Break and Continue
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example


###  code snipet 1
`break` pada `for` loop:
```cpp
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    break;
  }
  cout << i << "\n";
}
```
penjelasan:Berhenti saat i == 4, sehingga hanya mencetak 0 sampai 3 

###  code snipet 2
Continue pada for loop
```cpp
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    continue;
  }
  cout << i << "\n";
}
```
penjelasan: Melewati angka 4 lalu melanjutkan hingga 9.

###  code snipet 3
Break pada while loop
```cpp
int i = 0;
while (i < 10) {
  cout << i << "\n";
  i++;
  if (i == 4) {
    break;
  }
}
```
penjelasan: Keluar dari while loop ketika i mencapai 4.

###  code snipet 4
Continue pada while loop
```cpp
int i = 0;
while (i < 10) {
  if (i == 4) {
    i++;
    continue;
  }
  cout << i << "\n";
  i++;
}
```
penjelasan: i++ wajib ditulis sebelum continue agar tidak terjebak infinite loop

###  code snipet 5
Berhenti saat target ditemukan 
```cpp
for (int i = 1; i <= 10; i++) {
  if (i == 7) {
    cout << "Ketemu: " << i << "\n";
    break;
  }
}
```
penjelasan: Menghemat iterasi setelah nilai yang dicari ditemukan.

## Security and Privacy
Pada while loop, pastikan variabel kontrol tetap diperbarui sebelum continue.

## Technical Summary
- break keluar dari loop terdekat.
- continue melompati sisa kode pada iterasi yang sedang berjalan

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
W3Schools. (n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp
