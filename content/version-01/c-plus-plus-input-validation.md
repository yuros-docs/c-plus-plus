
---
date: 2026-12-27T22:04:00+07:00
title: "c++ input validation"
group: "c++ language"
sorts: 125
terms: "programing"
owner: widya cahyaning ababil
description: "dokumentasi mengenai materi input validasi"
---

## General 
Saat menggunakan program, pengguna terkadang memasukkan data yang tidak sesuai dengan yang diharapkan. Oleh karena itu, validasi input diperlukan untuk memeriksa apakah data yang dimasukkan sudah benar sebelum program melanjutkan prosesnya.
Jika input tidak diperiksa terlebih dahulu, program bisa mengalami kesalahan atau tidak berjalan sebagaimana mestinya.

## Attribute
dengan cin untuk menerima input, cout untuk menampilkan pesan, while dan do-while untuk mengulang validasi, serta cin.clear() dan cin.ignore() untuk menangani kesalahan input.

## Example 

### code snipet 1 

Validasi masukan bilangan bulat

   ```
      int number;
      cout << "Enter a number: ";
      while (!(cin >> number)) {  // Keep asking until the user enters a valid number
        cout << "Invalid input. Try again: ";
        cin.clear(); // Reset input errors
        cin.ignore(10000, '\n'); // Remove bad input
      }
      cout << "You entered: " << number;
  ```

      
### code snipet 2

Validasi rentang angka 

   ```  
      int number;
      do {
        cout << "Choose a number between 1 and 5: ";
        cin >> number;
      } while (number < 1 || number> 5);  // Keep asking until the user enters a number between 1 and 5

      cout << "You chose: " << number;
  ```

### code snipet 3 

   ```
      int age;
      do {
        cout << "Enter your age (17-60): ";
        cin >> age;
      } while (age < 17 || age > 60);  // Keep asking until the user enters an age between 17 and 60

      cout << "Your age is: " << age;
  ```  

### code snipet 4
Validasi masukkan teks


  ```
     string name;
      do {
        cout << "Enter your name: ";
        getline(cin, name);
      } while (name.empty());  // Keep asking until the user enters something (name is not empty)

      cout << "Hello, " << name;
   ```   

### code snipet 5

 ```
    string name;
    do {
      cout << "Enter your name: ";
      getline(cin, name);
    } while (name.empty());  // Keep asking until the user enters something (name is not empty)

    cout << "Hello, " << name;
 ```

## Security and Privacy  
Validasi input membantu mengurangi risiko kesalahan data dan mencegah input yang tidak sesuai diproses oleh program. Data pengguna juga perlu dikelola dengan aman.

## Technical Summary  
Input validation digunakan untuk memeriksa dan memastikan data pengguna sesuai dengan ketentuan melalui perulangan, kondisi, dan fungsi pemeriksaan input.

## Spesifications  
dengan fungsi cin, cout, getline(), clear(), ignore(), dan empty() untuk melakukan validasi masukan.

## Compability  

|Teknologi | Keterangan |
|--------- | ---------|
|GCC | Kompatibel untuk kompilasi dan validasi program C++|
|Clang | Mendukung kompilasi dan validasi input pada program C++|
|Microsoft Visual C++ | Mendukung pengembangan dan validasi program C++|
|Code::Blocks | IDE yang mendukung pengembangan dan pengujian program C++|
|Dev-C++ | IDE yang mendukung penulisan dan kompilasi program C++|
|Visual Studio Code | Mendukung pengembangan dan validasi program C++ melalui ekstensi|


## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
