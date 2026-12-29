---
date: 2026-12-28T06:20:00+07:00
title: "c++ data types - booleans"
group: "c++"
sorts: 129
terms: "programing"
owner: ahmad baihaqi
description:  "a guide to using the boolean (bool) data type in the C++ programming language for storing logical values true or false."
---

## General
Dalam bahasa pemrograman C++, tipe data **boolean** digunakan untuk merepresentasikan dua kondisi logika yang saling berlawanan, yaitu **benar (`true`)** atau **salah (`false`)**. Tipe data ini dideklarasikan menggunakan kata kunci **`bool`**.

Secara bawaan, ketika nilai boolean ditampilkan ke layar menggunakan `cout`, C++ tidak mencetak teks `true` atau `false`, melainkan mencetak angka **`1`** untuk `true` dan **`0`** untuk `false`. Tipe data boolean sangat penting dalam pemrograman karena menjadi dasar dari pengambilan keputusan (percabangan `if-else`) dan pengendalian perulangan (`while`).

## Attribute
- **Keyword (`bool`)**: Tipe data bawaan (*built-in*) yang khusus menyimpan nilai kebenaran logika.
- **Binary Values**: Hanya memiliki dua nilai yang valid, yaitu `true` (bernilai numerik `1`) dan `false` (bernilai numerik `0`).
- **Memory Size**: Umumnya berukuran **1 byte** (8 bit) meskipun secara logika hanya membutuhkan 1 bit, karena 1 byte adalah unit terkecil yang dapat dialamati di memori komputer.
- **Implicit Conversion**: Nilai numerik non-nol akan dikonversi menjadi `true` (`1`), sedangkan nilai `0` akan dikonversi menjadi `false` (`0`).
- **Text Output (`boolalpha`)**: Untuk menampilkan tulisan `true` atau `false` (bukan `1` atau `0`), dapat digunakan manipulator `boolalpha` dari *standard library*.

## Example

### code snipet 1
Deklarasi dasar variabel `bool` untuk menyimpan status ketersediaan buku dan status keanggotaan perpustakaan.
```cpp
#include <iostream>
using namespace std;

int main() {
  bool bukuTersedia = true;
  bool anggotaAktif = false;

  cout << "Buku tersedia (1=Ya, 0=Tidak) : " << bukuTersedia << "\n";
  cout << "Anggota aktif (1=Ya, 0=Tidak) : " << anggotaAktif << "\n";
  return 0;
}
```

### code snipet 2
Menggunakan manipulator `boolalpha` agar keluaran `cout` tampil sebagai teks `true` atau `false`, bukan angka `1` atau `0`.
```cpp
#include <iostream>
using namespace std;

int main() {
  bool lampuMenyala = true;
  bool pintuTerkunci = false;

  cout << boolalpha;
  cout << "Lampu menyala  : " << lampuMenyala << "\n";
  cout << "Pintu terkunci : " << pintuTerkunci << "\n";
  return 0;
}
```

### code snipet 3
Menyimpan hasil perbandingan (*boolean expression*) untuk mengecek apakah nilai ujian memenuhi batas kelulusan.
```cpp
#include <iostream>
using namespace std;

int main() {
  int nilaiAkhir = 84;
  int batasLulus = 75;
  bool lulus = (nilaiAkhir >= batasLulus);

  cout << boolalpha;
  cout << "Status kelulusan: " << lulus << "\n";
  return 0;
}
```

### code snipet 4
Menggunakan variabel `bool` sebagai *flag* untuk menentukan apakah pengunjung museum berhak mendapatkan tarif pelajar.
```cpp
#include <iostream>
using namespace std;

int main() {
  bool punyaKartuPelajar = true;
  int hargaTiket = 15000;

  if (punyaKartuPelajar) {
    hargaTiket = 5000;
  }

  cout << "Tarif tiket museum: Rp" << hargaTiket << "\n";
  return 0;
}
```

### code snipet 5
Menerapkan operator negasi logika (`!`) untuk membalik nilai boolean saat mengubah status mode gelap (*dark mode*).
```cpp
#include <iostream>
using namespace std;

int main() {
  bool darkMode = false;

  cout << boolalpha;
  cout << "Dark mode awal    : " << darkMode << "\n";
  darkMode = !darkMode;
  cout << "Dark mode setelah : " << darkMode << "\n";
  return 0;
}
```

## Security and Privacy
- **Fail-Safe Defaults**: Saat menggunakan variabel `bool` untuk hak akses atau autentikasi (misalnya `isAdmin` atau `isAuthenticated`), selalu inisialisasi dengan nilai awal **`false`** agar sistem tidak secara tidak sengaja memberikan akses jika terjadi kesalahan logika.
- **Avoid Uninitialized Booleans**: Membaca variabel `bool` yang belum diberi nilai awal dapat menghasilkan perilaku tak terduga (*undefined behavior*), karena nilai bit acak di memori bisa terbaca sebagai `true`.
- **Explicit Checks**: Pastikan ekspresi logika yang menghasilkan nilai boolean ditulis dengan jelas untuk mencegah celah logika (*logic flaw*) pada alur verifikasi pengguna.

## Technical Summary
- **Internal Storage**: Meskipun hanya merepresentasikan `0` atau `1`, `sizeof(bool)` pada hampir seluruh arsitektur modern bernilai `1` byte.
- **Integral Promotion**: Dalam operasi aritmatika atau perbandingan, `true` dipromosikan menjadi `1` dan `false` dipromosikan menjadi `0`.
- **Stream Manipulators**: Manipulator `std::boolalpha` mengaktifkan pencetakan teks `true`/`false` pada `cout`, sedangkan `std::noboolalpha` mengembalikannya ke format angka `1`/`0`.

## Spesifications
- **Language**: C++ (didukung sejak standar C++98 hingga C++23).
- **Keyword**: `bool`, `true`, `false` (seluruhnya adalah *reserved keywords* dalam C++).
- **Size**: Umumnya 1 byte (8 bit).
- **Required Header**: Tidak memerlukan *header* khusus untuk tipe `bool` maupun manipulator `boolalpha` (cukup `<iostream>` untuk I/O).

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Mendukung `bool`, `true`, `false`, dan `std::boolalpha`. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh dengan seluruh fitur standar modern. |
| **C (C89/C99/C11/C23)** | Didukung Sebagian | C99–C17 membutuhkan `<stdbool.h>` untuk `bool`; sejak C23 menjadi *keyword* bawaan. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama C++ mendukung tipe `bool` secara seragam. |
| **Python (`bool`) / Java (`boolean`)** | Konsep Serupa | Python menggunakan `True`/`False` (huruf kapital), sedangkan Java menggunakan `boolean` yang ketat (tidak dapat dikonversi langsung ke angka). |

## Reference
- W3Schools. (n.d.). *C++ boolean data types*. https://www.w3schools.com/cpp/cpp_data_types_bool.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
