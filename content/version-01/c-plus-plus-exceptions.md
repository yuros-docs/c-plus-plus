
---
date: 2026-12-27T22:04:00+07:00
title: "c++ exceptions"
group: "c++ language"
sorts: 124
terms: "programming"
owner: widya cahyaning ababil
description: " dokumentasi mengenai penanganan kesalahan dalam program C++ menggunakan Pengecualian"
---

## General  
Dalam menjalankan sebuah program, terdapat berbagai kemungkinan kesalahan yang dapat muncul, seperti kesalahan dalam penulisan kode, masukan data yang tidak sesuai, maupun kondisi lain yang tidak diperkirakan sebelumnya.
Apabila terjadi kesalahan, program C++ umumnya akan menghentikan proses dan menampilkan pesan kesalahan. Dalam istilah pemrograman, kondisi tersebut disebut sebagai *throw exception*, yaitu proses melempar atau menghasilkan suatu pengecualian akibat adanya kesalahan.

## Attribute
kata kunci try untuk menguji kode, throw untuk melempar kesalahan, dan catch untuk menangkap serta menangani pengecualian.

## Example 
### code snipet 1 
Penanganan Pengecualian 

   ```   
      try {
      // Code that may throw an exception
      throw 505;
      }
      catch (int errorCode) {
      cout << "Error occurred: " << errorCode;
      }
   ```

### code snipet 2
Contoh nyata pemeriksaan usia, kita dapat menggunakan penanganan pengecualian untuk memeriksa apakah pengguna sudah cukup umur:

   ```
      try {
        int age = 15;
        if (age >= 18) {
          cout << "Access granted - you are old enough.";
        } else {
          throw (age);
        }
      }
      catch (int myNum) {
        cout << "Access denied - You must be at least 18 years old.\n";
        cout << "Age is: " << myNum;
      }
   ```

### code snipet 3  

      ```
         try {
          int score = 45;
  
          if (score >= 70) {
              cout << "Congratulations - You passed the exam.";
          } else {
              throw (score);
          }
      }
        catch (int myScore) {
          cout << "Failed - Your score is below the passing grade.\n";
          cout << "Your score is: " << myScore;
      }

        return 0;
      }
   ```
    
### code snipet 4

   ```
      try {
      int age = 15;
      if (age >= 18) {
      cout << "Access granted - you are old enough.";
      } else {
      throw 505;
      }
      }
      catch (int myNum) {
      cout << "Access denied - You must be at least 18 years old.\n";
      cout << "Error number: " << myNum;
      }
   ```

### code snipet 5
Tangani semua jenis pengecualian

   ```       
      try {
      int age = 15;
      if (age >= 18) {
        cout << "Access granted - you are old enough.";
      } else {
      throw 505;
      }
    }
      catch (...) {
      cout << "Access denied - You must be at least 18 years old.\n";
     }
  ```

## Security and Privacy  
membantu mencegah program berhenti secara tiba-tiba serta menghindari tampilan informasi sensitif melalui pesan kesalahan.

## Technical Summary
Pengecualian merupakan fitur C++ untuk menangani kesalahan saat program berjalan melalui mekanisme try, throw, dan catch.

## Spesifications  
dengan fitur exception handling untuk menangani kesalahan saat program dijalankan (runtime).

## Compability  

| No. | Aspek                | Keterangan         |
| --- | -------------------- | ------------------ |
| 1   | Materi               | Exception Handling |
| 2   | GCC                  | Kompatibel         |
| 3   | Clang                | Kompatibel         |
| 4   | Microsoft Visual C++ | Kompatibel         |
| 5   | Code::Blocks         | Kompatibel         |
| 6   | Dev-C++              | Kompatibel         |
| 7   | Visual Studio Code   | Kompatibel         |

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
