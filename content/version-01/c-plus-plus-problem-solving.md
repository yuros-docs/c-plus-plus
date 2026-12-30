

---
date: 2026-12-27T22:04:00+07:00
title: "c++ problem solving"
group: "c++ language"
sorts: 126
terms: "programming"
owner: widya cahyaning ababil
description: "dokumentasi mengenai penyelesaian masalah dalam C++ melalui contoh program konversi suhu celsius ke fahrenheit."
---

## General  
Setelah mempelajari dasar-dasar C++, seperti variabel, operator, percabangan, perulangan, array, dan fungsi, langkah selanjutnya adalah menerapkan pemahaman tersebut untuk menyelesaikan suatu permasalahan. Dalam proses pemrograman, diperlukan beberapa tahapan agar solusi yang dibuat dapat berjalan dengan baik. Tahapan tersebut dimulai dengan memahami permasalahan, merencanakan solusi, menulis kode program, kemudian menguji program untuk memastikan hasilnya sesuai dengan tujuan yang diharapkan.

## Attribute
header <iostream> untuk menampilkan output dan <iomanip> untuk mengatur format angka desimal. Variabel celsius menyimpan suhu dalam Celsius, sedangkan fahrenheit digunakan untuk menghitung hasil konversi menggunakan rumus matematika. Perintah fixed dan setprecision(1) digunakan untuk menampilkan satu angka di belakang koma.

## Example 

### code snipet 1 
Memahami masalah 
Sebelum Anda menulis kode apa pun, cari tahu apa yang harus dimasukkan dan apa yang harus dikeluarkan :

   ```
      Masukan: sebuah bilangan bulat, suhu dalam Celsius. Misalnya 25.
      Output: satu baris teks, persis seperti ini 25 Celsius = 77.0 Fahrenheit.
   ```   
      
Kemudian selesaikan contoh tersebut secara manual. Masukkan 25ke dalam rumus, dan hitung dari kiri ke kanan: 25 * 9adalah 225, 225 / 5adalah 45, dan 45 + 32adalah 77. Itu sesuai dengan nilai 77.0pada contoh keluaran.

Jika Anda dapat menyelesaikan masalah ini secara manual, Anda tahu apa yang harus dilakukan oleh program tersebut.


### code snipet 2
Rencanakan Solusi
Tuliskan langkah-langkahnya dengan kata-kata sederhana, sebelum Anda menulis kode C++ apa pun. Ini disebut pseudocode (kode yang ditulis dengan kata-kata sederhana, yang tidak dapat dijalankan oleh komputer

   ```
      read celsius
      fahrenheit = celsius * 9 / 5 + 32
      print the text: celsius Celsius = fahrenheit Fahrenheit  
   ```    

### code snipet 3  
Tulis kode  

   ```  
      #include <iostream>
      #include <iomanip>
      using namespace std;

      int main() {
        int celsius = 25;
        double fahrenheit = celsius * 9 / 5 + 32;
        cout << fixed << setprecision(1);
        cout << celsius << " Celsius = " << fahrenheit << " Fahrenheit\n";
        return 0;
      }
   ```
      
fixeddan setprecision(1)mencetak dengan satu angka desimal: . Tanpa itu, akan mencetak (lihat Presisi Desimal ). Outputnya persis seperti yang diminta soal. Apakah kita sudah selesai? Belum cout!fahrenheit77.0cout77
      
### code snipet 4
Uji kode 

   ```
      int celsius = 25;
      double fahrenheit = celsius * 9 / 5 + 32;
   ```

Di dalam program

   ```   
      25 * 9 = 225
      225 / 5 = 45
      45 + 32 = 77  
   ```

Keluaran 

   ```
      25 Celsius = 77.0 Fahrenheit
   ```
   
mengharapkan

   ``` 
      25 Celsius = 77.0 Fahrenheit
   ```   

Pejelasan 
tes berhasil! Ini adalah contoh dari soal tersebut. 225 / 5Nilainya persis sama 45, jadi tidak ada yang hilang.  

Program tersebut berhasil melewati empat pengujian, tetapi masih mengalami kesalahan saat diuji menggunakan nilai `37`. Hal ini terjadi karena dalam C++, pembagian antara dua tipe data `int` akan menghasilkan bilangan bulat, sehingga angka di belakang koma tidak ikut ditampilkan

Kesalahan ini tidak terdeteksi pada pengujian sebelumnya karena nilai `225`, `0`, `900`, dan `-360` dapat dibagi 5 tanpa menghasilkan sisa. Oleh karena itu, pengujian perlu dilakukan menggunakan berbagai nilai agar kesalahan dalam program dapat ditemukan.  

### code snipet 5
Perbaiki dan Uji lagi 

   ```
      #include <iostream>
      #include <iomanip>
      using namespace std;

      void convert(int celsius) {
        double fahrenheit = celsius * 9.0 / 5 + 32;
        cout << celsius << " Celsius = " << fahrenheit << " Fahrenheit\n";
      }

      int main() {
        cout << fixed << setprecision(1);
        convert(25);
        convert(0);
        convert(100);
        convert(-40);
        convert(37);
   ```
   
        
## Security and Privacy  
Pemecahan masalah dalam program perlu memperhatikan validasi input agar data yang dimasukkan sesuai dengan kebutuhan dan tidak menyebabkan kesalahan perhitungan.

## Technical Summary  
Problem solving merupakan tahapan penyelesaian masalah dalam pemrograman melalui proses analisis, perencanaan, penulisan kode, pengujian, dan perbaikan program.

## Spesifications
none

## Compability  

| No. | Aspek                | Keterangan                          |
| --- | -------------------- | ----------------------------------- |
| 1   | Materi               | Pemecahan Masalah (Problem Solving) |
| 2   | GCC                  | Kompatibel                          |
| 3   | Clang                | Kompatibel                          |
| 4   | Microsoft Visual C++ | Kompatibel                          |
| 5   | Code::Blocks         | Kompatibel                          |
| 6   | Dev-C++              | Kompatibel                          |
| 7   | Visual Studio Code   | Kompatibel                          |

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
