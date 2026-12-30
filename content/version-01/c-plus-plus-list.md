
---
date: 2026-12-29T22:04:00+07:00
title: "c++ list"
group: "c++ language"
sorts: 132
terms: "programing"
owner: widya cahyaning ababil
description: "dokumentasi penggunaan list dalam C++ untuk menyimpan, mengakses, mengubah, serta menambahkan elemen pada bagian awal maupun akhir daftar"
---

## General  

List memiliki kemiripan dengan, yaitu dapat menyimpan sejumlah elemen dengan tipe data yang sama serta memiliki ukuran yang bisa berubah secara dinamis.
Namun, terdapat dua perbedaan utama antara list dan vector, yaitu:
1. List memungkinkan penambahan dan penghapusan elemen, baik dari bagian awal maupun akhir, sedangkan vector lebih dioptimalkan untuk operasi penambahan dan penghapusan elemen pada bagian akhir.
2. List tidak menyediakan akses acak (*random access*) seperti vector. Artinya, elemen tidak dapat diakses secara langsung menggunakan nomor indeks, melainkan harus ditelusuri melalui iterator.
Untuk menggunakan list dalam program C++, Anda perlu menyertakan file header `<list>` terlebih dahulu.

## Attribute
List memiliki beberapa fungsi utama, seperti front() untuk mengakses elemen pertama, back() untuk mengakses elemen terakhir, push_front() untuk menambahkan elemen di awal, dan push_back() untuk menambahkan elemen di akhir. List juga mendukung perulangan for-each untuk menampilkan seluruh elemen.

## Example 

### code snipet 1 
Buat daftar  
Untuk membuat daftar, gunakan listkata kunci, dan tentukan tipe nilai yang harus disimpan di dalam tanda kurung siku (>) <> dan kemudian nama daftarnya, seperti: .listype listName

   ```
      // Create a list called cars that will store strings
      list<string> cars = {"Civic", "BMW", "Mazda"};   
            
      // Print list elements
      for (string car : cars) {
        cout << car << "\n";
      }
   ```   

Catatan: Tipe daftar ( stringdalam contoh) tidak dapat diubah setelah dideklarasikan.

### code snipet 2
Akses Daftar  
Anda tidak dapat mengakses elemen daftar dengan merujuk pada nomor indeks, seperti pada array dan vektor.
Namun, Anda dapat mengakses elemen pertama atau elemen terakhir masing-masing dengan fungsi .front()dan .back():  

   ```   
      // Create a list called cars that will store strings
      list<string> cars = {"Civic", "BMW", "Mazda"};

      // Get the first element
      cout << cars.front();  // Outputs Civic

      // Get the last element
      cout << cars.back();  // Outputs Mazda
   ```   

### code snipet 3  
Mengubah Elemen Daftar  
Anda juga dapat mengubah nilai elemen pertama atau terakhir dengan fungsi .front()dan .back()  

   ```   
      list<string> cars = {"Civic", "BMW", "Mazda"};

      // Change the value of the first element
      cars.front() = "Opel";

      // Change the value of the last element
      cars.back() = "Toyota";

      cout << cars.front(); // Now outputs Opel instead of Civic
      cout << cars.back();  // Now outputs Toyota instead of Mazda
   ```   

### code snipet 4
Tambahkan Elemen Daftar  
Untuk menambahkan elemen ke dalam daftar, Anda dapat menggunakan .push_front() perintah `new` untuk menyisipkan elemen di awal daftar dan `new` .push_back() untuk menambahkan elemen di akhir daftar:  

   ```   
      list<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

      // Add an element at the beginning
      cars.push_front("Tesla");

      // Add an element at the end
      cars.push_back("VW");
   ```   

### code snipet 5
Hapus Elemen Daftar  
Untuk menghapus elemen dari sebuah daftar, gunakan `delete` .pop_front() untuk menghapus elemen dari awal daftar dan ` .pop_back() delete` untuk menghapus elemen di akhir daftar:  

   ```   
      list<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

      // Remove the first element
      cars.pop_front();

      // Remove the last element
      cars.pop_back();
   ```   

## Security and Privacy
None

## Technical Summary  
List merupakan bagian dari Standard Template Library (STL) C++ yang menggunakan struktur linked list untuk menghubungkan setiap elemen. Berbeda dengan vector, list tidak mendukung akses langsung berdasarkan indeks, tetapi memungkinkan penambahan dan penghapusan elemen pada bagian awal maupun akhir secara efisien.

## Spesifications  
List menggunakan header list dan dideklarasikan dengan format list tipe_data nama_list. Struktur data ini dapat menyimpan berbagai tipe data, seperti int, double, dan string. Fungsi yang tersedia antara lain front(), back(), push_front(), dan push_back().

## Compability  
|Teknologi | Keterangan|
|----------|------------|
|C++ Standard | Mendukung standar bahasa pemrograman C++|
|STL (Standard Template Library) | Menyediakan library untuk penggunaan struktur data List|
|Visual Studio Code | IDE yang mendukung pengembangan program C++|
|Code::Blocks | IDE untuk menulis, mengompilasi, dan menjalankan program C++|
|Dev-C++ | IDE untuk pengembangan program C++|
|Windows | Sistem operasi yang mendukung eksekusi program C++|
|Linux | Sistem operasi yang mendukung eksekusi program C++|
|macOS | Sistem operasi yang mendukung eksekusi program C++|

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
