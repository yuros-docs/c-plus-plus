---
date: 2026-12-30T14:29:00+07:00
title: c++ function parameters - pass arrays
group: c++
sorts: 4
terms: programming
owner: nauval putra din cavel
description: explanation and examples of passing arrays to functions in c++.
---

## General

Di dalam C++, kita dapat meneruskan **array** ke dalam sebuah fungsi sebagai parameter. Ketika *raw array* diteruskan ke fungsi, array tersebut mengalami *array-to-pointer decay* (diperlakukan sebagai pointer ke elemen pertamanya), sehingga fungsi menerima alamat memori array tersebut dan perubahan elemen di dalam fungsi dapat memengaruhi array asli.

Karena ukuran *raw array* tidak otomatis ikut terbawa di dalam fungsi, biasanya kita juga menyertakan parameter ukuran (`size`) atau menggunakan kontainer modern seperti `std::array` / `std::vector`.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Array Parameters, Array Decay, Bounds Checking, `std::array` / `std::vector`
* **Tingkat Kesulitan:** Pemula hingga Menengah (Beginner – Intermediate)
* **Catatan:** Selalu sertakan ukuran array atau gunakan kontainer standar agar tidak terjadi pembacaan/penulisan di luar batas memori.

## Example

### code snipet 1

Contoh dasar dari W3Schools: meneruskan array `myNumbers` ke fungsi `myFunction`.

```cpp
#include <iostream>
using namespace std;

void myFunction(int myNumbers[5]) {
  for (int i = 0; i < 5; i++) {
    cout << myNumbers[i] << "\n";
  }
}

int main() {
  int myNumbers[5] = {10, 20, 30, 40, 50};
  myFunction(myNumbers);
  return 0;
}
```
### code snipet 2
Meneruskan array beserta jumlah elemennya untuk menghitung total nilai.
```cpp
#include <iostream>
using namespace std;

int sumArray(int arr[], int size) {
  int total = 0;
  for (int i = 0; i < size; i++) {
    total += arr[i];
  }
  return total;
}

int main() {
  int nums[] = {2, 4, 6, 8};
  cout << "Total: " << sumArray(nums, 4) << "\n";
  return 0;
}
```
### code snipet 3
Mengubah isi elemen array di dalam fungsi melalui parameter array.
```cpp
#include <iostream>
using namespace std;

void doubleElements(int arr[], int size) {
  for (int i = 0; i < size; i++) {
    arr[i] *= 2;
  }
}

int main() {
  int data[3] = {1, 3, 5};
  doubleElements(data, 3);
  cout << data[0] << ", " << data[1] << ", " << data[2] << "\n";
  return 0;
}
```
### code snipet 4
Melindungi array agar tidak termodifikasi di dalam fungsi menggunakan const.
```cpp
#include <iostream>
using namespace std;

void printReadOnly(const int arr[], int size) {
  for (int i = 0; i < size; i++) {
    cout << arr[i] << " ";
  }
  cout << "\n";
}

int main() {
  int scores[4] = {80, 85, 90, 95};
  printReadOnly(scores, 4);
  return 0;
}
```
### code snipet 5
Alternatif modern C++ menggunakan std::array yang mempertahankan informasi ukuran.
```cpp
#include <array>
#include <iostream>
using namespace std;

void printArray(const array<int, 3>& arr) {
  for (int val : arr) {
    cout << val << " ";
  }
  cout << "\n";
}

int main() {
  array<int, 3> items = {100, 200, 300};
  printArray(items);
  return 0;
}
```
## Security and Privacy
Meneruskan raw array tanpa batas ukuran yang jelas berisiko menyebabkan buffer overflow atau out-of-bounds read, yang merupakan celah keamanan klasik di C/C++. Gunakan const, parameter ukuran yang tervalidasi, atau kontainer seperti std::vector / std::array dengan .at() bila perlu pengecekan batas.
## Technical Summary
 * void f(int arr[5]) dan void f(int arr[]) diperlakukan kompilator sebagai void f(int* arr).
 * sizeof(arr) di dalam fungsi mengembalikan ukuran pointer, bukan ukuran seluruh array.
 * std::array dan std::vector menyimpan ukuran dan aman diteruskan via referensi.
## Spesifications
 * Standar Bahasa: Raw array didukung di semua standar C++; std::array tersedia mulai C++11.
 * Header Wajib: <iostream> (dan <array> untuk code snipet 5).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung raw array dan std::array |
| Clang | Kompatibel | Mendukung raw array dan std::array |
| MSVC (Visual Studio) | Kompatibel | Mendukung raw array dan std::array |
| Bahasa C | Sebagian Kompatibel | Mendukung raw array, tidak memiliki std::array |
## Reference
 * W3Schools. (n.d.). C++ function arrays. https://www.w3schools.com/cpp/cpp_function_array.asp


