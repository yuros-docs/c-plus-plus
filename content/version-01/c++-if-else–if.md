---
date: 2026-12-28T09:00:00+07:00
title: "C++ If-Else"
group: "C++ If-Else –  If"
sorts: 52
terms: "C++"
owner: "Selina Arissa" 
description: "Dokumentasi mengenai penggunaan pernyataan if dalam C++ untuk menjalankan kode berdasarkan kondisi yang bernilai benar (true)"
---

## General

Pernyataan "if" digunakan untuk menentukan apakah suatu blok kode akan dijalankan berdasarkan kondisi tertentu. Jika kondisi bernilai "true", program menjalankan kode di dalam blok "if". Jika kondisi bernilai "false", kode di dalam blok tersebut dilewati.

Sintaks:

if (condition) {
    // kode yang dijalankan jika kondisi true
}

W3Schools memberikan contoh pemeriksaan dua angka, yaitu apakah angka 20 lebih besar dari 18. Karena kondisi tersebut benar, program menampilkan pesan.

Contoh lainnya menggunakan variabel "x" dan "y" untuk melakukan perbandingan. W3Schools juga menunjukkan bahwa hasil perbandingan dapat disimpan dalam variabel bertipe "bool", kemudian variabel tersebut digunakan sebagai kondisi "if".

## Attribute

- "if": kata kunci untuk memeriksa kondisi.
- "condition": kondisi yang akan diperiksa.
- "true": nilai ketika kondisi benar.
- "false": nilai ketika kondisi salah.
- ">": operator perbandingan lebih besar dari.
- "int": tipe data bilangan bulat.
- "bool": tipe data yang menyimpan nilai benar atau salah.
- "x" dan "y": variabel yang digunakan untuk perbandingan.
- "isGreater": variabel boolean yang menyimpan hasil perbandingan.
- "cout": perintah untuk menampilkan keluaran.
- "{ }": tanda pembuka dan penutup blok kode.


## Example

Berikut lima contoh penggunaan pernyataan "if". Tiga contoh pertama mengikuti contoh pada W3Schools, sedangkan dua contoh terakhir merupakan variasi penerapan materi.

### code snipet 1

```cpp
if (20 > 18) {
    cout << "20 is greater than 18";
}
```

Penjelasan: Program memeriksa apakah 20 lebih besar dari 18. Karena kondisi benar, pesan ditampilkan.

Output:

20 is greater than 18

### code snipet 2

```cpp
int x = 20;
int y = 18;

if (x > y) {
    cout << "x is greater than y";
}
```

Penjelasan: Program membandingkan nilai variabel "x" dan "y". Karena 20 lebih besar dari 18, program menampilkan pesan.

Output:

x is greater than y

### code snipet 3

```cpp
int x = 20;
int y = 18;
bool isGreater = x > y;

if (isGreater) {
    cout << "x is greater than y";
}
```

Penjelasan: Hasil perbandingan "x > y" disimpan dalam variabel boolean "isGreater". Karena nilainya "true", blok "if" dijalankan.

Output:

x is greater than y

### code snipet 4

```cpp
int age = 20;

if (age >= 18) {
    cout << "You are an adult";
}
```

Penjelasan: Program memeriksa apakah umur minimal 18 tahun. Karena umur bernilai 20, kondisi benar dan pesan ditampilkan.

Output:

You are an adult

### code snipet 5

```cpp
int score = 85;

if (score >= 75) {
    cout << "You passed";
}
```

Penjelasan: Program memeriksa apakah nilai minimal 75. Karena nilai 85 memenuhi kondisi, program menampilkan pesan kelulusan.

Output:

You passed

## Security and Privacy
None 

## Technical Summary
Pernyataan if menjalankan blok kode apabila kondisi bernilai true. Jika kondisi false, blok kode tersebut dilewati.

## Spesifications
None 

## Compability
None

## Reference
W3Schools. (n.d.). C++ if. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_conditions.asp
