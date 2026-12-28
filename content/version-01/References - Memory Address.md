---
date: 2026-12-28
title: References - Memory Address
group: References
sorts: 5
terms: programing 
owner: Nayla Nurhafizah 
description: untuk membuat mengetahui lokasi penyimpanan suatu variabel di dalam memori
---

## General
Memory address adalah alamat lokasi penyimpanan suatu variabel di dalam memori komputer. Setiap variabel yang dibuat dalam C++ akan memiliki alamat memori sendiri. Ketika sebuah nilai dimasukkan ke dalam variabel maka akan disimpan pada alamat memori tersebuyy. Untuk mengetahui alamat memori suatu variabel, dapat menggunakan operator &. Hasilnya berupa alamat alamat tempat variabel tersebuy disimpan.

## Attribute
Kode program:
    string food = "Pizza";              //membuat variabel food dengan tipe data string berisi teks "Pizza"
    cout << &food;                      //&food untuk mendapatkan alamat memori dari variabel food, lalu hasil yang ditampilkan adalah 0x6fded4
Catatan: alamat memori ditampilkan dalam bentuk heksadesimal (0x...), hasil alamat memori yang muncul pada program mungkin berbeda-beda setiap kali dijalankan.
Mengethui alamat memori berguna karena berkaitan dengan References dan Pointers dalam C++. Keduanya memungkikan mengakses dan mengelola data yang tersimpan di dalam memori komputer. Penggunanya juga dapat membantu mengurangi jumlah kode dan meningkatkan peforma program.

## Example
5 Contoh program:
1. Alamat memori umur
int umur = 25;              
cout << &umur;       

    Output:
    0x6fded0

2. Alamat memori negara
string negara = "Malaysia";              
cout << &negara;       

    Output:
    0x7ffe12

3. Alamat memori jarak
double jarak = 15.55;              
cout << &jarak;       

    Output:
    0x7ffe28

4. Alamat memori makanan
string makanan = "Kue";              
cout << &makanan;       

    Output:
    0x7ffe16

5. Alamat memori stok
int stok = 95;              
cout << &stok;       

    Output:
    0x7ffe12

## Privacy and Security
Operator `&` menampilkan lokasi penyimpanan variabel di memori. Tampilkan alamat memori hanya jika diperlukan, misalnya saat mempelajari references dan pointers.

## Technical Summary
Pembahasan ini menjelaskan memory address, yaitu lokasi penyimpanan variabel di memori, serta cara menampilkannya menggunakan operator `&`.

## Specificatios
Tipe data: `int`, `double`, `string`
Operator: `&`
Format tampilan: heksadesimal
Nilai alamat: dapat berbeda setiap program dijalankan

## Compability
Operator `&` dapat digunakan pada GCC, Clang, dan MSVC bersama variabel, reference, dan pointer.

## References
W3School - C++ References-Memory Address. https://www.w3schools.com/cpp/cpp_references_memory.asp 
