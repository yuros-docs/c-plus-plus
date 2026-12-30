---
date: 2026-12-28T09:00:00+07:00
title: "C++ Introduction"
group: "C++"
sorts: 9
terms: "programming"
owner: Bilqis Nurjasmine
description: "Kenalan santai sama bahasa pemrograman C++, kenapa performanya kencang banget, dan dipakainya buat bikin apa aja."
---

## General
**C++** adalah bahasa pemrograman lintas platform (*cross-platform*) yang terkenal karena kecepatannya dalam membangun aplikasi berperforma tinggi. Bahasa ini diciptakan oleh Bjarne Stroustrup sebagai pengembangan dari bahasa C, sehingga ngasih kebebasan dan kendali penuh buat programmer mengatur memori serta sumber daya komputer.

Karena nggabungin kecepatan pemrograman tingkat rendah sama konsep **OOP (Object-Oriented Programming)** yang rapi, C++ jadi salah satu bahasa paling populer di dunia. Bahasa ini dipakai di balik sistem operasi komputer, tampilan antarmuka grafis (GUI), *game engine* kelas berat, sampai sistem perangkat keras tertanam (*embedded systems*). Plus, kalau udah paham C++, belajar C, C#, atau Java bakal terasa jauh lebih gampang karena gaya penulisannya mirip banget.

## Attribute
- **Cross-Platform:** Kode C++ bisa dikompilasi dan jalan lancar di Windows, Linux, maupun macOS.
- **Performa Super Ngebut:** Ngasih akses langsung ke pengelolaan memori dan hardware biar program jalan secepat mungkin.
- **Object-Oriented Programming (OOP):** Bikin struktur kode lebih rapi dan gampang dipakai ulang lewat konsep `class` dan `object`.
- **Portabel:** Program yang ditulis sesuai standar C++ gampang dipindahin ke berbagai jenis perangkat.
- **Dekat Sama Bahasa Populer Lain:** Sintaksnya serumpun sama C, Java, dan C# sehingga gampang pindah-pindah bahasa.

## Example
Ini beberapa contoh kode simpel buat lihat gambaran dasar program C++:

### code snipet 1
```cpp
// Program C++ paling dasar buat nampilin kalimat sapaan
#include <iostream>
using namespace std;

int main() {
  cout << "Halo, kenalan dulu sama bahasa C++!";
  return 0;
}
```

### code snipet 2
```cpp
// Nyoba ngitung luas persegi panjang pakai variabel sederhana
#include <iostream>
using namespace std;

int main() {
  int panjang = 12;
  int lebar = 5;
  cout << "Luas persegi panjang: " << panjang * lebar;
  return 0;
}
```

### code snipet 3
```cpp
// Gambaran singkat konsep OOP (Class dan Object) di C++
#include <iostream>
using namespace std;

class Mahasiswa {
  public:
    string nama = "Bilqis Nurjasmine";
};

int main() {
  Mahasiswa mhs;
  cout << "Nama mahasiswa: " << mhs.nama;
  return 0;
}
```

### code snipet 4
```cpp
// Pemakaian tipe data angka bulat dan desimal
#include <iostream>
using namespace std;

int main() {
  int jumlahUnit = 4;
  double hargaSatuan = 12500.50;
  cout << "Total biaya: " << jumlahUnit * hargaSatuan;
  return 0;
}
```

### code snipet 5
```cpp
// Contoh pengecekan kondisi sederhana pakai if
#include <iostream>
using namespace std;

int main() {
  int nilai = 88;
  if (nilai >= 75) {
    cout << "Status: Lulus";
  }
  return 0;
}
```

## Security and Privacy
Karena C++ ngasih kendali penuh soal alokasi memori dan *pointer*, kalau kurang teliti ngatur batas data bisa muncul celah keamanan kayak *buffer overflow* atau *memory leak*. Di C++ modern, biasakan pakai fitur aman bawaan seperti `std::string`, `std::vector`, dan *smart pointers* biar pengelolaan memorinya lebih terjaga.

## Technical Summary
C++ termasuk bahasa yang dikompilasi langsung ke bahasa mesin (*compiled language*). Artinya, kode yang kita tulis nggak butuh mesin virtual tambahan kayak Java, melainkan langsung diterjemahkan jadi file biner asli yang dieksekusi langsung oleh prosesor komputer—makanya responsnya kencang dan hemat sumber daya.

## Spesifications
- **Pencipta & Tahun Rilis:** Bjarne Stroustrup (1985).
- **Gaya Pemrograman:** Multi-paradigma (Prosedural, OOP, Generik, Fungsional).
- **Standar Resmi:** ISO/IEC 14882 (C++11, C++14, C++17, C++20, C++23).
- **Ekstensi File:** `.cpp`, `.cc`, `.cxx` buat kode utama dan `.h`, `.hpp` buat file header.

## Compability

| Bidang / Platform | Dukungan C++ | Keterangan |
| :--- | :--- | :--- |
| Sistem Operasi Desktop & Server | Penuh | Bisa dikompilasi pakai GCC, Clang, maupun Microsoft Visual C++ (MSVC). |
| Pengembangan Gim & Grafis | Sangat Tinggi | Jadi tulang punggung *game engine* besar seperti Unreal Engine. |
| Mikrokontroler & IoT | Sangat Tinggi | Dipakai luas di papan pengembangan seperti Arduino dan ESP32. |
| Kompatibilitas Bahasa C | Tinggi | Sebagian besar kode dan pustaka bahasa C bisa langsung dipakai di C++. |

## Reference
- Refsnes Data. (2026). *C++ Introduction*. W3Schools. https://www.w3schools.com/cpp/cpp_intro.asp
- International Organization for Standardization. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020).
