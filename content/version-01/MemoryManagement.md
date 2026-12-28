---
date: 2026-12-28
title: Memory Management
group: Memory Mgmt
sorts: 9
terms: programing 
owner: Nayla Nurhafizah 
description: untuk mengatur penggunaan dan pengelolaan materi selama program berjalan.
---

## General
Manajemen memori adalah cara mengatur seberapa banyak memorii yang dipakai program dan bagaimana memakainya, mulai dari menyiapkannya, menggunakan, sampai melepaskannya ketika sudah tidak dibutuhkan. 
**Memori di C++**
Saat membuat variabel, misalnya int myNumber = 10; , compiler otomatis menyediakan tempat di memori untuk menyimpan angka bulat tersebut. Untuk variabel biasa seperti ini tidak perlu mengatur memorinya sendiri.
**Mengecek ukuran memori**
Operator sizeof digunakan untuk melihat berapa byte yang digunakan dalam suatu variabel atau tipe data. 

## Attribute
Kode program:
    #include <iostream>
    using namespace std;

    int main() {                                    
     int myInt;                         //variabel bertipe data integer
     float myFloat;                     //variabel bertipe data float
     double myDouble;                   //variabel bertipe data double
     char myChar;                       //variabel bertipe data char

     cout << sizeof(myInt) << "\n";     //menampilkan ukuran memori myInt 4 bytes 
     cout << sizeof(myFloat) << "\n";   //menampilkan ukuran memori myFloat 4 bytes
     cout << sizeof(myDouble) << "\n";  //menampilkan ukuran memori myDouble 8 bytes
     cout << sizeof(myChar) << "\n";    //menampilkan ukuran memori myChar 1 byte

     return 0;
    }

## Example
5 Contoh program:
1. Memori data nilai
#include <iostream>
    using namespace std;

int main() {                                    
    int nilai;                        
    float rataRata;                     
    double totalNilai;                   
    char grade;                      

    cout << sizeof(nilai) << "\n";     
    cout << sizeof(rataRata) << "\n";   
    cout << sizeof(totalNilai) << "\n";  
    cout << sizeof(grade) << "\n";    

    return 0;
    }

    Output:
    4 bytes
    4 bytes
    8 bytes
    1 bytes

2. Memori data keuangan
#include <iostream>
    using namespace std;

int main() {                                    
    int jumlahTransaksi;                        
    float diskon;                     
    double saldoRekening;                   
    char kodeTransaksi;                      

    cout << sizeof(jumlahTransaksi) << "\n";     
    cout << sizeof(diskon) << "\n";   
    cout << sizeof(saldoRekening) << "\n";  
    cout << sizeof(kodeTransaksi) << "\n";    

    return 0;
    }

    Output:
    4 bytes
    4 bytes
    8 bytes
    1 bytes

3. Memori data tanaman
#include <iostream>
    using namespace std;

int main() {                                    
    int jumlahTanaman;                        
    float tinggiTanaman;                     
    double luasTanaman;                   
    char kodeTanaman;                      

    cout << sizeof(jumlahTanaman) << "\n";     
    cout << sizeof(tinggiTanaman) << "\n";   
    cout << sizeof(luasTanaman) << "\n";  
    cout << sizeof(kodeTanaman) << "\n";    

    return 0;
    }

    Output:
    4 bytes
    4 bytes
    8 bytes
    1 bytes

3. Memori data olahraga
#include <iostream>
    using namespace std;

int main() {                                    
    int jumlahPemain;                        
    float tinggiLompatan;                     
    double waktuPertandingan;                   
    char posisiPemain;                      

    cout << sizeof(jumlahPemain) << "\n";     
    cout << sizeof(tinggiLompatan) << "\n";   
    cout << sizeof(waktuPertandingan) << "\n";  
    cout << sizeof(posisiPemain) << "\n";    

    return 0;
    }

    Output:
    4 bytes
    4 bytes
    8 bytes
    1 bytes

4. Memori data kesehatan
#include <iostream>
    using namespace std;

int main() {                                    
    int jumlahPasien;                        
    float suhuTubuh;                     
    double beratBadan;                   
    char golonganDarah;                      

    cout << sizeof(jumlahPasien) << "\n";     
    cout << sizeof(suhuTubuh) << "\n";   
    cout << sizeof(beratBadan) << "\n";  
    cout << sizeof(golonganDarah) << "\n";    

    return 0;
    }

    Output:
    4 bytes
    4 bytes
    8 bytes
    1 bytes

5. Memori data fotografi
#include <iostream>
    using namespace std;

int main() {                                    
    int jumlahFoto;                        
    float resolusiGambar;                     
    double ukuranPenyimpanan;                   
    char formatFoto;                      

    cout << sizeof(jumlahFoto) << "\n";     
    cout << sizeof(resolusiGambar) << "\n";   
    cout << sizeof(ukuranPenyimpanan) << "\n";  
    cout << sizeof(formatFoto) << "\n";    

    return 0;
    }

    Output:
    4 bytes
    4 bytes

## Security and Privacy
Setiap variabel menggunakan memori dengan ukuran tertentu yang dapat dicek dengan `sizeof`. Data pada contoh, seperti keuangan dan kesehatan, termasuk data pribadi sehingga perlu digunakan dengan hati-hati

## Technical Summary
*Pembahasan ini menjelaskan *memory management* dan penggunaan `sizeof` untuk mengetahui ukuran memori suatu variabel atau tipe data.

## Specifications
Tipe data: `int`, `float`, `double`, `char`
Operator: `sizeof`
Satuan: byte
Ukuran umum: 4, 4, 8, dan 1 byte

## Reverances
W3Schools - C++ Memory Management. https://www.w3schools.com/cpp/cpp_memory_management.asp
