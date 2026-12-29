| Date | 2026-12-28 |
| :--- | --- |
| Title |C++ Vector  |
| Group | c++ Data Structures 
| Sorts | 13
| terms | Programer
| Owner | Widya Cahyaning Ababil
|Description | Dokumentasi penggunaan vector dalam C++ untuk membuat, mengakses, mengubah, menambahkan, menghapus, dan menampilkan elemen menggunakan berbagai fungsi bawaan.
---
## General  
Vektor dalam C++ merupakan struktur data yang digunakan untuk menyimpan sekumpulan elemen dengan tipe data yang sama dan memiliki ukuran yang dapat berubah secara dinamis sesuai kebutuhan program. Perbedaan antara array dan vektor adalah Array memiliki ukuran tetap sejak awal deklarasi sehingga elemennya tidak dapat ditambah atau dikurangi, sedangkan vektor memiliki ukuran yang fleksibel dan dapat berubah sesuai kebutuhan program.

## Attribute
Vektor memiliki beberapa fungsi utama, seperti push_back() untuk menambahkan elemen, pop_back() untuk menghapus elemen terakhir, size() untuk mengetahui jumlah elemen, empty() untuk memeriksa apakah vektor kosong, dan at() untuk mengakses elemen berdasarkan indeks. Vektor juga mendukung perulangan for dan for-each untuk menampilkan seluruh elemen.

## Example 

### code snipet 1 
Buat Vector

      // Create a vector called cars that will store strings
      vector<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

      // Print vector elements
      for (string car : cars) {
      cout << car << "\n";
    }

### code snipet 2
Akses Vektor

      // Create a vector called cars that will store strings
      vector<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

      // Get the first element
      cout << cars[0];  // Outputs Volvo

      // Get the second element
      cout << cars[1];  // Outputs BMW


### code snipet 3  
Mengubah elemen vector

      vector<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

      // Change the value of the first element
      cars.at(0) = "Opel";

      cout << cars.at(0);  // Now outputs Opel instead of Volvo




### code snipet 4
Tambahkan elemen vector

      vector<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};
      cars.push_back("Tesla");
      cars.push_back("VW");
      cars.push_back("Mitsubishi");
      cars.push_back("Mini");

### code snipet 5
Hapus elemen vector

      vector<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};
      cars.pop_back();  
      
Catatan: Elemen biasanya hanya ditambahkan dan dihapus dari ujung vektor. Jika Anda perlu menambahkan atau menghapus elemen dari kedua ujung, seringkali lebih baik menggunakan deque daripada vektor.

## Security and Privacy  
Penggunaan fungsi at() dapat membantu mencegah akses indeks di luar batas karena fungsi tersebut melakukan pemeriksaan indeks dan menghasilkan pengecualian jika indeks tidak valid. Selain itu, pemeriksaan menggunakan empty() dapat membantu memastikan vektor berisi data sebelum dilakukan pemrosesan.

## Technical Summary  
Vektor merupakan bagian dari Standard Template Library (STL) C++ yang memiliki kemampuan mengatur ukuran penyimpanan secara dinamis. Elemen vektor dapat diakses menggunakan indeks yang dimulai dari 0, diubah nilainya, ditambahkan pada bagian akhir, maupun dihapus menggunakan fungsi bawaan yang tersedia.

## Spesifications  
Vektor menggunakan header <vector> dan dideklarasikan dengan format vector<tipe_data> nama_vektor. Struktur data ini mendukung berbagai tipe data, seperti int, double, dan string. Fungsi yang dapat digunakan meliputi push_back(), pop_back(), size(), empty(), dan at().

## Compability  
vektor dapat digunakan pada compiler yang mendukung standar C++ dan library STL, termasuk C++11 atau versi yang lebih baru. Vektor juga dapat dijalankan melalui IDE seperti Visual Studio Code, Code::Blocks, dan Dev-C++ pada sistem operasi Windows, Linux, maupun macOS.

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
