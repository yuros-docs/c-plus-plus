---
date: 2026-12-28T09:00:00+07:00
title: "C++ If-Else"
group: "C++ If-Else –  Else If"
sorts: 54
terms: "C++"
owner: "Selina Arissa" 
description: "Dokumentasi mengenai penggunaan pernyataan else if dalam C++ untuk memeriksa kondisi baru ketika kondisi sebelumnya bernilai salah (false)"
---

## General

Pernyataan "else if" digunakan untuk memeriksa kondisi tambahan ketika kondisi pada "if" sebelumnya bernilai "false". Dengan "else if", program dapat memeriksa beberapa kondisi secara berurutan dan menjalankan blok kode sesuai kondisi yang terpenuhi.

Pemeriksaan kondisi dilakukan dari atas ke bawah. Ketika salah satu kondisi bernilai "true", blok kode yang sesuai akan dijalankan dan kondisi berikutnya tidak diperiksa lagi.

Sintaks:

if (condition1) {
    // dijalankan jika condition1 true
} else if (condition2) {
    // dijalankan jika condition1 false dan condition2 true
} else {
    // dijalankan jika kedua kondisi false
}

W3Schools memberikan contoh penggunaan variabel "time" dengan nilai 16. Program memeriksa apakah waktu kurang dari 12. Jika tidak, program memeriksa apakah waktu kurang dari 18. Karena nilai 16 memenuhi kondisi kedua, program menampilkan ""Good day."".

W3Schools juga memberikan contoh penggunaan variabel boolean "isMorning" dan "isDay". Kedua variabel tersebut menyimpan hasil pemeriksaan kondisi sehingga dapat digunakan dalam pernyataan "if...else if".

## Attribute

- "if": memeriksa kondisi pertama.
- "else if": memeriksa kondisi berikutnya jika kondisi sebelumnya bernilai "false".
- "else": menjalankan blok kode jika seluruh kondisi sebelumnya bernilai "false".
- "condition1": kondisi pertama yang diperiksa.
- "condition2": kondisi kedua yang diperiksa.
- "int": tipe data untuk menyimpan bilangan bulat.
- "bool": tipe data untuk menyimpan nilai benar atau salah.
- "time": variabel yang menyimpan nilai waktu.
- "isMorning": variabel boolean yang menyimpan hasil kondisi waktu kurang dari 12.
- "isDay": variabel boolean yang menyimpan hasil kondisi waktu kurang dari 18.
- "<": operator perbandingan kurang dari.
- "cout": perintah untuk menampilkan keluaran.
- "{ }": tanda pembuka dan penutup blok kode.

## Example

Berikut lima contoh penggunaan pernyataan "else if". Dua contoh pertama mengikuti contoh pada W3Schools, sedangkan tiga contoh berikutnya merupakan variasi penerapan materi.

### code snipet 1

```cpp
int time = 16;

if (time < 12) {
    cout << "Good morning.";
} else if (time < 18) {
    cout << "Good day.";
} else {
    cout << "Good evening.";
}
```

Penjelasan: Program memeriksa nilai "time". Kondisi pertama bernilai "false" karena 16 tidak kurang dari 12. Kondisi kedua bernilai "true" karena 16 kurang dari 18. Oleh karena itu, program menampilkan "Good day.".

Output:

Good day.

### code snipet 2

```cpp
int time = 16;
bool isMorning = time < 12;
bool isDay = time < 18;

if (isMorning) {
    cout << "Good morning.";
} else if (isDay) {
    cout << "Good day.";
} else {
    cout << "Good evening.";
}
```

Penjelasan: Program menyimpan hasil pemeriksaan kondisi ke dalam variabel boolean "isMorning" dan "isDay". Karena "isMorning" bernilai "false" dan "isDay" bernilai "true", program menampilkan "Good day.".

Output:

Good day.

### code snipet 3

```cpp
int score = 85;

if (score >= 90) {
    cout << "Grade A";
} else if (score >= 80) {
    cout << "Grade B";
} else {
    cout << "Grade C";
}
```

Penjelasan: Program memeriksa nilai berdasarkan beberapa kondisi. Nilai 85 tidak memenuhi kondisi pertama, tetapi memenuhi kondisi kedua. Oleh karena itu, program menampilkan "Grade B".

Output:

Grade B

### code snipet 4

```cpp
int age = 17;

if (age < 13) {
    cout << "Child";
} else if (age < 18) {
    cout << "Teenager";
} else {
    cout << "Adult";
}
```

Penjelasan: Program memeriksa kategori umur. Karena umur 17 tidak kurang dari 13 tetapi kurang dari 18, program menampilkan "Teenager".

Output:

Teenager

### code snipet 5

```cpp
int number = 0;

if (number > 0) {
    cout << "Positive";
} else if (number < 0) {
    cout << "Negative";
} else {
    cout << "Zero";
}
```

Penjelasan: Program memeriksa apakah bilangan positif atau negatif. Karena nilai "number" adalah 0, kedua kondisi bernilai "false", sehingga program menjalankan blok "else".

Output:

Zero

## Security and Privacy
None 

## Technical Summary
Pernyataan else if digunakan untuk memeriksa beberapa kondisi secara berurutan. Program menjalankan blok kode pertama yang kondisinya bernilai true.      

## Spesifications
None 

## Compability
None 

## Reference
W3Schools. (n.d.). C++ else if. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_conditions_elseif.asp
