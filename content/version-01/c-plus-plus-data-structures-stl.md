| Date | 2026-12-28 22:04:00 +07:00|
| :--- | --- |
| Title | C++ Data Structures |
| Group | C++ Data Structures
| Sorts |130
| Terms |Programming
| Owner | Widya Cahyaning Ababil
|Description | berbagai jenis struktur data dan algoritma dalam C++, termasuk penerapan Standard Template Library (STL) untuk mempermudah proses penyimpanan dan pencarian
---
## General  
Materi ini membahas struktur data dalam C++ yang digunakan untuk menyimpan, mengatur, dan mengelola data agar program dapat bekerja secara lebih efektif dan efisien.
Konsep-Konsep Utama STL

STL (Standard Template Library) memiliki tiga komponen utama, yaitu **kontainer, iterator, dan algoritma** yang saling berhubungan satu sama lain.

- Kontainer merupakan struktur data yang berfungsi untuk menyimpan dan mengelola data, contohnya seperti *vector*, *list*, dan jenis lainnya.
- Iterator adalah objek yang digunakan untuk menelusuri serta mengakses setiap elemen yang terdapat dalam sebuah struktur data.
- Algoritma merupakan kumpulan fungsi, seperti `sort()` dan `find()`, yang digunakan untuk melakukan berbagai operasi pada data dengan bantuan iterator.

Dalam ilmu komputer, struktur data dan algoritma saling melengkapi. Struktur data berfungsi untuk menyimpan data, sedangkan algoritma digunakan untuk mengolah dan mencari data tersebut secara efisien. Keduanya memiliki peran penting agar proses pengolahan data dapat berjalan dengan baik.

## Attribute
Mencakup beberapa struktur data dalam C++ STL, yaitu vector, list, stack, queue, deque, set, dan map. Selain itu, terdapat tiga komponen utama STL, yaitu container sebagai tempat penyimpanan data, iterator untuk mengakses elemen, dan algoritma untuk melakukan operasi pengolahaN data.

## Example 

### code snipet 1 

      // Include the vector library
      #include <vector>

      // Include the list library
      #include <list>

      // Include the set library
      #include <set>

      // Include the map library
      #include <map>

      // Include the stack library
      #include <stack>

      // Include the queue library
      #include <queue>
      
### code snipet 2

      // Create a vector called cars that will store strings
      vector<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

      // Print vector elements
      for (string car : cars) {
        cout << car << "\n";
      }

### code snipet 3  

      // Create a vector called fruits that will store strings
      vector<string> fruits = {"Apple", "Banana", "Orange", "Mango"};

      // Print vector elements
      for (string fruit : fruits) {
        cout << fruit << "\n";
      }
      
### code snipet 4

      // Create a vector called students that will store strings
      vector<string> students = {"Alice", "John", "David", "Sarah"};

      // Print vector elements
      for (string student : students) {
        cout << student << "\n";
      }

### code snipet 5

      // Create a vector called cities that will store strings
      vector<string> cities = {"Jakarta", "Bandung", "Surabaya", "Yogyakarta"};

      // Print vector elements
      for (string city : cities) {
        cout << city << "\n";
      }
      
## Security and Privacy  


## Technical Summary  
C++ menyediakan Standard Template Library (STL) yang berisi berbagai struktur data dan algoritma siap pakai. Setiap struktur data memiliki karakteristik berbeda, seperti vector yang ukurannya dapat berubah secara dinamis, stack dengan konsep LIFO, queue dengan konsep FIFO, serta set yang menyimpan elemen unik. Struktur data tersebut dapat diolah menggunakan iterator dan algoritma seperti sort() dan find().

## Spesifications  
menggunakan bahasa pemrograman C++ dengan dukungan library STL. Setiap struktur data memiliki header masing-masing, seperti vector, list, stack, queue, deque, set, dan map. Pemilihan struktur data disesuaikan dengan kebutuhan penyimpanan, akses, dan pencarian

## Compability  
Struktur data STL dapat digunakan pada compiler yang mendukung standar C++ dan tersedia pada berbagai IDE, seperti Visual Studio Code, Code::Blocks, dan Dev-C++. Penggunaannya juga kompatibel dengan sistem operasi Windows, Linux, dan macOS selama compiler mendukung library standar C++.

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
