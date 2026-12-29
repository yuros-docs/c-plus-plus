---
date: 2026-12-29T09:00:00+07:00
title: C++ multidimensional array
group: C++ 
sorts: 14
terms: "programing"
owner: Adya Adzra Aisyah 
description: Penggunaan array 2D dan 3D di C++ beserta contoh permainan Battleship sederhana.
---


## General
Multi-dimensional array adalah array di dalam array. Struktur ini biasa dipakai untuk menyajikan tabel, matriks, atau *grid*.

## Attribute
- Bahasa: C++
- Topik: Data Structures — Multi-Dimensional Arrays
- Format: Markdown (`.md`) sesuai `sample.md`
- Sumber: W3Schools C++

## Example

### code snippet 1

Mengubah elemen array 2D:

```cpp
string letters[2][4] = {
  { "A", "B", "C", "D" },
  { "E", "F", "G", "H" }
};
letters[0][0] = "Z";
cout << letters[0][0];
```






penjelasan: Mengganti elemen baris 0, kolom 0 menjadi "Z".


###  code snipet 2
iterasi array 2D
```cpp
string letters[2][4] = {
  { "A", "B", "C", "D" },
  { "E", "F", "G", "H" }
};
for (int i = 0; i < 2; i++) {
  for (int j = 0; j < 4; j++) {
    cout << letters[i][j] << "\n";
  }
}
```


penjelasan: Dua lapis perulangan untuk baris dan kolom.

###  code snipet 3
Iterasi array 3D
```cpp
string letters[2][2][2] = {
  { { "A", "B" }, { "C", "D" } },
  { { "E", "F" }, { "G", "H" } }
};
for (int i = 0; i < 2; i++) {
  for (int j = 0; j < 2; j++) {
    for (int k = 0; k < 2; k++) {
      cout << letters[i][j][k] << "\n";
    }
  }
}

```
penjelasan: Menambah satu lapis perulangan (k) untuk dimensi ketiga.

###  code snipet 4
papan battleship 4x4
```cpp
battle ships[4][4] = {
  { 0, 1, 1, 0 },
  { 0, 0, 0, 0 },
  { 0, 0, 1, 0 },
  { 0, 0, 1, 0 }
};

```
penjelasan: 1 menandai posisi kapal, 0 menandai petak kosong.

###  code snipet 5
Logika tebak koordinat Battleship
```cpp
int hits = 0;
int numberOfTurns = 0;
while (hits < 4) {
  int row, column;
  cout << "Selecting coordinates\n";
  cout << "Choose a row number between 0 and 3: ";
  cin >> row;
  cout << "Choose a column number between 0 and 3: ";
  cin >> column;
  if (ships[row][column]) {
    ships[row][column] = 0;
    hits++;
    cout << "Hit! " << (4 - hits) << " left.\n\n";
  } else {
    cout << "Miss\n\n";
  }
  numberOfTurns++;
}
cout << "Victory!\n";
cout << "You won in " << numberOfTurns << " turns";
```
penjelasan: Berjalan hingga keempat kapal berhasil ditebak.

## Security and Privacy
Validasi input row dan column supaya tetap berada di rentang 0 sampai 3

## Technical Summary
- Jumlah lapis perulangan mengikuti jumlah dimensi array.
- Efektif untuk struktur grid dan koordinat.

## Spesifications
-  Standar: C++98 ke atas (disarankan C++11 atau lebih baru)
- Header: <iostream>, <string>
- Namespace: std
- Compiler: GCC (g++), Clang, atau MSVC

## Compability
| Komponen / Standar | Status | Keterangan |
| :--- | :--- | :--- |
| C++98 / C++03 | Didukung penuh | Mendukung penuh |
| C++11 ke atas | Didukung penuh | Mendukung penuh |
| Compiler | Didukung | Berjalan baik di GCC (`g++`), Clang, dan MSVC |


## Reference
W3Schools. (n.d)  C++ tutorial. Diakses 28 Desember 2026, dari https://www.w3schools.com/cpp/default.asp



