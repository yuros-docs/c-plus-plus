---
date: 2026-12-28
title: References - Create References
group: References
sorts: 4
terms: programing 
owner: Nayla Nurhafizah 
description: untuk membuat nama lain yang merujuk pada variabel yang ada
---

## General
**Membuat references**
Refereence adalah variabel yang digunakan sebagai nama lain (alias) dari variabel yang sudah ada. Reference dibuat menggunakan tanda (&). Dengan reference, dua nama variabel dapat digunakan untuk merujuk pada nilai yang sama.
Kode program:
    string food = "Pizza";          //membuat variabel bernama food yang bernilai "Pizza".
    string &meal = food;            //membuat reference bernama meal yang merujuk pada variabel food.

    cout << food << "\n";           
    cout << meal << "\n";
Varibel food dan meal digunakan untuk menampilkan nilai yang sama "Pizza". Meskipun menggunakan dua nama yang berbeda, keduanya mengacu pada lokasi memori yang sama dan akan menghasilkan output yang sama.

## Atribute
**Mengubah nilai melalui reference** 
Jika nilai dari variabel reference diubah, nilai variabel aslinya juga akan ikut berubah. Begitu juga sebaliknya, karena keduanya mengacu pada lokasi memori yang sama.
Contoh program:
    string food = "Pizza";          //membuat variabel bernama food yang bernilai "Pizza".
    string &meal = food;            //membuat reference bernama meal yang merujuk pada variabel food.

    meal = "Burger";                //mengubah nilai meal dan food menjadi "Burger"

    cout << food << "\n";           
    cout << meal << "\n";
Karena meal dan food mengacu pada lokasi memori yang sama, maka nilai food juga sehingga menghasilkan nilai "Burger".

## Example
5 Contoh program:
1. Nama ssekolah (reference)
string sekolah = "Citra Negara";         
string &edukasi = sekolah;           

cout << sekolah << "\n";           
cout << edukasi << "\n";

    Output:
    Citra Negara
    Citra Negara

2. Mengubah nama bunga
string bunga = "Tulip";         
string &tanaman = bunga;  

tanaman = "Melati";

cout << bunga << "\n";           
cout << tanaman << "\n";

    Output:
    Melati 
    Melati

3. Nama guru (reference)
string guru = "Jasmine";         
string &nama = guru;           

cout << guru << "\n";           
cout << nama << "\n";

    Output:
    Jasmine
    Jasmine

4. Mengubah nama ruangan
string ruangan = "Kelas";         
string &tempat = ruangan;  

tempat = "Perpustakaan";

cout << ruangan << "\n";           
cout << tempat << "\n";

    Output:
    Perpustakaan
    Perpustakaan

5. Mengubah nama pakaian
string pakaian = "Kardigan";         
string &baju = pakaian;  

baju = "Kemeja";

cout << pakaian << "\n";           
cout << baju << "\n";

    Outpu:
    Kemeja
    Kemeja

## Privacy and Security
Perubahan pada reference juga mengubah variabel aslinya, karena keduanya mengacu pada lokasi memori yang sama. Ubah nilai melalui reference hanya jika data asli memang ingin diubah.

## Technical Summary
Pembahasan ini menjelaskan reference sebagai nama lain dari variabel yang sudah ada, meliputi cara membuatnya dan mengubah nilai asli melalui reference.

## Specifications
Tipe data: `string`
Deklarasi: `tipe &nama = variabel;`
Tidak dapat dipindahkan ke variabel lain

## Compability
Reference merupakan bagian dasar C++ dan dapat digunakan bersama variabel, fungsi, dan struct.

## References
W3School - C++ References. https://www.w3schools.com/cpp/cpp_references.asp 
