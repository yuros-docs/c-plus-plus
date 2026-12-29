---
date: 2026-12-29T09:00:00+07:00
title: C++ fot loop code challenges 
group: C++
sorts: 6
terms: "programing"
owner: Adya Adzra Aisyah 
description: Latihan menulis for loop di C++ untuk menghitung dari 1 sampai 5.
---

## General
Latihan singkat menyusun `for` loop di dalam `main()` agar mencetak angka `1` sampai `5` menggunakan `cout`.

## Attribute
- Bahasa: C++
- Topik: Loops — For Loop Code Challenge (Count to 5)
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example

###  code snipet 1
Nilai awal:
```cpp
int i = 1;
```
penjelasan: Menetapkan angka pertama hitungan

###  code snipet 2
Kondisi berhenti 
```cpp
i <= 5
```
penjelasan: Loop terus berjalan selama i belum melewati 5.

###  code snipet 3
Pembaruan nilai 
```cpp
i++
```
penjelasan: Menambah i satu per satu.

###  code snipet 4
Perintah cetak 
```cpp
cout << i << "\n";
```
penjelasan: Menampilkan i di baris baru.

###  code snipet 5
kode lengkap 
```cpp
#include <iostream>
using namespace std;

int main() {
  for (int i = 1; i <= 5; i++) {
    cout << i << "\n";
  }

  return 0;
}
```
penjelasan: Menggabungkan semua langkah menjadi program utuh.

## Security and Privacy
Periksa kembali syarat berhenti dan kenaikan i

## Technical Summary
- Menguji penulisan tiga bagian for loop.
- Mengembalikan 0 dari main() sebagai tanda program selesai norma

## Spesifications
- Standar: C++98 ke atas (disarankan C++11 atau lebih baru)
- Header: <iostream>
-Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Didukung penuh | Mendukung penuh |
| C++11 ke atas | Didukung penuh | Mendukung penuh |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |


## Reference
W3Schools.(n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp

