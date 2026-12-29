---
date: 2026-12-24T09:00:00+07:00
title: C++ for loop
group: c++
sorts: 2
terms: "programing"
owner: Adya Adzra Aisyah 
description: Penjelasan sintaks dan contoh dasar penggunaan for loop di C++.
---

## General
`for` loop dipakai saat jumlah perulangan sudah diketahui sejak awal terbagi menjadi tiga bagian: nilai awal, kondisi lanjut, dan pembaruan nilai setelah satu putaran selesai.


## Attribute
- Bahasa: C++
- Topik: Loops — For Loop
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++


## Example

###  code snipet 1
Struktur dasar `for` loop
```cpp
for (statement 1; statement 2; statement 3) {
  // code block to be executed
}
```
penjelasan: statement 1 berjalan sekali di awal, statement 2 menentukan syarat perulangan, dan statement 3 dijalankan setiap akhir iterasi

###  code snipet 2
Mencetak angka 0 sampai 4
```cpp
for (int i = 0; i < 5; i++) {
  cout << i << "\n";
}
```
penjelasan: Mulai dari 0, terus mencetak selama i < 5, dan menambah i satu per putaran.


###  code snipet 3
Mencetak bilangan genap dari 0 hingga 10
```cpp
for (int i = 0; i <= 10; i = i + 2) {
  cout << i << "\n";
}
```
Penjelasan: Penambahan 2 pada tiap iterasi membuat keluaran berisi 0, 2, 4, 6, 8, 10.

###  code snipet 4
Menjumlahkan angka 1 sampai 5
```cpp
int sum = 0;
for (int i = 1; i <= 5; i++) {
  sum = sum + i;
}
cout << "Sum is " << sum;
```
penjelasan: Menambahkan nilai i ke sum di setiap putaran hingga memperoleh hasil 15


###  code snipet 5
Hitung mundur dari 5 ke 1
```cpp
for (int i = 5; i > 0; i--) {
  cout << i << "\n";
}
```
penjelasan: Nilai i dikurangi satu (i--) selama masih lebih besar dari 0

## Security and Privacy
Pastikan arah perubahan variabel penghitung sesuai dengan kondisi berhenti agar tidak memicu infinite loop

## Technical Summary
- Praktis untuk perulangan dengan batas yang jelas.
- Mendukung langkah naik (++, +=) maupun turun (--).
- Variabel yang dideklarasikan di dalam kepala for hanya berlaku di dalam blok tersebut

## Spesifications
- Standar: C++98 ke atas (disarankan C++11 atau lebih baru)
- Header: <iostream>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC


## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Didukung penuh | Mendukung penuh sintaks `for` loop standar |
| C++11 ke atas | Didukung penuh | Kompatibel tanpa perubahan kode |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |


## Reference
W3Schools. (n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp


