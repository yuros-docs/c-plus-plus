---
date: 2026-12-28
title: Pointers
group: Pointers
sorts: 6
terms: programing 
owner: Nayla Nurhafizah 
description: untuk menyimpan alamat memori dari variabel lain
---

## General
Pointer adalah variabel yang menyimpan alamat memori dan variabel lain sebagai nilainya. Pointer menunjuk ke tipe data tertentu (seperti int atau string) dengan tipe data yang sama dan dibuat menggunakan tanda (*). Alamat memori dari variabel yang digunakan variabel digunakan diperoleh dengan operator &, lalu disimpan ke dalam pointer. 

## Attribute
Kode program:
    string food = "Pizza";      //variabelnya adalah food dengan tipe data string berisi teks "Pizza"
    string* ptr = &food;       // variabel pointer adalah ptr yang menyimpan alamat memori dari variabel food, tanda (*) menujukkan ptr merupakan pointer, sedangkan &
                                 digunakan untuk mengambil alamat memori food

    cout << food << "\n";     //untuk menampilkan nilai variabel food, yaitu "Pizza"
    cout << &food << "\n";    //untuk menampilkan alamat memori tempat variabel food
    cout << ptr << "\n";      //untuk menampilkan alamat memori variabel food melalui pointer ptr. Hasilnya sama dengan kode sebelumnya karena pointer menyimpan alamat memori food (0x6dfed4)

Penulisan pointer memiliki tiga bentuk, yaitu string* mystring, string *mystring, dan string * my string. Ketiganya memilki fungsi yang sama, namun penulisan pertama lebih disarankan karena lebih umum digunakan.

## Example
5 Contoh program:
1. Nama Museum
string museum = "Museum Wayang";
string* ptr = &museum;

cout << museum << "\n";
cout << &museum << "\n";
cout << ptr << "\n";

    Output:
    Museum Wayang
    0x6dfed4
    0x6dfed4

2. Jumlah pengunjung
int pengunjung = 500;
int* ptr = &pengunjung;

cout << pengunjung << "\n";
cout << &pengunjung << "\n";
cout << ptr << "\n";

    Output:
    500
    0xdfed5
    0xdfed5

3. Nama dokumen
string dokumen = "Keuangan";
string* ptr = &dokumen;

cout << dokumen << "\n";
cout << &dokumen << "\n";
cout << ptr << "\n";

    Output:
    Keuangan
    0x6dfed6
    0x6dfed6

4. Nama planet
string planet = "Jupiter";
string* ptr = &planet;

cout << planet << "\n";
cout << &planet << "\n";
cout << ptr << "\n";

    Output:
    Jupiter
    0x6dfed7
    0x6dfed7

5. Jumlah sayur
int sayur = 356;
int* ptr = &sayur;

cout << sayur << "\n";
cout << &sayur << "\n";
cout << ptr << "\n";

    Output:
    356
    0xdfed8
    0xdfed8

## Security and Privacy
Pointer yang tidak diinisialisasi atau menunjuk variabel yang sudah tidak ada dapat menyebabkan crash dan celah keamanan.

## Technical Summary
Pembahasan ini menjelaskan *pointer* sebagai variabel yang menyimpan alamat memori, meliputi deklarasi, pengambilan alamat, dan penulisan pointer.

## Specifications
Tipe data: `int`, `string`
Deklarasi: `tipe* ptr = &variabel;`
Operator alamat: `&`

## Compability
Pointer merupakan bagian dasar C++ dan dapat digunakan bersama variabel, array, fungsi, dan memori dinamis.

## References
W3Schools - C++ Pointers. https://www.w3schools.com/cpp/cpp_pointers.asp 

