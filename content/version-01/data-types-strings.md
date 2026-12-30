---
date: 2026-12-28T06:31:00+07:00
title: "c++ data types - strings"
group: "c++"
sorts: 131
terms: "programing"
owner: ahmad baihaqi
description: "a guide to using the string data type in the C++ programming language for storing and processing text, utilizing the standard <string> library."
---

## General
Dalam bahasa pemrograman C++, tipe data **`string`** digunakan untuk menyimpan **sekumpulan karakter (teks)**, seperti kata, nama, atau kalimat. Berbeda dengan tipe data `char` yang hanya menyimpan satu karakter dengan tanda kutip tunggal, nilai `string` wajib diapit oleh **tanda kutip ganda** (`"Halo Dunia"`).

Secara teknis, `string` bukanlah tipe data primitif (*built-in*) murni di C++, melainkan sebuah kelas objek dari *standard library*. Oleh karena itu, kamu disarankan untuk selalu menyertakan *header* **`<string>`** agar dapat menggunakan tipe `string` beserta seluruh fungsi pendukungnya secara aman dan lengkap.

## Attribute
- **Required Header (`<string>`)**: Pustaka standar yang mendefinisikan kelas `std::string` dan berbagai fungsi manipulasi teksnya.
- **Double Quote Syntax**: Nilai literal `string` wajib menggunakan tanda kutip ganda (`"..."`).
- **Dynamic Size**: Ukuran memori `string` bersifat dinamis dan dapat bertambah atau berkurang secara otomatis menyesuaikan panjang teks yang disimpan.
- **Concatenation (`+`)**: Dua buah `string` dapat digabungkan menjadi satu teks panjang menggunakan operator `+` atau fungsi `.append()`.
- **String Length**: Panjang jumlah karakter dalam sebuah `string` dapat diketahui menggunakan fungsi `.length()` atau `.size()`.

## Example

### code snipet 1
Mendeklarasikan dan menampilkan data identitas buku menggunakan beberapa variabel `string`.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string judul = "Pengantar Ilmu Perpustakaan";
  string penulis = "Siti Rahma";

  cout << "Judul   : " << judul << "\n";
  cout << "Penulis : " << penulis << "\n";
  return 0;
}
```

### code snipet 2
Menggabungkan dua variabel `string` (concatenation) untuk membentuk nama lengkap dengan spasi di antaranya.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string namaDepan = "Ahmad";
  string namaBelakang = "Baihaqi";
  string namaLengkap = namaDepan + " " + namaBelakang;

  cout << "Nama lengkap: " << namaLengkap << "\n";
  return 0;
}
```

### code snipet 3
Menghitung jumlah karakter (panjang teks) pada sebuah kalimat menggunakan fungsi `.length()`.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string kataSandi = "BelajarCpp2026";
  cout << "Teks           : " << kataSandi << "\n";
  cout << "Panjang teks   : " << kataSandi.length() << " karakter\n";
  return 0;
}
```

### code snipet 4
Mengakses dan mengubah satu karakter tertentu di dalam sebuah `string` menggunakan indeks (*array-style indexing*).
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string kode = "B001";
  cout << "Kode awal    : " << kode << "\n";

  kode[0] = 'A'; // Mengubah huruf pertama menjadi 'A'
  cout << "Kode diubah  : " << kode << "\n";
  return 0;
}
```

### code snipet 5
Menggabungkan teks ke bagian akhir sebuah `string` menggunakan fungsi `.append()`.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string pesan = "Selamat datang di ";
  string lokasi = "Perpustakaan Kampus";

  pesan.append(lokasi);
  cout << pesan << "\n";
  return 0;
}
```

## Security and Privacy
- **Buffer Overflow Protection**: Dibandingkan dengan *C-style string* (`char teks[]`), `std::string` jauh lebih aman karena secara otomatis mengelola alokasi memori dan mencegah kerentanan *buffer overflow*.
- **No Sensitive Plaintext Storage**: Hindari menyimpan data rahasia (seperti kata sandi atau token akses) secara permanen di dalam `string` kode sumber (*hardcoded*). Jika harus memproses kata sandi di memori, bersihkan isinya setelah selesai digunakan.
- **Bounds Checking**: Mengakses indeks di luar panjang `string` menggunakan `[]` dapat memicu *undefined behavior*. Gunakan fungsi `.at(indeks)` apabila membutuhkan pengecekan batas (*bounds checking*) yang aman.

## Technical Summary
- **Class Object (`std::string`)**: `string` merupakan alias dari `std::basic_string<char>` yang menyimpan urutan karakter secara berurutan di memori (*contiguous memory*).
- **Mutable in C++**: Berbeda dengan Python atau Java di mana *string* bersifat *immutable* (tidak dapat diubah isinya), objek `std::string` di C++ bersifat *mutable* sehingga setiap karakter di dalamnya dapat langsung dimodifikasi.
- **Null Terminator Compatibility**: Meskipun `std::string` melacak panjangnya sendiri, ia tetap mendukung konversi ke *C-string* (berakhir dengan `\0`) melalui metode `.c_str()`.

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Type Name**: `std::string` (termasuk dalam *namespace* `std`).
- **Required Header**: `#include <string>`.
- **Common Methods**: `.length()`, `.size()`, `.append()`, `.at()`, `.substr()`, `.empty()`.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Mendukung kelas `std::string` dan seluruh operasi dasar. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Dilengkapi fitur modern seperti `std::string_view` (C++17) serta `.starts_with()`/`.ends_with()` (C++20). |
| **C (C89/C99/C11/C23)** | Tidak Didukung Langsung | Bahasa C menggunakan *array* karakter (`char[]`) yang diakhiri *null terminator* (`\0`) dan fungsi dari `<string.h>`. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama C++ mendukung `std::string` secara penuh. |
| **Python (`str`) / Java (`String`)** | Konsep Berbeda | Di Python dan Java, *string* bersifat *immutable*; di C++, `std::string` dapat langsung dimodifikasi (*mutable*). |

## Reference
- W3Schools. (n.d.). *C++ strings*. https://www.w3schools.com/cpp/cpp_data_types_string.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
