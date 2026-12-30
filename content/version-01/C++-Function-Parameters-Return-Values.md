DOKUMENTASI 2 c++ function parameters - return values
---
date: 2026-12-30 14:24:00 +0700
title: c++ function parameters - return values
group: c++
sorts: 2
terms: programming
owner: nauval putra din cavel
description: explanation and examples of returning values from functions using the return keyword in c++.
---

## General

Dalam pemrograman C++, kata kunci `void` menunjukkan bahwa fungsi tidak mengembalikan nilai. Jika kamu ingin fungsi menghasilkan dan mengembalikan sebuah nilai ke pemanggilnya, gunakan tipe data yang sesuai (seperti `int`, `double`, atau `string`) alih-alih `void`, lalu akhiri dengan pernyataan `return`.

Nilai yang dikembalikan dapat langsung dicetak, disimpan ke variabel, atau dipakai sebagai argumen pada ekspresi berikutnya.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Return Keyword, Return Type, Value Semantics
* **Tingkat Kesulitan:** Pemula (Beginner)
* **Catatan:** Tipe ekspresi pada `return` harus cocok atau dapat dikonversi secara aman ke tipe kembalian fungsi.

## Example

### code snipet 1

Contoh dasar dari W3Schools: fungsi `myFunction` mengembalikan hasil `5 + x`.

```cpp
#include <iostream>
using namespace std;

int myFunction(int x) {
  return 5 + x;
}

int main() {
  cout << myFunction(3);
  return 0;
}

code snipet 2
Mengembalikan hasil penjumlahan dua parameter ke dalam variabel di main().
#include <iostream>
using namespace std;

int addNumbers(int a, int b) {
  return a + b;
}

int main() {
  int total = addNumbers(12, 8);
  cout << "Total: " << total << "\n";
  return 0;
}

code snipet 3
Menggunakan nilai kembalian fungsi untuk melakukan operasi lanjutan.
#include <iostream>
using namespace std;

int square(int n) {
  return n * n;
}

int main() {
  int result = square(4) + 10;
  cout << "Hasil: " << result << "\n";
  return 0;
}

code snipet 4
Mengembalikan nilai bool untuk pengecekan kondisi.
#include <iostream>
using namespace std;

bool isAdult(int age) {
  return age >= 18;
}

int main() {
  cout << (isAdult(20) ? "Dewasa" : "Belum dewasa") << "\n";
  return 0;
}

code snipet 5
Mengembalikan std::string dari fungsi berbasis parameter.
#include <iostream>
#include <string>
using namespace std;

string makeGreeting(string name) {
  return "Halo, " + name + "!";
}

int main() {
  cout << makeGreeting("Nauval") << "\n";
  return 0;
}

Security and Privacy
Pengembalian nilai primitif atau string sederhana tidak memiliki dampak langsung terhadap keamanan atau privasi. Hindari mengembalikan referensi atau pointer ke variabel lokal (dangling reference) karena dapat memicu undefined behavior.
Technical Summary
 * Nilai kembalian dikirim kembali ke titik pemanggilan sesuai tipe deklarasi fungsi.
 * Eksekusi fungsi berhenti segera setelah pernyataan return dijalankan.
 * Untuk objek besar, move semantics (sejak C++11) membantu mengurangi biaya penyalinan saat return.
Spesifications
 * Standar Bahasa: Kompatibel dengan semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> untuk contoh berbasis string).
Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh return values |
| Clang | Kompatibel | Mendukung penuh return values |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh return values |
| Bahasa C | Kompatibel | Sintaks return dasar serupa |
Reference
 * W3Schools – C++ Function Parameters: https://www.w3schools.com/cpp/cpp_function_param.asp
