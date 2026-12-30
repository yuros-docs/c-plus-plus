---
date: 2026-12-28T07:39:30+07:00
title: Array Code Challenge 
group: c++
sorts: 34 
terms: programing 
owner: Nayla Nurhafizah 
description: untuk menyimpan dan mengakses beberapa tipe data yang sama dalam satu variabel 
---

## General 
Array merupakan kumpulan data yang disimpan dalam satu variabel dengan tipe data yang sama. Setiap elemen di dalam aray memiliki nomor indeks yang digunakan untuk mengakses datanya. Indeks array dimulai dari angka 0, jika array memiliki lima elemen, indeks terakhir adalah 4.

## Attribute
kode program:
  #include <iostream>
  using namespace std ;

  int main() {
             //1) Declare an int array named numbers with 5 elements

            // 2) Set numbers [0] to 10
           //  3) Set numbers [4] to 50

          //   4) Print numbers [0]
         //    5) Print numbers [4]

           return 0;
        }  
Pada kode program tersebut array numbers dibuat untuk menampung lima elemen bertipe data int. Kemudian nilai 10 dimasukkan ke elemen pertama (numbers[0]) dan nilai 50 ke elemen terakhir (numbers[4]). Setelah itu, keddua nilai ditampilkan menggunakan cout.

## Example
5 Contoh program:
1. Catat tinggi badan
```
#include <iostream>
using namespace std ;

int main() {
    int heights[5];

    heights[0] = 160;
    heights[4] = 180;

    cout << heights[0] << end ;
    cout << heights[4] << end ;

    return 0;
}
```
Output: 
160
180

2. Catat harga
```
#include <iostream>
using namespace std ;

int main() {
    int prices[5];

    prices[0] = 3000;
    prices[4] = 43000;

    cout << prices[0] << end ;
    cout << prices[4] << end ;

    return 0;
}
```
Output:
3000
43000

3. Catat berat badan
```
#include <iostream>
using namespace std ;

int main() {
    int heights[5];

    weights[0] = 56;
    weights[4] = 78;

    cout << weights[0] << end ;
    cout << weights[4] << end ;

    return 0;
}
```
Output: 
56
78

4. Catat jumlah barang
```
#include <iostream>
using namespace std ;

int main() {
    int products[5];

    products[0] = 31;
    products[4] = 87;

    cout << products[0] << end ;
    cout << products[4] << end ;

    return 0;
}
```
Output:
31
87

5. Catat jumlah buku
```
#include <iostream>
using namespace std ;

int main() {
    int books[5];

    books[0] = 88;
    books[4] = 101;

    cout << books[0] << end ;
    cout << books[4] << end ;

    return 0;
}
```
Output: 
88
101

## Security and Privacy
Array di C++ tidak memeriksa batas indeks, sehingga akses di luar indeks yang valid dapat menyebabkan program crash, data rusak, atau celah keamanan. 

## Technical Summary
Pembahasan ini menjelaskan array untuk menyimpan beberapa data bertipe sama dalam satu variabel, meliputi deklarasi, pengisian nilai, dan akses elemen menggunakan indeks yang dimulai dari 0.

## Spesifications
Tipe data: int
Deklarasi: tipe nama[jumlah];
Akses elemen: nama[indeks];

## Compability
| Aspek | Keterangan | 
| --- | --- |
| Perulangan| Dapat digunakan bersama perulangan |
| Fungsi | Dapat digunakan bersama fungsi |
| Struct | Dapat digunakan bersama struct |
| Alternatif | std: array dan std: vector dapatt digunakan sebagai alternatif lain |


## Reference
- W3Schools. (n.d.). C++ arrays challenge. https://www.w3schools.com/cpp/cpp_challenges_arrays.asp
