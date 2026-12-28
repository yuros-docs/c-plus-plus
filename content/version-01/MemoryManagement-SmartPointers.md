---
date: 2026-12-28
title: Smart pointer
group: Memory Mgmt
sorts: 11
terms: programing 
owner: Nayla Nurhafizah 
description: untuk mengelola memori secara otomatis agar penggunaannya lebih aman.
---

## General
Di materi new and delete, memori yang dipesan dengan new harus dibebaskan dengan delete,  kalau tidak memory akan leak. Pada materi Pointer "pintar" yang cara menggunakan mirip pointer biasa,tapi membebaskan memori otomatis saat sudah tidak dipakai. 
Untuk menggunakannya, tambahkan: #include <memory>. 
Mana yang sebaiknya digunakan?
    Gunakan unique_ptr sebagai pilihan utama karena lebih sederhana dan cepat.
    Gunakan shared_ptr ketika beberapa bagian program perlu menggunakan memori yang sama.

## Attribute
Dua jenis yang paling umum adalah unique_ptr dan shared_ptr
**Unique_ptr** merupakan smart pointer yang hanya memiliki satu pemiliki untuk suatu memori. Memorinya dibebaskan saat pointer keluar dai scope (jangkauannya), misalnya saat fungsi selesai.
Contoh:
    unique_ptr<int> ptr(new int(25));
    cout << *ptr;

Nilainya diambil dengan (*), sama seperti pointer biasa. Bedanya tidak perlu delete.
Catatan: Sejak C++14, pembuatan unique_ptr juga dapat menggunakan make_unique<int>(25) sebagai pengganti new int(25). Dengan cara itu kita tidak perlu menuliskan new secara langsung.

Karena unique_ptr hanya memiliki satu pemilik, variabel tidak dapat disalin ke unique_ptr lainnya.
Contoh:
    unique_ptr<int> ptr1(new int(25));
    unique_ptr<int> ptr2 = ptr1;  // Error
Pada ptr 1 dan ptr2 tidak dapat memiliki memori yang sama melalui proses penyalinan, karena unique_ptr hanya mengizinkan satu pemilik.

**Shared_ptr** merupakan smart pointer yang memungkinkan beberapa variabel pointer menunjuk ke memori yang sama. C++ akan menghitung jumlah pointer terakhir sudah keluar dari ruang lingkup (scope).
Untuk membuat shared_ptr dapat menggunakan fungsi make_shared.
Contoh:
    shared_ptr<int> ptr1 = make_shared<int>(10);
    shared_ptr<int> ptr2 = ptr1;

    cout << *ptr1 << "\n";
    cout << *ptr2 << "\n";
    cout << ptr1.use_count();
make_shared<int>(10) digunakan untuk membuat sebuah nilai bertipe int dengan nilai 10 dan menyimpan dalam shared_ptr bernama ptr1. Kemudia, ptr2 = ptr1 membuat ptr2 menunjuk ke memori yang sama dengan ptr1.
Tanda (*) digunakan untuk mengambil nilai yang ditunjuk oleh pointer. Oleh karena itu, ptr1 dan ptr2 menampilkan nilai 10.
Fungsi use_count() digunakan untuk menghitung jumlah pointer yang memiliki akses ke memori yang sama. Karena terdapat 2 pointer maka hasilnya adalah 2.

## Example
5 Contoh program:
1. Nomor Ruangan
#include <memory>
using namespace std;

int main() {
  shared_ptr<int> ruang1 = make_shared<int>(12);
  shared_ptr<int> ruang2 = ruang1;

  cout << *ruang1 << "\n";
  cout << *ruang2 << "\n";
  cout << ruang1.use_count();
}    

    Output: 
    12
    12
    2

2. Jumlah file
#include <memory>
using namespace std;

int main() {
  shared_ptr<int> file1 = make_shared<int>(64);
  shared_ptr<int> file2 = file1;
  shared_ptr<int> file3 = file1;

  cout << *file1 << "\n";
  cout << *file2 << "\n";
  cout << *file3 << "\n";
  cout << file1.use_count();
}

    Output:
    64
    64
    64
    3

3. Jumlah mata pelajaran
#include <memory>
using namespace std;

int main() {
  shared_ptr<int> mapel1 = make_shared<int>(7);
  shared_ptr<int> mapel2 = mapel1;

  cout << *mapel1 << "\n";
  cout << *mapel2 << "\n";
  cout << mapel1.use_count();
}

    Output:
    7
    7
    2

4. Jumlah kendaraan
#include <memory>
using namespace std;

int main() {
  shared_ptr<int> kendaraan1 = make_shared<int>(28);
  shared_ptr<int> kendaraan2 = kendaraan1;

  cout << *kendaraan1 << "\n";
  cout << *kendaraan2 << "\n";
  cout << kendaraan1.use_count();
}


    Output:
    28
    28
    2

5. Jumlah cabang
#include <memory>
using namespace std;

int main() {
  shared_ptr<int> cabang1 = make_shared<int>(10);
  shared_ptr<int> cabang2 = cabang1;

  cout << *cabang1 << "\n";
  cout << *cabang2 << "\n";
  cout << cabang1.use_count();
}

    Output:
    10
    10
    2

## Security and Privacy
Smart pointer mengurangi risiko memory leak dan penghapusan ganda, tetapi tidak menghilangkan semua risiko.

## Technical Summary
Pembahasan ini menjelaskan *smart pointer* yang membebaskan memori secara otomatis, meliputi `unique_ptr`, `shared_ptr`.

## Specifications
Header: `<memory>`
Jenis: `unique_ptr`, `shared_ptr`
Fungsi: `make_shared`, `make_unique`

## Compability
Smart pointer merupakan bagian pustaka standar C++11 ke atas dan dapat digunakan bersama class, struct, dan container.

## Reverances
W3Schools - C++ Smart Pointers. https://www.w3schools.com/cpp/cpp_smart_pointers.asp
