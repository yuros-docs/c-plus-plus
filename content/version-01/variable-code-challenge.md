---
date: 2026-12-28T20:14:00+07:00
title: "c++ variables - code challenge"
group: "c++"
sorts: 124
terms: "programing"
owner: ahmad baihaqi
description: "C++ programming exercises and challenges to test your understanding of variable declarations, value concatenation, the use of constants, and data output."
---

## General
Halaman *Code Challenge* pada materi **C++ Variables** bertujuan untuk menguji pemahaman praktis mengenai cara kerja variabel dalam bahasa pemrograman C++. Melalui serangkaian tantangan kode singkat, pelajar diajak untuk menerapkan konsep deklarasi variabel, pemilihan tipe data yang tepat, penggunaan operator aritmatika sederhana, pengubahan nilai variabel (*re-assignment*), serta penerapan kata kunci `const` agar tidak terjadi kesalahan kompilasi maupun logika.

Mengerjakan tantangan kode secara langsung membantu memperkuat intuisi pemrograman sebelum melangkah ke topik yang lebih kompleks seperti *user input*, percabangan, dan perulangan.

## Attribute
- **Variable Declaration & Initialization**: Kemampuan mendefinisikan variabel beserta nilai awalnya dengan sintaks yang benar (`tipeData namaVariabel = nilai;`).
- **Arithmetic Combination**: Menggabungkan dua atau lebih variabel numerik dalam satu ekspresi untuk menghasilkan nilai baru.
- **Value Modification (Re-assignment)**: Mengubah isi variabel biasa selama eksekusi program dan memastikan perubahan tersebut tercermin pada keluaran (`cout`).
- **Constant Protection**: Membedakan nilai yang boleh berubah dengan nilai tetap (`const`) agar terhindar dari *compilation error*.
- **Output Formatting**: Menyusun keluaran `cout` secara rapi dengan teks deskriptif dan baris baru (`\n`).

## Example

### code snipet 1
Tantangan menghitung total jam belajar dari dua hari berbeda menggunakan variabel `int`.
```cpp
#include <iostream>
using namespace std;

int main() {
  int jamSenin = 2;
  int jamSelasa = 3;
  int totalJam = jamSenin + jamSelasa;

  cout << "Total jam belajar: " << totalJam << " jam\n";
  return 0;
}
```

### code snipet 2
Tantangan menukar (*swap*) nilai dua buah variabel menggunakan satu variabel sementara (*temporary variable*).
```cpp
#include <iostream>
using namespace std;

int main() {
  int a = 10;
  int b = 25;
  int temp = a;

  a = b;
  b = temp;

  cout << "Nilai a sekarang: " << a << "\n";
  cout << "Nilai b sekarang: " << b << "\n";
  return 0;
}
```

### code snipet 3
Tantangan menggabungkan variabel `string` untuk membuat kalimat profil singkat.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string nama = "Ubay";
  string jurusan = "Ilmu Perpustakaan";
  int semester = 3;

  cout << "Halo, saya " << nama << " dari jurusan " << jurusan << ", semester " << semester << ".\n";
  return 0;
}
```

### code snipet 4
Tantangan memperbarui nilai stok barang setelah terjadi penjualan di gudang.
```cpp
#include <iostream>
using namespace std;

int main() {
  int stokAwal = 50;
  int terjual = 18;
  stokAwal = stokAwal - terjual;

  cout << "Sisa stok barang: " << stokAwal << " unit\n";
  return 0;
}
```

### code snipet 5
Tantangan menghitung keliling persegi panjang menggunakan konstanta pengali dan variabel sisi.
```cpp
#include <iostream>
using namespace std;

int main() {
  const int PENGALI = 2;
  int panjang = 12;
  int lebar = 8;
  int keliling = PENGALI * (panjang + lebar);

  cout << "Keliling persegi panjang: " << keliling << " cm\n";
  return 0;
}
```

## Security and Privacy
- **Input & Value Validation Awareness**: Meskipun tantangan dasar menggunakan nilai *hardcoded*, membiasakan diri memastikan tipe data sesuai rentang nilai membantu mencegah *integer overflow* atau *underflow* di program yang lebih besar.
- **No Sensitive Data in Practice Code**: Hindari menuliskan data pribadi asli (seperti nomor telepon, alamat rumah, atau kata sandi) pada latihan maupun *code challenge* yang dibagikan secara publik.
- **Avoiding Uninitialized Reads**: Selalu berikan nilai awal pada variabel di dalam tantangan agar program tidak membaca memori acak (*undefined behavior*).

## Technical Summary
- **Compilation Check**: Setiap tantangan kode harus lolos proses kompilasi tanpa *syntax error* (seperti titik koma `;` yang hilang atau kesalahan penulisan huruf besar-kecil pada nama variabel).
- **Expression Evaluation**: Pada C++, operasi aritmatika di sisi kanan tanda `=` selalu dievaluasi terlebih dahulu sebelum hasilnya disimpan ke variabel di sisi kiri.
- **Scope Limitation**: Seluruh variabel dalam tantangan di atas dideklarasikan di dalam fungsi `main()`, sehingga bersifat lokal dan hanya hidup selama fungsi `main()` dieksekusi.

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Core Concepts**: Deklarasi variabel, *assignment*, *swapping*, operator aritmatika dasar (`+`, `-`, `*`), dan `const`.
- **Standard Headers**: `<iostream>` untuk `std::cout` dan `<string>` untuk penggunaan objek `std::string`.
- **Execution Environment**: Dapat dijalankan di *compiler* lokal (GCC/Clang/MSVC) maupun *online compiler*.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Seluruh sintaks tantangan dasar variabel kompatibel. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh dan mendukung fungsi modern seperti `std::swap()`. |
| **C (C89/C99/C11/C23)** | Didukung Sebagian | Logika *swap* dan aritmatika sama, tetapi tidak mendukung `std::string` dan `std::cout`. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Menghasilkan keluaran identik di seluruh *compiler* utama. |
| **Python / JavaScript / Java** | Konsep Serupa | Logika penyelesaian tantangan variabel berlaku universal lintas bahasa pemrograman. |

## Reference
- W3Schools. (n.d.). *C++ variables code challenge*. https://www.w3schools.com/cpp/cpp_challenges_variables.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
