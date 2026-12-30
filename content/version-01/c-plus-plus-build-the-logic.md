
---
date: 2026-12-27T22:04:00+07:00
title: "c++ build and logic"
group: "c++ language"
sorts: 127
terms: "programing"
owner: widya cahyaning ababil
description: "dokumentasi mengenai dasar logika pemrograman C++ melalui penggunaan blok kode untuk menghitung, menjumlahkan, membandingkan, dan mencari data."
---

## General  
Logika dalam pemrograman C++ merupakan urutan langkah dan keputusan yang digunakan untuk mengolah input menjadi output. Logika dibangun melalui beberapa elemen dasar, seperti menghitung (count), menjumlahkan (sum), mencari nilai tertinggi atau terendah (max/min), dan mencari data tertentu (search).
Dalam membangun logika pemrograman, perhatikan kata kunci pada soal, seperti “berapa banyak” untuk menghitung, “total” untuk menjumlahkan, “tertinggi” atau “terendah” untuk menentukan nilai maksimum atau minimum, serta “adakah” untuk mencari data. Selanjutnya, tentukan nilai awal variabel sesuai kebutuhan, misalnya `count = 0`, `sum = 0`, `max = points[0]`, atau `found = false`. Perlu diingat bahwa satu permasalahan dapat melibatkan beberapa konsep logika sekaligus, seperti menghitung nilai rata-rata yang membutuhkan proses penjumlahan seluruh nilai kemudian membaginya dengan jumlah data.

## Attribute
Menggunakan array points untuk menyimpan nilai, variabel count, sum, max, dan found untuk melakukan perhitungan, serta perulangan for dan kondisi if untuk memproses setiap nilai.

## Example 
### code snipet 1 

   ```
      #include <iostream>
      using namespace std;

      int main() {
        int points[5] = {72, 95, 61, 88, 79};
        int count = 0;
        int sum = 0;
        int max = points[0];
        bool found = false;
        
        for (int p : points) {
          if (p > 80) {    // Count
            count++;
          }
            sum += p;        // Sum
          if (p > max) {   // Max
            max = p;
          }
          if (p == 100) {  // Search
            found = true;

          }
         }

        cout << "More than 80 points: " << count << "\n";
        cout << "Total points: " << sum << "\n";
        cout << "Best score: " << max << "\n";
        cout << "Anyone with 100? " << (found ? "Yes" : "No") << "\n";
        return 0;
      }
   ```

### code snipet 2
Menghitung : Berapa banyak pemain yang memiliki lebih dari 80 poin?

   ```
      int points[5] = {72, 95, 61, 88, 79};
      for (int p : points) {
        if (p > 80) { count++; }
      }
   ```
   
### code snipet 3  
Jumlah Berapa skor rata-ratanya?

   ```
      int points[5] = {72, 95, 61, 88, 79};
      for (int p : points) {
        sum += p;
      }
   ```
   
### code snipet 4
Maksimum atau minimum : Berapa skor terendah dalam permainan tersebut?

   ```
      int points[5] = {72, 95, 61, 88, 79};
      for (int p : points) {
        if (p < min) { min = p; }
      }
   ```
   
### code snipet 5
Mencari : Apakah ada pemain yang memperoleh tepat 100 poin?

   ```
      int points[5] = {72, 95, 61, 88, 79};
      for (int p : points) {
        if (p == 100) { found = true; }
      }
   ```
## Security and Privacy
none
   
## Technical Summary  
ogika pemrograman merupakan urutan langkah dan keputusan yang digunakan untuk mengubah input menjadi output. Terdapat empat blok dasar dalam membangun logika program, yaitu:
1. Count: Menghitung banyaknya data yang memenuhi kondisi tertentu.
2. Sum: Menjumlahkan seluruh nilai data.
3. Max or Min: Menentukan nilai tertinggi atau terendah.
4. Search: Memeriksa apakah terdapat data yang sesuai dengan kondisi tertentu.
Keempat blok tersebut dapat diterapkan menggunakan perulangan (for), percabangan (if), variabel, dan operator dalam bahasa C++.

## Spesifications  
Materi ini menggunakan bahasa pemrograman C++ dengan menerapkan variabel, tipe data integer dan boolean, array, perulangan (for loop), percabangan (if statement), serta operator aritmatika dan perbandingan untuk mengolah data dan menghasilkan output

## Compability  

| No. | Aspek               | Keterangan                  |
| --- | ------------------- | --------------------------- |
| 1   | Standar C++         | C++11 atau versi lebih baru |
| 2   | Visual Studio Code  | Kompatibel                  |
| 3   | Code::Blocks        | Kompatibel                  |
| 4   | Dev-C++             | Kompatibel                  |
| 5   | Visual Studio       | Kompatibel                  |
| 6   | Compiler C++ Online | Kompatibel                  |

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
