---
date: 2026-12-28T05:48:00+07:00
title: "c++ user input"
group: "c++"
sorts: 125
terms: "programing"
owner: ahmad baihaqi
description: "a guide to receiving user input in the C++ programming language using the `cin` object, along with the extraction operator (>>) and `getline()`."
---

## General
Dalam bahasa pemrograman C++, objek **`cout`** digunakan untuk menampilkan keluaran (*output*) ke layar, sedangkan objek **`cin`** digunakan untuk menerima masukan (*input*) dari pengguna melalui *keyboard*. `cin` merupakan objek bawaan dari *standard library* yang membaca data dari aliran input standar (*standard input stream*) menggunakan **extraction operator (`>>`)**.

Dengan `cin`, program tidak lagi terpaku pada nilai *hardcoded*, melainkan dapat berinteraksi secara dinamis dengan pengguna untuk memproses angka, karakter, maupun teks sesuai kebutuhan aplikasi.

## Attribute
- **Object (`cin`)**: Didefinisikan di dalam *header* `<iostream>` untuk membaca data dari *keyboard* (standar input).
- **Extraction Operator (`>>`)**: Operator yang mengarahkan data yang diketik pengguna ke dalam sebuah variabel.
- **Whitespace Delimiter**: Secara bawaan, `cin >>` akan berhenti membaca teks ketika menemukan spasi (*whitespace*), *tab*, atau *newline*.
- **Full-Line Reading (`getline()`)**: Untuk membaca satu baris teks penuh yang mengandung spasi (seperti nama lengkap atau judul buku), digunakan fungsi `getline(cin, variabel)`.
- **Chaining Input**: Memungkinkan pembacaan beberapa variabel sekaligus dalam satu baris kode (misal: `cin >> a >> b;`).

## Example

### code snipet 1
Menerima input usia dari pengguna dan menampilkan kembali estimasi tahun lahir secara sederhana.
```cpp
#include <iostream>
using namespace std;

int main() {
  int umur;
  const int TAHUN_SEKARANG = 2026;

  cout << "Masukkan umur kamu: ";
  cin >> umur;

  cout << "Perkiraan tahun lahir kamu: " << (TAHUN_SEKARANG - umur) << "\n";
  return 0;
}
```

### code snipet 2
Menghitung total biaya sewa ruangan berdasarkan input durasi jam dan tarif per jam.
```cpp
#include <iostream>
using namespace std;

int main() {
  int durasiJam;
  double tarifPerJam = 50000.0;

  cout << "Masukkan lama sewa (jam): ";
  cin >> durasiJam;

  double totalBiaya = durasiJam * tarifPerJam;
  cout << "Total biaya sewa: Rp" << totalBiaya << "\n";
  return 0;
}
```

### code snipet 3
Menerima input dua angka sekaligus dalam satu baris menggunakan *chaining* `cin >>` untuk menghitung luas segitiga.
```cpp
#include <iostream>
using namespace std;

int main() {
  double alas, tinggi;

  cout << "Masukkan alas dan tinggi segitiga (pisahkan dengan spasi): ";
  cin >> alas >> tinggi;

  double luas = 0.5 * alas * tinggi;
  cout << "Luas segitiga: " << luas << "\n";
  return 0;
}
```

### code snipet 4
Menerima input satu huruf (*character*) untuk kode pilihan menu atau kategori buku.
```cpp
#include <iostream>
using namespace std;

int main() {
  char kodeKategori;

  cout << "Masukkan kode kategori buku (A/B/C): ";
  cin >> kodeKategori;

  cout << "Kamu memilih kategori: " << kodeKategori << "\n";
  return 0;
}
```

### code snipet 5
Menggunakan `getline(cin, ...)` agar program dapat membaca input teks panjang yang mengandung spasi, seperti judul buku.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string judulBuku;

  cout << "Masukkan judul buku: ";
  getline(cin, judulBuku);

  cout << "Buku yang dicari: " << judulBuku << "\n";
  return 0;
}
```

## Security and Privacy
- **Input Validation**: Masukan dari pengguna tidak boleh langsung dipercaya. Jika program mengharapkan `int` tetapi pengguna memasukkan huruf, `cin` akan masuk ke status gagal (*fail state*) dan dapat memicu perilaku tak terduga.
- **Buffer & Length Awareness**: Menggunakan `std::string` dengan `getline()` lebih aman dibandingkan *C-style character array* (`char[]`) karena mengelola ukuran memori secara dinamis dan mencegah risiko *buffer overflow*.
- **Sensitive Input Masking**: `cin` menampilkan karakter yang diketik pengguna secara terbuka di terminal. Jangan gunakan `cin` biasa tanpa penanganan tambahan untuk meminta kata sandi atau informasi rahasia lainnya.

## Technical Summary
- **Stream Mechanism**: `std::cin` adalah objek dari kelas `std::istream` yang terhubung ke *file descriptor* standar `stdin`.
- **Automatic Type Parsing**: Operator `>>` secara otomatis mencoba mengonversi aliran karakter yang masuk ke dalam tipe data variabel tujuan (`int`, `double`, `char`, dll.).
- **Buffer Leftover (`\n`)**: Saat mencampur `cin >>` sebelum `getline()`, karakter *newline* (`\n`) yang tersisa di *input buffer* dapat membuat `getline()` langsung selesai membaca string kosong. Masalah ini biasanya diatasi dengan `cin.ignore()`.

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Primary Object**: `std::cin` (bagian dari *namespace* `std`).
- **Required Headers**: `<iostream>` untuk `cin` dan `cout`, serta `<string>` apabila menggunakan `std::string` dan `std::getline()`.
- **Operators**: Extraction operator (`>>`) untuk input terformat dan Insertion operator (`<<`) untuk output.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Mendukung `std::cin`, operator `>>`, dan `std::getline()`. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh dengan dukungan optimasi aliran I/O modern. |
| **C (C89/C99/C11/C23)** | Tidak Didukung Langsung | Bahasa C menggunakan `scanf()` atau `fgets()` dari `<stdio.h>`, bukan `cin`. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama C++ mendukung `std::cin` secara seragam. |
| **Python (`input()`) / Java (`Scanner`)** | Konsep Serupa | Memiliki fungsi bawaan untuk membaca input terminal dengan sintaks berbeda. |

## Reference
- W3Schools. (n.d.). *C++ user input*. https://www.w3schools.com/cpp/cpp_user_input.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
