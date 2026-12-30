---
date: 2026-12-28T09:00:00+07:00
title: "C++ If-Else"
group: "C++ If-Else –  Else"
sorts: 53
terms: "C++"
owner: "Selina Arissa" 
description: "Dokumentasi mengenai penggunaan pernyataan else dalam C++ untuk menjalankan blok kode ketika kondisi pada if bernilai salah (false)"
---

## General

Pernyataan "else" digunakan sebagai alternatif ketika kondisi pada pernyataan "if" bernilai "false". Jika kondisi "if" benar, program menjalankan blok "if". Namun, jika kondisi tersebut salah, program menjalankan blok "else".

Sintaks:

if (condition) {
    // kode jika kondisi true
} else {
    // kode jika kondisi false
}

W3Schools memberikan contoh menggunakan variabel "time" dengan nilai 20. Program memeriksa apakah "time" kurang dari 18. Jika benar, program menampilkan ""Good day."". Jika salah, program menampilkan ""Good evening."".

W3Schools juga menunjukkan penggunaan variabel boolean untuk menyimpan kondisi. Variabel "isDay" menyimpan hasil pemeriksaan "time < 18", kemudian digunakan dalam pernyataan "if...else".

## Attribute

- "if": kata kunci untuk memeriksa kondisi.
- "else": menjalankan blok kode ketika kondisi "if" bernilai salah.
- "condition": kondisi yang diperiksa oleh program.
- "true": nilai ketika kondisi benar.
- "false": nilai ketika kondisi salah.
- "<": operator perbandingan kurang dari.
- "int": tipe data bilangan bulat.
- "bool": tipe data yang menyimpan nilai benar atau salah.
- "time": variabel yang menyimpan nilai waktu.
- "isDay": variabel boolean yang menyimpan hasil pemeriksaan kondisi.
- "cout": perintah untuk menampilkan keluaran.
- "{ }": tanda pembuka dan penutup blok kode.

## Example

Berikut lima contoh penggunaan pernyataan "else". Dua contoh pertama mengikuti contoh pada W3Schools, sedangkan tiga contoh terakhir merupakan variasi penerapan materi.

### code snipet 1

int time = 20;

if (time < 18) {
    cout << "Good day.";
} else {
    cout << "Good evening.";
}

Penjelasan: Program memeriksa apakah "time" kurang dari 18. Karena nilainya 20, kondisi bernilai salah sehingga blok "else" dijalankan.

Output:

Good evening.

### code snipet 2

int time = 20;
bool isDay = time < 18;

if (isDay) {
    cout << "Good day.";
} else {
    cout << "Good evening.";
}

Penjelasan: Hasil pemeriksaan waktu disimpan dalam variabel "isDay". Karena hasilnya "false", program menjalankan blok "else".

Output:

Good evening.

### code snipet 3

int score = 60;

if (score >= 75) {
    cout << "You passed";
} else {
    cout << "You failed";
}

Penjelasan: Program memeriksa apakah nilai minimal 75. Karena nilai hanya 60, kondisi salah dan program menampilkan pesan gagal.

Output:

You failed

### code snipet 4

int number = 5;

if (number % 2 == 0) {
    cout << "Even";
} else {
    cout << "Odd";
}

Penjelasan: Operator "%" digunakan untuk memeriksa sisa pembagian. Karena 5 dibagi 2 memiliki sisa 1, program menjalankan blok "else".

Output:

Odd

### code snipet 5

int stock = 0;

if (stock > 0) {
    cout << "Stock available";
} else {
    cout << "Stock unavailable";
}

Penjelasan: Program memeriksa apakah jumlah stok lebih dari 0. Karena stok bernilai 0, program menjalankan blok "else".

Output:

Stock unavailable

## Security and Privacy
None 

## Technical Summary
Pernyataan else digunakan sebagai alternatif ketika kondisi pada if bernilai false. Dengan demikian, program dapat menentukan tindakan berdasarkan dua kemungkinan kondisi. 

## Spesifications
None 

## Compability
None

## Reference
W3Schools. (n.d.). C++ else. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_conditions_else.asp
