| Date | 2026-12-28   |
| :--- | --- |
| Title | C++ Test Cases |
| Group | C++ Language
| Sorts | 10
| terms | Progremer
| Owner | Widya Cahyaning Ababil
|Description | Dokumentasi konsep kasus uji untuk memastikan program C++ menghasilkan output yang sesuai melalui pengujian berbagai jenis input dan kondisi khusus.
---
## General  
Pengujian program dilakukan untuk memastikan bahwa kode berjalan sesuai dengan instruksi dan menghasilkan output yang benar. Setiap kasus uji terdiri dari input dan output yang diharapkan. Program harus menghasilkan keluaran yang sama persis dengan ketentuan soal, tanpa tambahan karakter atau teks yang tidak diperlukan.


## Attribute
Materi ini memiliki beberapa atribut utama, yaitu penggunaan input dan output sebagai dasar pengujian, penerapan operator modulus untuk menentukan bilangan genap atau ganjil, penggunaan percabangan if-else, serta pengujian berbagai kondisi khusus seperti angka nol, bilangan negatif, angka besar, dan nilai-nilai yang berada di luar rentang normal.

## Example 

### code snipet 1 
Periksa genap atau ganjil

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

### code snipnet 2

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

### code snipnet 3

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

### code snipet 4
Uji Kode 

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


### code snipet 5 
Jalankan Tesnya  

      if (n % 2 == 0) {
        cout << "Even\n";
      } else {
        cout << "Odd\n";
      }

kasus uji 
Input	Expected	Output	Result
    7	Odd   	    Odd	    Passed
    4	Even	    Even	Passed
    0	Even	    Even	Passed
    13	Odd	        Odd	    Passed
   -7	Odd	        Odd	    Passed




## Security and Privacy  
Data yang digunakan tidak mengandung informasi pribadi atau sensitif sehingga tidak menimbulkan risiko terhadap privasi pengguna.

## Technical Summary
Materi ini menjelaskan konsep kasus uji (test case), yaitu proses pengujian program dengan memberikan input dan membandingkan hasilnya dengan output yang diharapkan. Pengujian dilakukan untuk memastikan program berjalan sesuai instruksi, termasuk memeriksa bilangan genap dan ganjil menggunakan operator modulus (%). Materi ini juga membahas kasus batas (edge cases), seperti angka nol, bilangan negatif, dan angka dalam jumlah besar untuk menemukan kemungkinan kesalahan pada program.

## Spesifications  
dengan menerapkan tipe data integer (int), operator modulus (%), percabangan (if-else), serta perintah cout untuk menampilkan hasil. Pengujian dilakukan dengan membandingkan input dan output aktual dengan hasil yang diharapkan secara tepat, termasuk huruf besar, huruf kecil, dan karakter tambahan.

## Compability  
Materi ini kompatibel dengan compiler yang mendukung bahasa pemrograman C++11 atau versi lebih baru. Contoh program dapat dijalankan melalui berbagai IDE dan compiler, seperti Visual Studio Code, Code::Blocks, Dev-C++, Visual Studio, OnlineGDB, dan Programiz C++ Compiler.

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
