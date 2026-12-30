---
date: 2026-12-30T14:34:00+07:00
title: c++ recursion
group: c++
sorts: 9
terms: programming
owner: nauval putra din cavel
description: explanation and examples of recursion in c++, including base cases, call stack mechanics, and recursive algorithms.
---

## General

Dalam pemrograman C++, **recursion** (rekursi) adalah teknik ketika sebuah fungsi memanggil dirinya sendiri secara langsung maupun tidak langsung untuk menyelesaikan masalah yang dapat dipecah menjadi sub-masalah yang lebih kecil.

Setiap fungsi rekursif yang valid wajib memiliki **base case** (kondisi berhenti) agar pemanggilan berulang tidak berjalan tanpa henti. Tanpa kondisi berhenti, program akan menghabiskan ruang *call stack* dan memicu *stack overflow*.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Recursion, Base Case, Recursive Step, Call Stack
* **Tingkat Kesulitan:** Menengah (Intermediate)
* **Catatan:** Bandingkan rekursi dengan iterasi (*loop*) untuk kasus berulang sederhana karena rekursi menambah *overhead* pada *call stack*.

## Example

### code snipet 1

Contoh dasar dari W3Schools: menjumlahkan seluruh angka dari `k` hingga `0` menggunakan rekursi.

```cpp
#include <iostream>
using namespace std;

int sum(int k) {
  if (k > 0) {
    return k + sum(k - 1);
  } else {
    return 0;
  }
}

int main() {
  int result = sum(10);
  cout << result;
  return 0;
}
```
### code snipet 2
```cpp
Menghitung faktorial bilangan bulat non-negatif (n!) dengan rekursi.
#include <iostream>
using namespace std;

int factorial(int n) {
  if (n <= 1) {
    return 1;
  }
  return n * factorial(n - 1);
}

int main() {
  cout << "5! = " << factorial(5) << "\n";
  return 0;
}
```
### code snipet 3
```cpp
Menghitung pangkat bilangan bulat (base^exp) secara rekursif.
#include <iostream>
using namespace std;

int power(int base, int exp) {
  if (exp == 0) {
    return 1;
  }
  return base * power(base, exp - 1);
}

int main() {
  cout << "2^5 = " << power(2, 5) << "\n";
  return 0;
}
```
### code snipet 4
```cpp
Menghitung bilangan Fibonacci ke-n menggunakan rekursi.
#include <iostream>
using namespace std;

int fibonacci(int n) {
  if (n <= 1) {
    return n;
  }
  return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
  cout << "Fibonacci(6) = " << fibonacci(6) << "\n";
  return 0;
}
```
### code snipet 5
```cpp
Menghitung jumlah rentang angka antara start dan end dengan base case eksplisit.
#include <iostream>
using namespace std;

int sumRange(int start, int end) {
  if (start > end) {
    return 0;
  }
  return start + sumRange(start + 1, end);
}

int main() {
  cout << "Jumlah 3..7 = " << sumRange(3, 7) << "\n";
  return 0;
}
```
## Security and Privacy
Rekursi tidak memiliki dampak langsung terhadap privasi, tetapi dapat berdampak pada keamanan dan ketersediaan (DoS) jika kedalaman rekursi bergantung pada input pengguna tanpa batas. Masukan yang tidak tervalidasi dapat memicu stack overflow dan menghentikan proses secara paksa.
## Technical Summary
 * Setiap pemanggilan rekursif mendorong stack frame baru ke memori call stack.
 * Base case menghentikan ekspansi stack dan memulai proses unwinding nilai kembalian.
 * Rekursi pohon seperti Fibonacci naif memiliki kompleksitas waktu eksponensial (O(2^n)) tanpa memoization.
## Spesifications
 * Standar Bahasa: Didukung di semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> untuk operasi input/output standar.
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh fungsi rekursif dan optimasi kompilator |
| Clang | Kompatibel | Mendukung penuh fungsi rekursif |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh fungsi rekursif |
| Bahasa C | Kompatibel | Konsep dan sintaks rekursi dasar identik |
## Reference
* W3Schools. (n.d.). C++ functions. https://www.w3schools.com/cpp/cpp_functions.asp

