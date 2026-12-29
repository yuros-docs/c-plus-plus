---
date: 2026-12-28
title: Deference
group: Pointers
sorts: 7
terms: programing 
owner: Nayla Nurhafizah 
description: untuk mengakses nilai yang tersimpan pada alamat memori yang ditunjuk pointer.
---

## General
Deference merupakan cara untuk menggunakan pointer dalam mengambil nilai dari variabel yang ditujuknya. Jika sebelumnya pointer digunakan untuk mendapatkan alamat memori suatu variabel dengan operator (&), deference menggunakan operator (*) untuk mendapatkan nilai dari variabel tersebut.

## Attribute
Kode program:
    string food = "Pizza";  // Variabel "Pizza"
    string* ptr = &food;    // menyimpan alamat memori dari variabel

    cout << ptr << "\n";    //menampilkan alamat memori dari variabel food (0x6dfed4)
    cout << *ptr << "\n";   //menampilan nilai yang tersimpan pada variabel food melalui ptr "Pizza"

Catatan: Tanda * memiliki dua fungsi yang berbeda dalam kode C++. Ketika digunakan dalam deklarasi, seperti string* ptr, tanda * berfungsi untuk membuat variabel pointer. Sedangkan ketika digunakan di luar deklarasi, seperti *ptr, tanda * berfungsi sebagai operator dereference untuk mengambil nilai dari variabel yang ditunjuk oleh pointer.

## Example
5 Contoh program:
1. Nama penyanyi
string penyanyi = "Joji";
string* ptr = &penyanyi;

cout << ptr << "\n";
cout << *ptr << "\n";

    Output: 
    0x61fef08
    Joji

2. Nama organisasi
string organisasi = "PUSAKA";
string* ptr = &PUSAKA;

cout << ptr << "\n";
cout << *ptr << "\n";

    Output:
    0x61fef03
    PUSAKA

3. Nama alat musik
string alat musik = "Piano";
string* ptr = &alamat musik;

  cout << ptr << "\n";
  cout << *ptr << "\n";

    Output:
    0x61fef01
    Piano

4. Nama karakter
string karakter = "Marsha";
  string* ptr = &karakter;

  cout << ptr << "\n";
  cout << *ptr << "\n";

    Output:
    0x61fef04
    Marsha

5. Nama kue
string penyanyi = "Raisa";
  string* ptr = &penyanyi;

  cout << ptr << "\n";
  cout << *ptr << "\n";

## Security and Privacy 
Dereference dengan operator `*` membuka nilai yang tersimpan pada alamat yang ditunjuk pointer. Pastikan pointer menunjuk variabel yang benar agar nilai yang ditampilkan sesuai.

## Technical Summary
Pembahasan ini menjelaskan dereference untuk mengambil nilai dari alamat yang disimpan pointer menggunakan operator `*`.

## Spesifacitions
Tipe data: `string`
Operator alamat: `&`
Operator dereference: `*`

## Compability
Dereference digunakan bersama pointer pada berbagai tipe data dan didukung GCC, Clang, serta MSVC.

## Refences
W3Schools - C++ Pointers-Deference. https://www.w3schools.com/cpp/cpp_pointers_dereference.asp
