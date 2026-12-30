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


Dalam bahasa pemrograman C++, kita dapat menambahkan sebanyak mungkin parameter ke dalam sebuah fungsi sesuai dengan kebutuhan program.

Parameter merupakan variabel yang digunakan di dalam fungsi untuk menerima informasi atau nilai yang dikirimkan ketika fungsi tersebut dipanggil.

Jika sebuah fungsi membutuhkan lebih dari satu informasi, kita dapat menggunakan beberapa parameter sekaligus. Setiap parameter dituliskan setelah nama fungsi, di dalam tanda kurung `()`, dan dipisahkan menggunakan tanda koma (`,`).

Sebagai contoh, sebuah fungsi dapat menerima dua parameter, yaitu nama (`string`) dan umur (`int`). Kedua parameter tersebut memungkinkan fungsi untuk menerima informasi nama dan umur seseorang, kemudian menampilkan informasi tersebut.

Contoh penulisan sintaks:

```cpp
void functionName(parameter1, parameter2, parameter3) {
    // kode yang akan dijalankan
}
```

Keterangan:

* `void` merupakan tipe pengembalian yang menunjukkan bahwa fungsi tidak mengembalikan nilai.

* `functionName` merupakan nama fungsi yang dibuat.

* `parameter1`, `parameter2`, dan `parameter3` merupakan parameter yang digunakan untuk menerima nilai.

* Tanda koma (`,`) digunakan untuk memisahkan setiap parameter.

* Bagian di dalam kurung kurawal `{}` merupakan isi atau badan fungsi yang berisi instruksi program.

### Contoh penggunaan beberapa parameter

Berikut merupakan contoh fungsi yang memiliki dua parameter, yaitu `fname` bertipe data `string` dan `age` bertipe data `int`.

```cpp
void myFunction(string fname, int age) {
    cout << fname << " Refsnes. " << age
         << " years old. \n";
}

int main() {
    myFunction("Liam", 3);
    myFunction("Jenny", 14);
    myFunction("Anja", 30);
    return 0;
}
```

Hasil keluaran (Output):

```text
Liam Refsnes. 3 years old.
Jenny Refsnes. 14 years old.
Anja Refsnes. 30 years old.
```

Penjelasan:

Pada contoh tersebut, fungsi `myFunction()` memiliki dua parameter:

* `fname`, digunakan untuk menerima nama seseorang dengan tipe data `string`.

* `age`, digunakan untuk menerima umur seseorang dengan tipe data `int`.

Ketika fungsi dipanggil, program mengirimkan dua nilai sebagai argumen. Misalnya, pemanggilan `myFunction("Liam", 3)` mengirimkan nilai `"Liam"` ke parameter `fname` dan nilai `3` ke parameter `age`.

Fungsi tersebut kemudian menampilkan nama dan umur sesuai dengan nilai yang diterima.

### Ketentuan dalam penggunaan beberapa parameter

Ketika menggunakan beberapa parameter, terdapat dua hal penting yang harus diperhatikan:

* Jumlah argumen harus sesuai. Jumlah argumen yang diberikan ketika memanggil fungsi harus sama dengan jumlah parameter yang telah ditentukan dalam deklarasi fungsi.

* Urutan argumen harus sesuai. Argumen harus diberikan dalam urutan yang sama dengan parameter pada fungsi.

Apabila jumlah atau urutan argumen tidak sesuai, program dapat menghasilkan kesalahan atau memberikan hasil yang tidak sesuai dengan tujuan program.

Multiple Parameters

## Attribute
Bagian ini berisi atribut atau karakteristik yang berkaitan dengan penggunaan beberapa parameter dalam fungsi C++.

| Atribut           | Keterangan                                                                         |
| ----------------- | ---------------------------------------------------------------------------------- |
| Jumlah Parameter  | Fungsi dapat memiliki lebih dari satu parameter sesuai kebutuhan.                  |
| Pemisah Parameter | Setiap parameter dipisahkan menggunakan tanda koma (,).                            |
| Tipe Data         | Setiap parameter dapat menggunakan tipe data yang sesuai, misalnya string dan int. |
| Posisi Parameter  | Parameter dituliskan di dalam tanda kurung setelah nama fungsi.                    |
| Argumen           | Nilai yang dikirimkan ketika fungsi dipanggil.                                     |
| Kesesuaian Jumlah | Jumlah argumen harus sama dengan jumlah parameter.                                 |
| Urutan Argumen    | Argumen harus diberikan sesuai urutan parameter.                                   |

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
Penggunaan beberapa parameter dalam fungsi C++ pada dasarnya tidak menimbulkan risiko keamanan dan privasi secara langsung. Namun, terdapat beberapa hal yang perlu diperhatikan dalam penerapannya:

* Validasi data: Nilai yang diterima melalui parameter perlu diperiksa agar sesuai dengan kebutuhan program.

* Ketepatan tipe data: Penggunaan tipe data yang tidak sesuai dapat menyebabkan kesalahan dalam pemrosesan informasi.

* Keamanan informasi: Apabila parameter digunakan untuk menerima informasi pribadi, program harus menghindari penampilan atau penyebaran data tanpa izin.

* Pencegahan kesalahan input: Program sebaiknya memastikan nilai yang diterima tidak menyebabkan kesalahan dalam proses pengolahan data.

## Technical Summary
Penggunaan beberapa parameter memungkinkan fungsi C++ menerima lebih dari satu nilai dalam satu kali pemanggilan.

Ringkasan teknis:

* Parameter ditentukan di dalam tanda kurung setelah nama fungsi.

* Setiap parameter memiliki nama dan tipe data.

* Parameter dipisahkan menggunakan tanda koma.

* Argumen dikirimkan ketika fungsi dipanggil.

* Jumlah dan urutan argumen harus sesuai dengan parameter yang telah ditentukan.

* Fungsi dapat digunakan berulang kali dengan argumen yang berbeda.

## Specifications
Bagian ini tidak memiliki spesifikasi teknis khusus yang ditetapkan secara terpisah dalam halaman W3Schools. Ketentuan penggunaan beberapa parameter mengikuti aturan sintaks dan pemanggilan fungsi dalam bahasa C++.

## Compability
Penggunaan beberapa parameter dalam fungsi C++ dapat dikombinasikan dengan berbagai fitur pemrograman lainnya, antara lain:

| Teknologi/Fitur | Kompatibilitas                                                                         |
| --------------- | -------------------------------------------------------------------------------------- |
| Tipe Data C++   | Parameter dapat menggunakan tipe data seperti int, float, double, dan string.          |
| Fungsi C++      | Beberapa parameter dapat digunakan dalam fungsi yang dibuat sendiri.                   |
| Percabangan     | Parameter dapat digunakan sebagai dasar pengambilan keputusan menggunakan if dan else. |
| Perulangan      | Parameter dapat digunakan dalam fungsi yang memiliki proses perulangan.                |
| Array           | Fungsi dapat menerima parameter berupa array.                                          |
| Object          | Fungsi dapat menerima objek sebagai parameter sesuai tipe kelasnya.                    |

Kompatibilitas tersebut merupakan penerapan konsep fungsi dalam bahasa C++ dan bukan daftar kompatibilitas khusus yang dicantumkan pada halaman sumber.
## Reference
 * W3Schools. (n.d.). C++ functions – Multiple parameters. https://www.w3schools.com/cpp/cpp_function_multiple.asp
 * W3Schools. (n.d.). C++ function parameters. https://www.w3schools.com/cpp/cpp_function_param.asp
