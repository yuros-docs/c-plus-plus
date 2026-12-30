---
date: 2026-12-28T08:15:00+07:00
title: Structures (struct) 
group: c++
sorts: 2
terms: programing 
owner: Nayla Nurhafizah 
description: untuk menggabungkan beberapa tipe data berbeda dalam satu kelompok 
---

## General
Structures atau struct digunakan untuk mengelompokkan beberapa variabel yang saling berhubungan ke dalam satu tempat. Setiap variabel yang ada di dalam structure disebut sebagai member atau anggota struktur. Berbeda dengan array yang hanya dapat menyimpan data dengan tipe yang sama, struct memungkinkan menggabungkan berbagai tipe data, seperti int, string, dan bool dalam satu kelompok.

## Attribute
**Membuat structure** 
Untuk membuat sebuah structure, gunakan kata kunci struct, kemudian menentukan nama struktur dan menuliskan variabel-variabel yang ingin dimasukkan ke dalamnya. Setelah kurung kurawal ditutup tambahkan tanda (;).
Kode program:
  struct{
            int myNum;             // member bertipe angka bulat
            string myString;       // member bertipe teks 
        }   myStructure;           // nama variabel structure

**Mengakses member structure**
Setiap member structure diakses dengan tanda titik (.) setelah nama variabel. Dua baris pertama mengisi nilai, lalu cout untuk menampilkannya. "\n" berfungsi untuk pindah baris.
Kode program:
  myStructure.myNum = 1;
  myStructure.myString = "Hello World";

  cout << myStructure.myNum << "\n";
  cout << myStructure.myString << "\n";

**Satu structure banyak variabel**
Satu structure dapat digunakan untuk membuat beberapa variabel sekaligus dengan memisahkan namanya menggunakan tanda koma (,). Beberapa variabel dapat memiliki susunan member yang sama, tetapi menyimpan data yang berbeda.
Kode program:
  struct {
       int myNum;
       string myString;
  }   myStruct1, myStruct2, myStruct3;

Contoh:
```
    struct {
            string brand;
            string model;
            int year;
        }   myCar1, myCar2;

        myCar1.brand = "BMW";
        myCar1.model = "X5";
        myCar1.year = "1969";

        myCar2.brand = "Ford";
        myCar2.model = "Mustang";
        myCar2.year = "1969";

        cout << myCar1.brand << " " << myCar1.model << myCar1.year << "\n";
        cout << myCar2.brand << " " << myCar2.model << myCar2.year << "\n";
```
    Output:
    BMW X5 1969
    Ford Mustang 1969

Pada program tersebut, string brand digunakan untuk menyimpan merek mobil, string model digunakan untuk menyimpan model mobil, dan int yeear menyimpan tahun pembuatannya. Lalu myCar1 dan myCar2 dibuat sebagai dua variabel yang menggunakan structure yang sama, walaupun memiliki data yang berbeda. Data mobil pertama dimasukkan melalui myCar1, sedangkan data mobil kedua dimasukkan melalui myCar2. Setiap data diisi menggunakan tanda titik (.) untuk mengakses member structure, dan untuk menampilkan informasinya menggunakan cout.

## Example 
5 Contoh program:
```
1. Data karyawan
#include <iostream>
    using namespace std;

   struct karyawan {
    string nama;
    string jabatan;
    int umur;
   } ; 

   int main() {
    karyawan myKaryawan;

    myKaryawan.nama = "Ripak";
    myKaryawan.jabatan = "HRD";
    myKaryawan.umur = 30;

    cout << myKaryawan.nama << "\n";
    cout << myKaryawan.jabatan << "\n";
    cout << myKaryawan.umur ;

    return 0:
   }
```
   Output:
   Ripak
   HRD
   30

2. Data barang
```
#include <iostream>
    using namespace std;

   struct product {
    string nama;
    int harga;
   } ; 

   int main() {
    produk produk1;
    produk produk2;

    produk1.nama = "Sepatu";
    produk2.harga = 50000;

    produk1.nama = "Hijab";
    produk2.harga = 35000;

    cout << produk1.nama << " " << produk1.harga << "\n";
    cout << produk2.nama << " " << produk2.harga << "\n";

    return 0:
   }
 ```
    Output:
    Sepatu 50000
    Hijab 35000

3. Data buku
```
#include <iostream>
    using namespace std;

   struct buku {
    string judul;
    string penulis;
    int tahun;
   } ; 

   int main() {
    buku myBuku;

    myBuku.judul = "Seporsi mie ayam sebelum mati";
    myBuku.penulis= "Brian Khrisna";
    myBuku.tahun = 2025;

    cout << myBuku.judul << "\n";
    cout << myBuku.penulis << "\n";
    cout << myBuku.tahun;

    return 0:
   }    

    Output:
    Seposi mie ayam sebelum mati
    Brian Khrisna
    2025
```
4. Data mahasiswa
```
#include <iostream>
    using namespace std;

   struct siswa {
    string nama;
    int umur;
   } ; 

   int main() {
    masiswa mhs;

    mhs.nama = "Alo";
    mhs.umur = 18;

    cout << mhs.nama  << "\n";
    cout << mhs.umur;

    return 0:
   }    
```
    Output:
    Alo
    18

5. Data perpustakaan
```
#include <iostream>
    using namespace std;

   struct perpustakaan {
    string nama;
    int jumlahKoleksi;
   } ; 

   int main() {
    perpustakaan myPerpus;

    myPerpus.nama = "Perpustakaan Depok";
    myPerpus.jumlahkoleksi = 5000;

    cout << myPerpus.nama  << "\n";
    cout << myPerpus.jumlahkoleksi;

    return 0:
   }    
```
    Output:
    Perpustakaan Depok
    5000
## Security and Privacy
Struct menyimpan beberapa data dalam satu kelompok, termasuk data pribadi seperti nama dan umur pada contoh data karyawan dan mahasiswa. Setiap member diakses dengan tanda titik (.), jadi tampilkan hanya data yang diperlukan.

## Technical Summary
Pembahasan ini menjelaskan *struct* untuk mengelompokkan beberapa data berbeda tipe, meliputi pembuatan structure, akses member, dan penggunaan satu structure untuk banyak variabel.

## Spesifications
Kata kunci: `struct`
Tipe data member: `int`, `string`, `bool`

## Compability
| Aspek | Keterangan | 
| --- | --- |
| Pointer | Dapat diguunakan dengan pointer |
| Array | Dapat digunakan bersama array |
| Fungssi | Dapat digunakan bersama fungsi|


## Reference
W3Schools. (n.d.). C++ structures (struct
