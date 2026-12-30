
---
date: 2026-12-27T22:04:00+07:00
title: "c++ files"
group: "c++ language"
sorts: 120
terms: "programming"
owner: widya cahyaning ababil
description: "dokumentasi cara menulis, membuat dan membaca file C++"
---

## General  

Dalam bahasa C++, `fstream` merupakan pustaka yang digunakan untuk melakukan pengelolaan file, mulai dari membuat, menulis, hingga membaca isi file. Agar dapat digunakan, program perlu menyertakan header `<iostream>` dan `<fstream>`. Pustaka ini memiliki tiga kelas utama, yaitu `ofstream` untuk membuat dan menulis file, `ifstream` untuk membaca file, serta `fstream` yang dapat digunakan untuk membuat, membaca, dan menulis file. 

## Attribute

Pustaka `fstream` merupakan bagian dari bahasa pemrograman C++ yang menggunakan header `<iostream>` dan `<fstream>`. Pustaka ini memiliki tiga class utama, yaitu `ofstream`, `ifstream`, dan `fstream`, serta fungsi pendukung seperti `getline()` dan `close()`. Pustaka ini digunakan untuk mengelola file dengan format teks (`.txt`), termasuk membuat, membaca, dan menulis data.

## Example 

### code snipet 1 

 ```  
    #include <iostream>
    #include <fstream>
 ```

### code snipet 2 
Membuat dan menulis ke file  
Untuk membuat file, gunakan kelas ofstreamatau fstream, dan tentukan nama file tersebut. Untuk menulis ke file, gunakan operator penyisipan ( <<).

   ```
      #include <iostream>
      #include <fstream>
      using namespace std;

      int main() {
        // Create and open a text file
        ofstream MyFile("filename.txt");

        // Write to the file
        MyFile << "Files can be tricky, but it is fun enough!";

        // Close the file
        MyFile.close();
      }
    ```
   
### code snipet 3 

 ```
    #include <iostream>
    #include <fstream>
    using namespace std;

    int main() {
     // Create and open a text fil
     ofstream file("biodata.txt");

     // Write to the file
     file << "Nama: Nana\n";
     file << "Umur: 20 Tahun\n";
     file << "Alamat: Jakarta\n";

     // Close the file 
     file.close();
    }
 ```

### code snipet 4
Membaca File   
Untuk membaca dari sebuah file gunakan kelas 'read' atau ifstream' fstream read', dan nama file tersebut. Patikan bahwa kita juga menggunakan while perulangan bersama dengan getline() fungsi (yang termasuk dalam ifstream kelas tersebut) untuk membaca file baris demi baris.  

   ```
      // Create a text string, which is used to output the text file
      string myText;

      // Read from the text file
      ifstream MyReadFile("filename.txt");

      // Use a while loop together with the getline() function to read the file line by line
      while (getline (MyReadFile, myText)) {
        // Output the text from the file
        cout << myText;
      }

      // Close the file
      MyReadFile.close();
   ```

### code snipet 5

   ```
      int main() {
        string line;
        ifstream MyReadFile("filename.txt");

      if (!MyReadFile) {
        cerr << "Gagal membuka file.\n";
        return 1;
    }

        int batas = 10;
        int dibaca = 0;
        while (dibaca < batas && getline(MyReadFile, line)) {
          cout << line << "\n";
          dibaca++;
    }

       MyReadFile.close();
       return 0;
    }
 ```  

## Security and Privacy
none

## Technical Summary  
fstream merupakan pustaka standar C++ yang mendukung operasi file, seperti membaca, menulis, dan menambahkan data melalui mekanisme input dan output stream.

## Spesifications  
Spesifikasi teknis meliputi bahasa C++, penggunaan standard library fstream, format file .txt, serta operasi read, write, dan append.

## Compability  

| No. | Aspek                | Keterangan |
| --- | -------------------- | ---------- |
| 1   | Library              | `fstream`  |
| 2   | GCC                  | Kompatibel |
| 3   | Clang                | Kompatibel |
| 4   | Microsoft Visual C++ | Kompatibel |
| 5   | Code::Blocks         | Kompatibel |
| 6   | Dev-C++              | Kompatibel |
| 7   | Visual Studio Code   | Kompatibel |

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
