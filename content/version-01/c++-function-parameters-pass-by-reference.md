---
date: 2026-12-30T14:25:00+07:00
title: c++ function parameters - pass by reference
group: c++
sorts: 3
terms: programming
owner: nauval putra din cavel
description: explanation and examples of passing arguments by reference using the ampersand operator in c++.
---

## General

Secara bawaan (*pass-by-value*), fungsi di C++ menerima salinan nilai dari argumen yang dikirimkan. Dengan **pass by reference** menggunakan operator `&` pada parameter, fungsi merujuk langsung ke variabel aslinya di memori sehingga perubahan nilai di dalam fungsi akan ikut memengaruhi variabel di luar fungsi.

Teknik ini berguna untuk menukar nilai dua variabel, menghemat biaya penyalinan objek besar, atau mengembalikan lebih dari satu hasil melalui parameter.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Pass by Reference, Reference Operator (`&`), Alias, Mutability
* **Tingkat Kesulitan:** Pemula hingga Menengah (Beginner – Intermediate)
* **Catatan:** Gunakan `const T&` jika ingin menghindari penyalinan objek besar tanpa mengizinkan fungsi mengubah nilai aslinya.

## Example

### code snipet 1

Contoh dasar dari W3Schools: menukar nilai dua variabel menggunakan parameter referensi `swapNums`.

```cpp
#include <iostream>
using namespace std;

void swapNums(int &x, int &y) {
  int z = x;
  x = y;
  y = z;
}

int main() {
  int firstNum = 10;
  int secondNum = 20;

  cout << "Before swap: " << "\n";
  cout << firstNum << secondNum << "\n";

  swapNums(firstNum, secondNum);

  cout << "After swap: " << "\n";
  cout << firstNum << secondNum << "\n";

  return 0;
}
```
### code snipet 2
Menambah nilai variabel asli secara langsung di dalam fungsi.
```cpp
#include <iostream>
using namespace std;

void addBonus(int &score, int bonus) {
  score += bonus;
}

int main() {
  int playerScore = 100;
  addBonus(playerScore, 25);
  cout << "Score: " << playerScore << "\n";
  return 0;
}
```
### code snipet 3
Mengubah isi string melalui referensi tanpa menyalin ulang seluruh teks.
```cpp
#include <iostream>
#include <string>
using namespace std;

void appendSuffix(string &text, const string &suffix) {
  text += suffix;
}

int main() {
  string label = "report";
  appendSuffix(label, "_v1");
  cout << label << "\n";
  return 0;
}
```
### code snipet 4
Menggunakan parameter referensi untuk menormalisasi nilai input agar tidak negatif.
```cpp
#include <iostream>
using namespace std;

void clampNonNegative(int &value) {
  if (value < 0) {
    value = 0;
  }
}

int main() {
  int delta = -15;
  clampNonNegative(delta);
  cout << "Delta: " << delta << "\n";
  return 0;
}
```
### code snipet 5
Menghitung kuadrat dan kubik sekaligus ke dua variabel keluaran menggunakan referensi.
```cpp
#include <iostream>
using namespace std;

void calcPowers(int n, int &squareOut, int &cubeOut) {
  squareOut = n * n;
  cubeOut = n * n * n;
}

int main() {
  int sq = 0, cb = 0;
  calcPowers(3, sq, cb);
  cout << "Square: " << sq << ", Cube: " << cb << "\n";
  return 0;
}
```
## Security and Privacy
Mutasi langsung melalui non-const reference dapat memperbesar risiko side effects yang sulit dilacak jika kontrak fungsi tidak jelas, terutama saat menangani struktur data bersama atau kredensial. Selalu tandai parameter baca-saja dengan const untuk menjaga integritas data.
## Technical Summary
 * Parameter bertipe T& mengikat alias ke objek lvalue yang diteruskan saat pemanggilan.
 * Tidak ada salinan objek baru yang dibuat untuk parameter referensi.
 * Argumen literal atau ekspresi sementara tidak dapat diikat ke non-const lvalue reference.
## Spesifications
 * Standar Bahasa: Kompatibel dengan semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> untuk contoh berbasis string).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh lvalue dan const reference |
| Clang | Kompatibel | Mendukung penuh lvalue dan const reference |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh lvalue dan const reference |
| Bahasa C | Tidak Kompatibel | C tidak memiliki tipe referensi &; gunakan pointer |
## Reference
 * W3Schools. (n.d.). C++ function parameters. https://www.w3schools.com/cpp/cpp_function_param.asp

