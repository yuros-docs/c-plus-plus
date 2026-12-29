---
date: 2026-12-28T06:35:00+07:00
title: "c++ data types - the auto keyword"
group: "c++"
sorts: 132
terms: "programing"
owner: ahmad baihaqi
description: "a guide to using the `auto` keyword in modern c++ (c++11 and later) for automatic data type deduction at compile time."
---

## General
Dalam bahasa pemrograman C++ modern (mulai standar **C++11**), kata kunci **`auto`** digunakan untuk meminta *compiler* menentukan (mendeduksi) tipe data sebuah variabel secara otomatis berdasarkan nilai inisialisasinya. Dengan `auto`, *programmer* tidak perlu menulis tipe data panjang atau berulang secara eksplisit, selama variabel tersebut langsung diberi nilai awal saat dideklarasikan.

Meskipun terlihat mirip dengan variabel dinamis pada Python atau JavaScript, `auto` di C++ **bukan** berarti tipe datanya bisa berubah-ubah saat program berjalan (*runtime*). Tipe datanya tetap statis dan dikunci oleh *compiler* pada saat kompilasi.

## Attribute
- **Compile-Time Type Deduction**: Tipe data ditentukan secara otomatis oleh *compiler* berdasarkan ekspresi inisialisasi.
- **Static Type Locking**: Setelah dideduksi, tipe variabel bersifat tetap (*statically typed*) dan tidak dapat diubah di tengah eksekusi.
- **Mandatory Initialization**: Variabel `auto` wajib diberi nilai awal pada saat deklarasi agar *compiler* dapat menebak tipenya.
- **Qualifier Compatibility**: Dapat dikombinasikan dengan penentu lain seperti `const auto` (konstanta dengan tipe otomatis), `auto&` (referensi), atau `const auto&`.
- **Readability & Ergonomics**: Sangat membantu mempersingkat penulisan tipe yang kompleks (seperti iterator kontainer atau ekspresi lambda), namun perlu dijaga agar tetap jelas bagi pembaca kode.

## Example

### code snipet 1
Mendeklarasikan variabel dengan `auto` untuk nilai bilangan bulat, desimal, karakter, dan boolean.
```cpp
#include <iostream>
using namespace std;

int main() {
  auto jumlahEksemplar = 12;     // int
  auto hargaSatuan = 47500.50;   // double
  auto kodeRak = 'D';            // char
  auto statusAktif = true;       // bool

  cout << "Eksemplar : " << jumlahEksemplar << "\n";
  cout << "Harga     : Rp" << hargaSatuan << "\n";
  cout << "Kode Rak  : " << kodeRak << "\n";
  cout << "Aktif     : " << statusAktif << "\n";
  return 0;
}
```

### code snipet 2
Menggunakan `const auto` untuk membuat konstanta yang tipe datanya dideduksi otomatis oleh *compiler*.
```cpp
#include <iostream>
using namespace std;

int main() {
  const auto PAJAK_PERSEN = 0.11;
  auto subtotal = 200000.0;
  auto total = subtotal + (subtotal * PAJAK_PERSEN);

  cout << "Total setelah pajak: Rp" << total << "\n";
  return 0;
}
```

### code snipet 3
Menggunakan `auto` untuk menampung hasil ekspresi aritmatika campuran tanpa menebak tipe akhirnya secara manual.
```cpp
#include <iostream>
using namespace std;

int main() {
  int jumlahData = 4;
  double totalSkor = 354.0;
  auto rataRata = totalSkor / jumlahData; // double

  cout << "Rata-rata skor: " << rataRata << "\n";
  return 0;
}
```

### code snipet 4
Menggunakan `auto` bersama *string literal* berakhiran `s` (C++14+) untuk menghasilkan `std::string` secara langsung.
```cpp
#include <iostream>
#include <string>
using namespace std;
using namespace std::string_literals;

int main() {
  auto judul = "Katalog Koleksi"s;
  cout << judul << " (panjang: " << judul.length() << ")\n";
  return 0;
}
```

### code snipet 5
Menggunakan `auto` pada *range-based for loop* untuk membaca elemen *array* secara ringkas.
```cpp
#include <iostream>
using namespace std;

int main() {
  int nomorRak[4] = {101, 102, 103, 104};

  for (auto rak : nomorRak) {
    cout << "Rak nomor: " << rak << "\n";
  }
  return 0;
}
```

## Security and Privacy
- **Unintended Narrowing or Type Mismatch**: Deduksi otomatis bisa menghasilkan tipe yang tidak diharapkan (misalnya `auto x = 5;` menjadi `int`, bukan `long long`, sehingga berisiko *overflow* jika dikalikan dengan angka besar).
- **Literal Ambiguity**: Literal teks `"teks"` tanpa sufiks `s` dideduksi sebagai `const char*` (pointer), bukan `std::string`, sehingga membandingkannya dengan `==` dapat menguji alamat memori alih-alih isi teks.
- **Code Review Clarity**: Hindari penggunaan `auto` berlebihan pada *API* publik atau nilai kritis keamanan apabila tipe eksplisit membuat niat dan batas rentang data lebih mudah diaudit.

## Technical Summary
- **Template Argument Deduction Rules**: Mekanisme `auto` mengikuti aturan deduksi tipe *template* C++ (dengan sedikit pengecualian pada *braced initializer list*).
- **Zero Runtime Overhead**: Deduksi terjadi sepenuhnya saat kompilasi; hasil biner akhirnya identik dengan menulis tipe data secara eksplisit.
- **Trailing Return & Lambdas**: Selain variabel lokal, `auto` juga mendukung tipe kembalian fungsi (C++14+) dan parameter generik pada lambda.

## Spesifications
- **Language**: C++ (mulai C++11 hingga C++23).
- **Keyword**: `auto` (*type specifier* / *placeholder type*).
- **Initialization Requirement**: Wajib disertai ekspresi inisialisasi saat deklarasi.
- **Header Dependency**: Tidak memerlukan *header* khusus (`<string>` dan `string_literals` hanya jika memakai literal `std::string`).

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Tidak Didukung | Pada standar lama, `auto` memiliki arti berbeda (*automatic storage duration*) dan bukan deduksi tipe. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Deduksi tipe otomatis penuh, termasuk `auto` pada parameter fungsi/lambda di C++14/C++20. |
| **C (C89/C99/C11/C23)** | Terbatas / Berbeda | C23 menambahkan `auto` untuk deduksi tipe pada deklarasi objek dengan aturan yang lebih ketat daripada C++. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Memerlukan flag standar modern (misalnya `-std=c++11` atau lebih baru di GCC/Clang). |
| **Python / JavaScript** | Konsep Berbeda | Bahasa dinamis tidak mengunci tipe saat kompilasi; tipe dapat berubah saat *runtime*. |

## Reference
- W3Schools. (n.d.). *C++ the auto keyword*. https://www.w3schools.com/cpp/cpp_auto.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
