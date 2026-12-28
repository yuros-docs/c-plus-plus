---
date: 2026-12-28
title: Function
group: Function
sorts: 12
terms: programing 
owner: Nayla Nurhafizah 
description: untuk mengelompokkan kode berdasarkan tugas tertentu agar dapat dipanggil kembali.
---

## General
Function merupakan kumpulan kode yang hanya akan dijalankan ketika fungsi dipanggil. Fungsi dapat menerima data berupa parameter untuk diolah dalamnya. Dalam C++ fungsi digunakan untuk melakukan tugas tertentu dan membantu menghindari penulisan kode yang berulang. Kode cukup dibuat satu kali, kemudiam dapat dipanggil berkali-kali ketika dibutuhkan.

**Membuat fungsi**
Untuk membuat fungsi perlu menuliska nama fungsi yang diawali dengan tipe data nilai yang dikembalikan (return type). Kemudian diikuti tanda kurung () dann isi fungsi di dalam tanda kurung kurawal {}.
Syntax:
    void myFunction() {
  // kode yang dijalankan
}
Penjelasan:
    myFunction() merupakan nama fungsi
    void merupakan tipe data yang menunjukkan bahwa fungsi tidak mengembalikan nilai.

**Panggil fungsi**
Fungsi yang sudah dibuat tidak akan langsung dijalankan. Fungsi harus dipanggil terlebih dahulu agar perintah di dalamnya dapat dieksekusi. Untuk memanggil fungsi diikut tanda () dan (;).
Contoh:
    Inside main, call myFunction():

    // Membuat fungsi
    void myFunction() {
      cout << "I just got executed!";
    }

    int main() {
     myFunction(); // memanggil fungsi
     return 0;
    }

    // Outputs "I just got executed!"

Fungsi dapat dipanggil lebih dari satu kali. Setiap kali fungsi dipanggil, seluruh perintah di dalamnya akan dijalankan kembali.
Contoh:
    void myFunction() {
     cout << "I just got executed!\n";
    }

    int main() {
     myFunction();
     myFunction();
     myFunction();
    return 0;
    }

        Output:
         I just got executed!
         I just got executed!
         I just got executed!

## Attribute
**Function Declaration and Definition**
    Declaration merupakan bagian yang berisi tipe data nilai yang dikembalikan (return type), nama fungsi, dan parameter jika ada.
    Definition merupakan bagian yang berisi isi atau perintah dalam fungsi yang akan dijalankan oleh program.
Contoh:
    void myFunction() {                 //declaration
                //isi fungsi (definition)
    }

Catatan: Jika fungsi buatan sendiri sseperti myFunction() dituliskan setelah fungsi main(), dan belum dideklarasikan sebelumnya, program akan eror.
Contoh:
    int main() {
     myFunction();
     return 0;
    }

    void myFunction() {
      cout << "I just got executed!";
    }

    // Error

Declaration dan definition dapat ditulis secara terpisah agar susunan kode lebih rapi dan mudah dibaca. Biasanya, declaration diletakkan sebelum fungsi main(), sedangkan definition ditulis setelah fungsi main(). 
Contoh:
    //Function declaration
        void myFunction();

    // The main method
        int main() {
         myFunction();  // call the function
          return 0;
    }

    // Function definition
        void myFunction() {
         cout << "I just got executed!";
    }

## Example
5 Contoh program:
1. Nama hobi
#include <iostream>
using namespace std;

void hobi() {
  cout << "Saya suka membaca buku!";
}

int main() {
  hobi();
  return 0;
}

    Output:
    Saya suka membaca buku!

2. Nama jurusan
#include <iostream>
using namespace std;

void jurusan() {
  cout << "Manajemen rekod";
}

int main() {
  jurusan();
  return 0;
}

    Output:
    Manajemen rekod

3. Status peminjaman
#include <iostream>
using namespace std;

void statusArsip() {
  cout << "Sedang dipinjam";
}

int main() {
  status arsip();
  return 0;
}

    Output:
    Sedang dipinjam

4. Jadwal pameran
#include <iostream>
using namespace std;

void jadwalPameran() {
  cout << "Pameran berlangsung hari Selasa";
}

int main() {
  jaswalPameran();
  return 0;
}

    Output:
    Pameran berlangsung hari Selasa

5. Proses pengiriman
#include <iostream>
using namespace std;

void pengiriman() {
  cout << "Paket sedang dalam perjalanan";
}

int main() {
  pengiriman();
  return 0;
}

    Output: 
    Paket sedang dalam perjalanan

## Security and Privacy
Function hanya berjalan ketika dipanggil. Pastikan fungsi sudah dideklarasikan sebelum dipanggil dan nama yang dipanggil sesuai agar program tidak error.

## Technical Summary
Pembahasan ini menjelaskan function untuk mengelompokkan kode, meliputi cara membuat, memanggil, serta memisahkan declaration dan definition.

##  Spesifications
Tipe kembali: `void`
Deklarasi: `void namaFungsi();`
Pemanggilan: `namaFungsi();`
Fungsi utama: `main()`

## Compability
Function merupakan bagian dasar C++ dan dapat digunakan bersama variabel, percabangan, perulangan, dan class.

## Reverances
W3Schools - C++ Functions. https://www.w3schools.com/cpp/cpp_pointers_modify.asp
    
