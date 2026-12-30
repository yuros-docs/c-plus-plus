---
date: 2026-12-28T08:25:00+07:00
title: Modify Pointers
group: c++
sorts: 8
terms: programing 
owner: Nayla Nurhafizah 
description: untuk mengubah nilai variabel melalui pointer.
---

## General
Pointer adalah variabel yang menyimpan alamat memori variabel yang lain. Lewat pointer, kita bisa membaca sekaligus mengubah isi variiabel aslinya.

## Attribute
Kode program:
    string food = "Pizza";          //variabel food dengan nilai "Pizza"
    string* ptr = &food;            //Pointer menyimpan alamat memori food

    cout << food << "\n";           //menampilkan nilai food, "Pizza"
    cout << &food << "\n";          //menampilkan alamat memori variabel food
    cout << *ptr << "\n";           //menampilkan nilai food melalui pointer, yaitu Pizza

    *ptr = "Hamburger";             //mengubah nilai food melalui pointer menjadi Hamburger

    cout << *ptr << "\n";           //menampilkan nilai pointer baru, yaitu Hamburger
    cout << food << "\n";           //menampilkan nilai food yang sudah berubah menjadi Hamburger

## Example
5 Contoh program:
1. Nama gunung
```
string gunung = "Rinjani";          
string* ptr = &gunung;            

cout << gunung << "\n";          
cout << &gunung << "\n";         
cout << *ptr << "\n";  

 *ptr = "Semeru";       

cout << *ptr << "\n";          
cout << gunung << "\n";      
```
    Output:     
    Rinjani
    0x...
    Rinjani
    Semeru
    Semeru

2. Jumlah kursi
```
int kursi = "42";          
int* ptr = &kursi;            

cout << kursi << "\n";          
cout << &kursi << "\n";         
cout << *ptr << "\n";  

 *ptr = "50";       

cout << *ptr << "\n";          
cout << kursi << "\n"; 

```
    Output:
    42
    0x...
    42
    50
    50

3. Nama tarian
```
string tarian = "Saman";          
string* ptr = &tarian;            

cout << tarian << "\n";          
cout << &tarian << "\n";         
cout << *ptr << "\n";  

 *ptr = "Piring";       

cout << *ptr << "\n";          
cout << tarian << "\n"; 
```
    Output:
    Saman
    0x...
    Saman
    Piring
    Piring

4. Nilai tabungan
```
int tabungan = "1000000";          
int* ptr = &tabungan;            

cout << tabungan << "\n";          
cout << &tabungan << "\n";         
cout << *ptr << "\n";  

 *ptr = "2500000";       

cout << *ptr << "\n";          
cout << tabungan << "\n"; 
```
    Output:
    1000000
    0x...
    1000000
    2500000
    2500000

5. Nama aplikasi
```
string aplikasi = "Spotify";          
string* ptr = &aplikasi;            

cout << aplikasi << "\n";          
cout << &aplikasi << "\n";         
cout << *ptr << "\n";  

 *ptr = "Canva";       

cout << *ptr << "\n";          
cout << aplikasi << "\n"; 
```
    Output:
    Spotify
    0x...
    Spotify
    Canva
    Canva
    
## Security and Privacy
Mengubah nilai melalui `*ptr` juga mengubah variabel aslinya. Pastikan pointer menunjuk variabel yang benar.

## Technical Summary
Pembahasan ini menjelaskan cara membaca dan mengubah nilai variabel asli melalui pointer menggunakan `*ptr`.

## Spesifications
Tipe data: `int`, `string`
Membaca nilai: `*ptr`
Mengubah nilai: `*ptr = nilaiBaru;

## Compability
| Aspek | Keterangan | 
| --- | --- |
| Variabel | Dapat digunakan bersama variabel |
| Fungsi | Dapat digunakan bersama fungsi |
| Array | Dapat digunakan bersama array |

## Reference
W3Schools. (n.d.). C++ modify pointers. https://www.w3schools.com/cpp/cpp_pointers_modify.asp
