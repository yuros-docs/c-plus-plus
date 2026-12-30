
---
date: 2026-12-28T22:04:00+07:00 
title: "c++ test cases"
group: "c++ language"
sorts: 128
terms: "programming"
owner: widya cahyaning ababil
description: "dokumentasi konsep kasus uji untuk memastikan program C++ menghasilkan output yang sesuai melalui pengujian berbagai jenis input dan kondisi khusus."
---

## General  
Pengujian program dilakukan untuk memastikan bahwa kode berjalan sesuai dengan instruksi dan menghasilkan output yang benar. Setiap kasus uji terdiri dari input dan output yang diharapkan. Program harus menghasilkan keluaran yang sama persis dengan ketentuan soal, tanpa tambahan karakter atau teks yang tidak diperlukan.


## Attribute
Materi ini memiliki beberapa atribut utama, yaitu penggunaan input dan output sebagai dasar pengujian, penerapan operator modulus untuk menentukan bilangan genap atau ganjil, penggunaan percabangan if-else, serta pengujian berbagai kondisi khusus seperti angka nol, bilangan negatif, angka besar, dan nilai-nilai yang berada di luar rentang normal.

## Example 

### code snipet 1 
Periksa genap atau ganjil

  ```
     #include <iostream>
     using namespace std;

     int main() {
       int n = 7;
       if (n % 2 == 0) {
       cout << "Even\n";
       } else {
       cout << "Odd\n";
       }
       return 0;
    }
 ```

### code snipnet 2

   ```
      #include <iostream>
      using namespace std;

      int main() {
        int n = -5;
        if (n >= 0) {
          cout << "Positive\n";
        } else {
          cout << "Negative\n";
        }
        return 0;
      }
   ```

### code snipnet 3

   ```
      #include <iostream>
      using namespace std;

      int main() {
        int score = 85;
        if (score >= 75) {
           cout << "Pass\n";
        } else {
          cout << "Fail\n";
        }
        return 0;
      }
   ```    

### code snipet 4
Uji Kode 

 ```
    #include <iostream>
    #include <string>
    using namespace std;

    string evenOrOdd(int n) {
      if (n % 2 == 0) {
      return "Even";
    } else {
      return "Odd";
    }
  }

    void test(int input, string expected) {
    string output = evenOrOdd(input);
    if (output == expected) {
    cout << "PASS: " << input << "\n";
    } else {
      cout << "FAIL: " << input << " (expected " << expected << ", got " << output << ")\n";
    }
  }

    int main() {
    test(7, "Odd");
    test(4, "Even");
    test(0, "Even");
    test(13, "Odd");
    test(-7, "Odd");
    return 0;
    }
 ```

### code snipet 5 
Jalankan Tesnya  

   ```
      if (n % 2 == 0) {
        cout << "Even\n";
      } else {
        cout << "Odd\n";
      }
   ```   

## Security and Privacy
None

## Technical Summary
Materi ini menjelaskan konsep kasus uji (test case), yaitu proses pengujian program dengan memberikan input dan membandingkan hasilnya dengan output yang diharapkan. Pengujian dilakukan untuk memastikan program berjalan sesuai instruksi, termasuk memeriksa bilangan genap dan ganjil menggunakan operator modulus (%). Materi ini juga membahas kasus batas (edge cases), seperti angka nol, bilangan negatif, dan angka dalam jumlah besar untuk menemukan kemungkinan kesalahan pada program.

## Spesifications  
dengan menerapkan tipe data integer (int), operator modulus (%), percabangan (if-else), serta perintah cout untuk menampilkan hasil. Pengujian dilakukan dengan membandingkan input dan output aktual dengan hasil yang diharapkan secara tepat, termasuk huruf besar, huruf kecil, dan karakter tambahan.  

## Compability  

| No. | Aspek                  | Keterangan                  |
| --- | ---------------------- | --------------------------- |
| 1   | Standar C++            | C++11 atau versi lebih baru |
| 2   | Visual Studio Code     | Dapat digunakan             |
| 3   | Code::Blocks           | Dapat digunakan             |
| 4   | Dev-C++                | Dapat digunakan             |
| 5   | Visual Studio          | Dapat digunakan             |
| 6   | OnlineGDB              | Dapat digunakan             |
| 7   | Programiz C++ Compiler | Dapat digunakan             |

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
