
---
date: 2026-12-27T22:04:00+07:00
title: "c++ errors"
group: "c++ language"
sorts: 122
terms: "programing"
owner: widya cahyaning ababil
description: "dokumentasi mengenai kesalahan umum dalam pemrograman"
---

## General  
Kesalahan dalam C++ dapat terjadi bahkan pada pengembang berpengalaman. Materi ini membahas berbagai kesalahan umum, seperti kesalahan kompilasi dan kesalahan saat program dijalankan, serta memberikan tips debugging untuk membantu menemukan dan memperbaiki kesalahan pada kode.  

## Attribute
Kode menggunakan bahasa pemrograman C++ dengan header <iostream> untuk menampilkan output menggunakan cout. Variabel dideklarasikan menggunakan tipe data seperti int, sedangkan array digunakan untuk menyimpan beberapa nilai dalam satu variabel.

## Example 
### code snipet 1 
Kesalahan kompilasi umum
1. Tanda titik koma hilang

```
   int x = 5
```  

Hasil:
error: expected ',' or ';' before 'cout'

### code snipet 2
2. Menggunakan variabel yang belum dideklarasikan

     ```
        cout << myVar;
     ```   
     
Hasil:
error: 'myVar' was not declared in this scope

### code snipet 3  
3. Tipe yang tidak cocok (misalnya mencoba menetapkan a stringke an int):

        ```
           int x = "Hello";
        ``` 
Hasil:
error: invalid conversion from 'const char*' to 'int' 

### code snipet 4
kesalahan Umum saat eksekusi
1. Pembagian dengan nol

     ```
        int a = 10;
        int b = 0;
        int result = a / b;  // not possible
        cout << result;
     ```
     
### code snipet 5
2. Mengakses elemen array diluar batas

        ```
           int numbers[3] = {1, 2, 3};
           cout << numbers[8];  // element does not exist
        ```

### code snipet 6
3. Menggunakan memori yang telah dihapus (pointer mengambang)

     ```
        int* ptr = new int(10);
        delete ptr;
        cout << *ptr;  // invalid
     ```   

## Security and Privacy  
Kesalahan dalam pengelolaan memori dan penggunaan pointer dapat menyebabkan program tidak stabil serta berpotensi menimbulkan celah keamanan. Oleh karena itu, diperlukan pengelolaan memori dan validasi data yang tepat.

## Technical Summary  
Untuk menghindari kesalahan dalam pemrograman, biasakan menulis kode dengan rapi, menggunakan nama variabel yang jelas, menginisialisasi variabel, membuat fungsi yang sederhana, memeriksa kondisi dan perulangan, serta memahami pesan kesalahan yang muncul.

## Spesifications  
bahasa pemrograman C++ dengan pembahasan dua jenis kesalahan, yaitu Compile Errors dan Runtime Errors, serta teknik Debugging untuk menemukan dan memperbaiki kesalahan pada program. 

## Compability  
|Teknologi | Keterangan|
|----------|-----------|
|GCC | Compiler yang mendukung bahasa pemrograman C++|
|Clang | Compiler yang mendukung bahasa pemrograman C++|
|Microsoft Visual C++ | Compiler untuk pengembangan aplikasi C++|
|Code::Blocks | IDE untuk menulis dan menjalankan program C++|
|Dev-C++ | IDE untuk pengembangan program C++|
|Visual Studio Code | Editor kode yang mendukung pengembangan C++|

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp 
