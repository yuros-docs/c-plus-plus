
---
date: 2026-12-27T22:04:00+07:00
title: "c++ debuggig"
group: "c++ language"
sorts: 123
terms: "programming"
owner: widya cahyaning ababil
description: "dokumentasi debuggig dan cara memperbaikinya"
---

## General  
Debugging merupakan proses untuk mencari dan memperbaiki kesalahan (bug) pada program yang dapat menyebabkan program tidak berjalan dengan baik atau menghasilkan keluaran yang tidak sesuai. Sebelum melakukan debugging, penting untuk memastikan kode tersusun dengan rapi, menggunakan indentasi yang tepat, serta memilih nama variabel yang jelas dan mudah dipahami agar program lebih mudah dibaca dan diperbaiki.  

## Attribute
Kode menggunakan bahasa pemrograman C++ dengan perintah cout untuk menampilkan nilai variabel dan membantu proses pemeriksaan program. Variabel seperti int x, int y, dan int result digunakan sebagai contoh untuk menguji hasil perhitungan. Selain itu, terdapat penggunaan breakpoint dan debugger untuk memeriksa jalannya kode serta menemukan kesalahan.

## Example 
### code snipet 1 
Debugging Cetak
Gunakan perintah ini cout untuk mencetak nilai pada berbagai titik dalam kode Anda untuk melihat apa yang salah  

   ```
      int x = 10;
      int y = 0;
      cout << "Before division\n"; // Debug output
      int z = x / y; // Crashes!
      cout << "After division\n"; // Never runs
   ```
      
Jika Anda tidak melihat "Setelah pembagian", program mengalami crash di x / y.

### code snipet 2
Periksa nilai variabel  
Cetak variabel untuk melihat apakah hasilnya sesuai dengan yang diharapkan:  

   ```   
      int x = 10;
      int y = 5;
      int result = x - y;
      cout << "Result: " << result << "\n"; // Result: 5  
   ```

Yang diharapkan 15? Itu berarti logikanya salah, coba gunakan x + y sebagai gantinya.

### code snipet 3   

   ```
      int price = 5000;
      int quantity = 3;
      int total = price + quantity;

      cout << "Total Price: " << total << "\n";
   ```   

Program menggunakan operator penjumlahan (`+`), padahal seharusnya menggunakan operator perkalian (`*`) untuk menghitung total harga.  

### code snipet 4

Gunakan alat debugger 
Debugger adalah alat pada IDE yang membantu menemukan kesalahan program dengan menghentikan sementara proses, menjalankan kode baris demi baris, dan memeriksa nilai variabel. Debugging dapat dimulai dengan menggunakan cout untuk menampilkan nilai dalam program. 

   ```
      #include <iostream>

      int hitungDiskon(int harga, int persenDiskon) {
        int potongan = (harga * persenDiskon) / 100; // Pasang breakpoint di baris ini
        int hargaAkhir = harga - potongan;          // Amati nilai potongan dan hargaAkhir
        return hargaAkhir;
    }

      int main() {
        int hargaBarang = 150000;
        int diskon = 20;

        int total = hitungDiskon(hargaBarang, diskon); // Telusuri (step into) ke fungsi ini
        std::cout << "Total bayar: " << total << "\n";

        return 0;
    }
 ```

### code snipet 5
Belajar dari pesan kesalahan  

   ```         
      error: expected ';' before 'return'
   ```   

Solusi mudah: Perbaiki tanda titik koma yang hilang!


## Security and Privacy  
Debugging perlu dilakukan dengan memperhatikan keamanan data, terutama ketika program menggunakan informasi pribadi. Hindari menampilkan data sensitif melalui output debugging.

## Technical Summary  
Debugging adalah proses menemukan dan memperbaiki kesalahan (bug) dalam program C++. Teknik debugging meliputi penggunaan cout, pemeriksaan nilai variabel, penggunaan debugger, serta memahami pesan kesalahan agar program dapat berjalan dengan benar.

## Spesifications  
Dengan teknik debugging melalui cout, pemeriksaan variabel, breakpoint, dan debugger.  

## Compability  

| No. | Aspek              | Keterangan |
| --- | ------------------ | ---------- |
| 1   | Materi             | Debugging  |
| 2   | Visual Studio      | Didukung   |
| 3   | Code::Blocks       | Didukung   |
| 4   | Visual Studio Code | Didukung   |

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
