DOKUMENTASI 1 c++ function parameters - multiple parameters
---
date: 2026-12-30T14:21:00 +0700
title: "c++ function parameters - multiple parameters"
group: "c++"
sorts: 1
terms: "programming"
owner: nauval putra din cavel
description: "explanation and examples of passing multiple parameters to functions in c++."
---

## General

Di dalam C++, sebuah fungsi dapat menerima **lebih dari satu parameter** (dipisahkan dengan tanda koma `,`). Saat fungsi dipanggil, jumlah argumen yang diberikan harus sesuai dengan jumlah parameter yang dideklarasikan, serta urutannya juga harus cocok.

Penggunaan *multiple parameters* membuat fungsi lebih fleksibel karena dapat mengolah beberapa nilai sekaligus dalam satu pemanggilan.

## Attribute

* **Bahasa Pemrograman:** C++
* **Konsep Utama:** Multiple Parameters, Arguments, Comma-Separated List, Function Call
* **Tingkat Kesulitan:** Pemula (Beginner)
* **Catatan:** Pastikan urutan tipe data argumen saat pemanggilan selaras dengan urutan parameter pada deklarasi fungsi.

## Example

### code snipet 1

Contoh dasar dari W3Schools: fungsi `myFunction` menerima dua parameter (`fname` dan `age`).

#include <iostream>
#include <string>
using namespace std;

void myFunction(string fname, int age) {
  cout << fname << " Refsnes. " << age << " years old. \n";
}

int main() {
  myFunction("Liam", 3);
  myFunction("Jenny", 14);
  myFunction("Anja", 30);
  return 0;
}

### code snipet 2
Fungsi dengan tiga parameter berbeda tipe data untuk mencetak ringkasan data mahasiswa.
#include <iostream>
#include <string>
using namespace std;

void printStudent(string name, int semester, double gpa) {
  cout << name << " | Sem " << semester << " | GPA: " << gpa << "\n";
}

int main() {
  printStudent("Nauval", 5, 3.75);
  printStudent("Rina", 3, 3.90);
  return 0;
}

### code snipet 3
Mengembalikan hasil perhitungan dari fungsi yang menerima dua parameter numerik.
#include <iostream>
using namespace std;

int multiply(int a, int b) {
  return a * b;
}

int main() {
  cout << "Hasil 6 x 7 = " << multiply(6, 7) << "\n";
  return 0;
}

### code snipet 4
Menggunakan parameter bool bersama parameter lain untuk mengubah perilaku keluaran fungsi.
#include <iostream>
#include <string>
using namespace std;

void greet(string name, bool formal) {
  if (formal) {
    cout << "Selamat datang, Bapak/Ibu " << name << ".\n";
  } else {
    cout << "Halo, " << name << "!\n";
  }
}

int main() {
  greet("Andi", true);
  greet("Budi", false);
  return 0;
}

### code snipet 5
Memanggil fungsi berparameter ganda menggunakan variabel yang sudah diinisialisasi sebelumnya.
#include <iostream>
#include <string>
using namespace std;

void showItem(string item, int qty) {
  cout << qty << "x " << item << "\n";
}

int main() {
  string product = "Keyboard";
  int total = 2;
  showItem(product, total);
  return 0;
}

## Security and Privacy
Penerusan banyak parameter pada contoh ini tidak memiliki dampak langsung terhadap keamanan atau privasi. Namun, jika parameter menampung data sensitif atau input pengguna, hindari menyalin objek besar berulang kali tanpa kebutuhan dan lakukan validasi batas nilai sebelum diproses.
Technical Summary
 * Parameter dipisahkan koma di dalam tanda kurung deklarasi fungsi.
 * Pemanggilan fungsi melakukan evaluasi argumen sebelum mengikatnya ke masing-masing parameter.
 * Pada pass-by-value, setiap parameter menerima salinan nilai argumennya sendiri.
## Specifications
 * Standar Bahasa: Kompatibel dengan semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> untuk tipe std::string).
## Compability
| Teknologi / Kompilator | Status Kompatibilitas | Keterangan |
|---|---|---|
| GCC (g++) | Kompatibel | Mendukung penuh multiple parameters |
| Clang | Kompatibel | Mendukung penuh multiple parameters |
| MSVC (Visual Studio) | Kompatibel | Mendukung penuh multiple parameters |
| Bahasa C | Kompatibel | Sintaks parameter ganda serupa (tanpa std::string) |
## Reference
 * W3Schools – C++ Function Parameters: https://www.w3schools.com/cpp/cpp_function_param.asp

