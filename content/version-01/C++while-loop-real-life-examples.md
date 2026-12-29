---
date: 2026-12-24T09:00:00+07:00
title: C++While loop real life examples 
group: C++
sorts: 1
terms: "programing"
owner: Adya Adzra Aisyah 
description: Dokumentasi contoh penerapan while loop pada kehidupan nyata (countdown, bilangan genap, pembalik angka, Yatzy) serta tantangan kode menghitung 1 sampai 5 di C++ berdasarkan materi W3Schools.
---

## General
Materi ini menggabungkan contoh penerapan loop atau perulangan pada kehidupan nyata pada bahasa C++, baik menggunakan `while` loop maupun `for` loop. Pada bagian `while` loop tercakup hitung mundur, pencetakan bilangan genap, pembalikan angka, dan permainan Yatzy, sedangkan pada bagian `for` loop tercakup kelipatan sepuluh, bilangan genap dan ganjil, deret pangkat dua, serta tabel perkalian

## Attribute
Bahasa: C++
- Topik: Loops — While Loop & For Loop Real-Life Examples
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++
## Example

###  code snipet 1
Hitung mundur sederhana menggunakan `while` loop:
```cpp

int countdown = 3;
while (countdown > 0) {
  cout << countdown << "\n";
  countdown--;
}
cout << "Happy New Year!!\n";
```
Penjelasan: Nilai countdown dikurangi satu pada setiap iterasi hingga mencapai 0, lalu mencetak pesan akhir. 

###  code snipet 2
Membalik urutan angka menggunakan while loop
```cpp
int numbers = 12345;
int revNumbers = 0;

while (numbers) {
  revNumbers = revNumbers * 10 + numbers % 10;
  numbers /= 10;
}
```
Penjelasan: Mengambil digit terakhir dengan % 10 untuk disusun ke revNumbers, lalu menghapus digit tersebut lewat /= 10.  

###  code snipet 3
Simulasi permainan Yatzy dengan while loop dan percabangan if-else:
```cpp
int dice = 1;
while (dice <= 6) {
  if (dice < 6) {
    cout << "No Yatzy\n";
  } else {
    cout << "Yatzy!\n";
  }
  dice = dice + 1;
}
```
Penjelasan: Mencetak No Yatzy untuk nilai 1 hingga 5, dan Yatzy! saat dice bernilai 6.
###  code snipet 4
```cpp
Deret pangkat dua hingga 512 menggunakan for loop

for (int i = 2; i <= 512; i *= 2) {
  cout << i << "\n";
}
```
Penjelasan: Nilai i dikalikan 2 pada setiap putaran selama masih memenuhi batas i <= 512.
###  code snipet 5
Tabel perkalian untuk angka tertentu menggunakan for loop:
```cpp
int number = 2;
int i;

// Print the multiplication table for the number 2
for (i = 1; i <= 10; i++) {
  cout << number << " x " << i << " = " << number * i << "\n";
}
```
Penjelasan: Mengulang i dari 1 sampai 10 untuk menampilkan hasil perkalian number dengan tiap pengali

## Security and Privacy
Tidak ada data sensitif pada contoh-contoh ini. Pastikan kondisi berhenti serta pembaruan variabel (countdown--, numbers /= 10, dice++, i *= 2) tetap berjalan agar tidak memicu infinite loop. 

## Technical Summary
1. while loop sesuai untuk kondisi berhenti berbasis keadaan (seperti hitung mundur atau pemrosesan digit).  
2. for loop rapi untuk iterasi terukur (seperti deret pangkat dua dan tabel perkalian).  
3. Keduanya dapat dikombinasikan dengan percabangan if-else untuk logika aturan tertentu

## Spesifications

• Standar: C++98 ke atas (disarankan C++11 atau lebih baru)
• Header: <iostream>
• Namespace: std
• Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Didukung penuh | Mendukung penuh contoh dasar dan perulangan standar |
| C++11 / C++14 / C++17 | Didukung penuh | Mendukung penuh seluruh contoh, termasuk fitur modern |
| Compiler | Didukung | GCC (`g++`), Clang, dan MSVC dapat mengompilasi tanpa konfigurasi khusus |



## Reference
W3Schools. (n.d.) C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp


