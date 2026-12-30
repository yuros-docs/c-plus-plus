---
date: 2026-12-28T08:11:38+07:00
title: C++ Enumeration 
group: c++
sorts: 3
terms: programing 
owner: Nayla Nurhafizah 
description: untuk membuat kumpulan konstanta bernama agar nilai mudah dipahami 
---

## General
Enum adalah tipe khusus untuk menyimpann sekelompok konstanta, yaitu nilai yang tidak bisa diubah saat program berjalan. Nama enum berasal dari enumeration yang artinya daftar yang disebutkan satu persatu. 
    Gunakan kata kunci enum, diikuti nama enum dan daftar itemnya yang dipisahkan koma.
        enum Level {
            LOW = 25,
            MEDIUM = 50,
            HIGH = 75
        };
    Item terakhir tidak perlu koma. Huruf kapital tidak wajib, tetapi umum dipakai agare konstanta mudah dikenali.

    Variabel myVar hanya diisi dengan salah satu item, yaitu LOW, MEDIUM, atau HIGH. Nilai pertama dalam enum dimulai dari angka 0, nilai kedua 1, dan nilai ketiga 2. Ketika variabel myVar diberi nilai MEDIUM dan ditampilkan menggunakan cout, hasilnya adalah angka 1.

        int main() {
         enum Level myVar = MEDIUM;
         cout << myVar;
         return 0;
    Menggunakan variabel myVar dan mengisinya dengan item MEDIUM. Lalu outputnya adalah angka 50. 

    Jika suatu itemm tidak diberi angka secara spesifik, maka diisi dengan angka item sebelumnya lalu ditambah 1
        enum Level {
            LOW = 5,
            Medium,         //otomatis berisi 6
            High            //otomatis berisi 7
        };
    Jadi hasil MEDIUM adalah 6 dari 5+1= 6, lalu HIGH 6+1= 7
    

## Attribute
Enum dalam switch
   Contoh kode program:
   enum Level {
      LOW = 1,
      MEDIUM,
      HIGH
    };

    int main() {
      enum Level myVar = MEDIUM;

    switch (myVar) {
     case 1:
        cout << "Low Level";
      break;
     case 2:
        cout << "Medium level";
      break;
     case 3:
        cout << "High level";
      break;
  }
  return 0;
}

Memberikan contoh program yang dimana, enum Level dibuat dengan tiga pilihan, yaitu LOW, MEDIU, dan HIGH. Setiap pilihan memiliki nilai angka yang dimulai dari 1. Kemudian variabel myVar diberikan nilai MEDIUM yang memiliki angka 2. Perintah switch memeriksa nilai tersebut dan mencocokannya dengan pilihan case yang tersedia. Karena nilainya sesuai dengan case 2, program menampilkan tulisan Medium level. Setelah itu, perintah break menghentikan proses switch dan program diakhiri dengan return 0.

## Example
1. Cuaca
```
#include <iostream>
using namespace std;

enum Cuaca {
  CERAH = 1,
  HUJAN,
  BERAWAN
};

int main() {
  enum Cuaca myWeather = HUJAN;

  switch (myWeather) {
    case 1:
      cout << "Cuaca Cerah";
      break;
    case 2:
      cout << "Cuaca Hujan";
      break;
    case 3:
      cout << "Cuaca Berawan";
      break;
  }

  return 0;
}
```
    Output:
    Cuaca hujan

2. Status pesanan
```
#include <iostream>
using namespace std;

enum Pesanan {
  MENUNGGU = 1,
  DIPROSES,
  SELESAI
};

int main() {
  enum Pesanan myOrder = DIPROSES;

  switch (myOrder) {
    case 1:
      cout << "Pesanan Menunggu";
      break;
    case 2:
      cout << "Pesanan Diproses";
      break;
    case 3:
      cout << "Pesanan Selesai";
      break;
  }

  return 0;
}
```
    Output:
    Pesanan Diproses

3. Jenis kelamin
```
#include <iostream>
using namespace std;

enum JenisKelamin {
  LAKI-LAKI = 1,
  PEREMPUAN
};

int main() {
  enum JenisKelamin myGender = PEREMPUAN;

  switch (myGender) {
    case 1:
      cout << "Laki-laki";
      break;
    case 2:
      cout << "Perempuan";
      break;
  }

  return 0;
}
```
    Output:
    Perempuan

4. Status perpustakaan
```
#include <iostream>
using namespace std;

enum Status {
  TERSEDIA = 1,
  DIPINJAM,
  HILANG
};

int main() {
  enum Status myStatus = DIPINJAM;

  switch (myStatus) {
    case 1:
      cout << "Buku Tersedia";
      break;
    case 2:
      cout << "Buku Sedang Dipinjam";
      break;
    case 3:
      cout << "Buku Hilang";
      break;
  }

  return 0;
}
```
    Output:
    Buku Sedang Dipinjam

5. Nama hari
```
#include <iostream>
using namespace std;

enum Hari {
  SENIN = 1,
  SELASA,
  RABU
};

int main() {
  enum Hari myHari = SENIN;

  switch (myHari) {
    case 1:
      cout << "Hari Senin";
      break;
    case 2:
      cout << "Hari Selasa";
      break;
    case 3:
      cout << "Hari Rabu";
      break;
  }

  return 0;
}
```
    Output:
    Hari Senin

## Security and Privacy
Enum membuat nilai berupa konstanta yang tidak bisa diubah saat program berjalan. Pastikan setiap `case` pada `switch` sesuai dengan itemnya, dan hati-hati menampilkan data pribadi.

## Technical Summary
Pembahasan ini menjelaskan *enum* untuk membuat kumpulan konstanta bernama, meliputi nilai bawaan, pemberian nilai sendiri, dan penggunaannya dalam `switch`.

## Spesifications
Kata kunci: `enum`
Tipe nilai: konstanta bilangan bulat
Nilai awal bawaan: 0

## Compability
| Aspek | Keterangan | 
| --- | --- |
| C++ | `enum` merupakan bagian dasar dari bahasa pemrograman C++ |
| Variabel | Dapat digunakan bersama variabel |
| Percabangan | Dapat digunakan bersama `if` dan `switch` |
| C++11 | Sejak C++ tersedia `enum class` dengan pemeriksaan tipe yang lebih ketat |

## Reference
​W3Schools. (n.d.). C++ enumeration (enum). https://www.w3schools.com/cpp/cpp_enum.asp
