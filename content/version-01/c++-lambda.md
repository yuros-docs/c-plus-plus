---
date: 2026-12-30T14:35:00+07:00
title: c++ lambda
group: c++
sorts: 10
terms: programming
owner: nauval putra din cavel
description: explanation and examples of lambda expressions in c++, covering syntax, capture clauses, parameters, and usage with algorithms.
---

## General

Dalam pemrograman modern C++ (mulai C++11), **lambda expression** adalah fungsi anonim (tanpa nama) yang dapat didefinisikan langsung di tempat pemanggilannya. Lambda sering dipakai untuk *callback*, *event handler*, atau operasi singkat bersama algoritma standar seperti `std::sort` dan `std::for_each`.

Bentuk umumnya adalah:
`[capture](parameters) -> return_type { body }`

Bagian *capture clause* (`[]`) menentukan variabel di sekitar lambda yang boleh diakses di dalam tubuh fungsi—baik secara nilai (`[x]`, `[=]`) maupun referensi (`[&x]`, `[&]`).

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Lambda Expression, Capture Clause, Anonymous Function, `std::function`
* **Tingkat Kesulitan:** Menengah (Intermediate)
* **Catatan:** Gunakan capture referensi `[&]` dengan hati-hati pada lambda yang disimpan melebihi *scope* variabel aslinya agar tidak terjadi *dangling reference*.

## Example

### code snipet 1

Contoh dasar lambda tanpa *capture* dan langsung dipanggil.

```cpp
#include <iostream>
using namespace std;

int main() {
  auto message = []() {
    cout << "Hello from C++ Lambda!\n";
  };

  message();
  return 0;
}
```
### code snipet 2
```cpp
#include <iostream>
using namespace std;

int main() {
  auto add = [](int a, int b) {
    return a + b;
  };

  cout << "Hasil: " << add(7, 8) << "\n";
  return 0;
}
```
### code snipet 3
```cpp
Menangkap variabel lokal secara nilai ([=]) dan secara referensi ([&]).
#include <iostream>
using namespace std;

int main() {
  int base = 10;
  int total = 0;

  auto addByValue = [base](int x) { return base + x; };
  auto addToTotal = [&total](int x) { total += x; };

  cout << addByValue(5) << "\n";
  addToTotal(15);
  cout << "Total: " << total << "\n";
  return 0;
}
```
### code snipet 4
Menggunakan lambda sebagai predikat pengurutan pada std::sort.
```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main() {
  vector<int> nums = {40, 10, 30, 20};
  sort(nums.begin(), nums.end(), [](int a, int b) {
    return a > b; // Urut menurun
  });

  for (int n : nums) {
    cout << n << " ";
  }
  cout << "\n";
  return 0;
}
```
### code snipet 5
Generic lambda (sejak C++14) menggunakan parameter auto.
```cpp
#include <iostream>
using namespace std;

int main() {
  auto printTwice = [](const auto& value) {
    cout << value << " | " << value << "\n";
  };

  printTwice(42);
  printTwice("C++");
  return 0;
}
```
## Security and Privacy
Lambda tidak memiliki dampak langsung terhadap privasi, tetapi capture referensi ([&] atau [&var]) yang keluar dari scope (misalnya disimpan ke callback asinkron) dapat menyebabkan use-after-free atau dangling reference. Hindari juga default capture [=] / [&] pada kode produksi bila ada variabel sensitif yang tidak perlu ikut tertangkap.
## Technical Summary
 * Kompilator menurunkan setiap lambda menjadi objek closure unik bertipe anonim.
 * Mutable lambda ([x]() mutable { ... }) diperlukan jika ingin mengubah salinan variabel yang di-capture secara nilai.
 * Sejak C++14 tersedia generic lambda (auto), dan sejak C++20 tersedia template lambda.
## Spesifications
 * Standar Bahasa: Minimum C++11 (dengan peningkatan fitur di C++14, C++17, C++20, dan C++23).
 * Header Wajib: <iostream> (serta <algorithm> dan <vector> untuk code snipet 4).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh sejak C++11 (gunakan -std=c++11 atau lebih baru) |
| Clang | Kompatibel | Mendukung penuh sejak C++11 |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh sejak VS 2012/2015+ |
| Bahasa C | Tidak Kompatibel | C standar tidak memiliki lambda expression |
## Reference
 * W3Schools. (n.d.). C++ function return values. https://www.w3schools.com/cpp/cpp_function_return.asp

