---
date: 2026-12-28t18:45:00+07:00
title: "c++ Variables - Constants"
group: "c++"
sorts: 123
terms: "programing"
owner: ahmad baihaqi
description: "a guide to using the `const` keyword in C++ to create read-only variables (variables whose values ​​cannot be changed)"
---

## General
Dalam bahasa pemrograman C++, ketika kamu tidak ingin orang lain (atau dirimu sendiri) mengubah nilai dari sebuah variabel yang sudah ada, kamu dapat menggunakan kata kunci **`const`**. Kata kunci ini akan mendeklarasikan variabel sebagai sebuah *constant* (konstanta), yang berarti nilai variabel tersebut menjadi **unchangeable** (tidak dapat diubah) dan **read-only** (hanya dapat dibaca).

Penggunaan konstanta sangat dianjurkan untuk menyimpan nilai-nilai tetap yang tidak seharusnya berubah selama program berjalan, seperti jumlah menit dalam satu jam, nilai π (Pi), atau tarif tetap.

## Attribute
- **Keyword (`const`)**: Penentu tipe (*type qualifier*) yang diletakkan sebelum tipe data variabel.
- **Immutability**: Nilai yang disimpan tidak dapat dimodifikasi atau ditugaskan ulang (*re-assigned*) setelah inisialisasi.
- **Mandatory Initialization**: Variabel `const` **wajib** langsung diberikan nilai saat pertama kali dideklarasikan. Mendeklarasikan `const` tanpa nilai awal akan menyebabkan *compilation error*.
- **Read-Only Access**: Program hanya diizinkan untuk membaca nilai dari variabel tersebut.
- **Naming Convention**: Meskipun tidak wajib secara sintaks, banyak *programmer* menggunakan huruf kapital seluruhnya (misal: `MY_NUM`) untuk membedakan konstanta dari variabel biasa.

## Example

### code snipet 1
Konstanta untuk menyimpan tarif denda keterlambatan peminjaman buku per hari.
```cpp
#include <iostream>
using namespace std;

int main() {
  const int DENDA_PER_HARI = 2000;
  int hariTelat = 4;
  int totalDenda = DENDA_PER_HARI * hariTelat;

  cout << "Total denda keterlambatan: Rp" << totalDenda << "\n";
  return 0;
}
```

### code snipet 2
Konstanta `double` untuk menghitung harga akhir setelah dikenakan PPN (Pajak Pertambahan Nilai) sebesar 11%.
```cpp
#include <iostream>
using namespace std;

int main() {
  const double TARIF_PPN = 0.11;
  double hargaBarang = 150000;
  double hargaAkhir = hargaBarang + (hargaBarang * TARIF_PPN);

  cout << "Harga setelah PPN: Rp" << hargaAkhir << "\n";
  return 0;
}
```

### code snipet 3
Konstanta `char` untuk menyimpan batas kategori huruf atau kode grade tetap.
```cpp
#include <iostream>
using namespace std;

int main() {
  const char GRADE_LULUS = 'C';
  cout << "Batas minimum kelulusan adalah grade: " << GRADE_LULUS << "\n";
  return 0;
}
```

### code snipet 4
Konstanta `bool` sebagai pengaturan *flag* mode pemeliharaan (*maintenance mode*) pada sistem.
```cpp
#include <iostream>
using namespace std;

int main() {
  const bool MAINTENANCE_MODE = false;

  if (MAINTENANCE_MODE) {
    cout << "Sistem sedang dalam perbaikan.\n";
  } else {
    cout << "Sistem berjalan normal.\n";
  }
  return 0;
}
```

### code snipet 5
Konstanta untuk membatasi ukuran maksimum *array* daftar nilai atau indeks data.
```cpp
#include <iostream>
using namespace std;

int main() {
  const int MAX_ITEM = 5;
  int skor[MAX_ITEM] = {80, 85, 90, 75, 95};

  cout << "Skor pertama: " << skor[0] << "\n";
  cout << "Skor terakhir: " << skor[MAX_ITEM - 1] << "\n";
  return 0;
}
```

## Security and Privacy
- **Preventing Accidental Modification**: Menggunakan `const` membantu mencegah bug keamanan atau logika yang disebabkan oleh perubahan data kritis secara tidak sengaja oleh bagian kode lain.
- **Data Integrity**: Menjamin integritas nilai konfigurasi, batas maksimum *buffer*, atau kunci referensi agar tetap konsisten selama program dieksekusi (*runtime*).
- **Hardcoded Secrets Warning**: Meskipun `const` bersifat *read-only*, **jangan** pernah menyimpan informasi sensitif seperti kata sandi (*password*), *API key*, atau token autentikasi secara langsung di dalam konstanta kode sumber (*hardcoded*), karena nilainya tetap dapat dibaca melalui proses *reverse engineering* atau inspeksi berkas biner.

## Technical Summary
- **Compile-Time Enforcement**: Aturan `const` ditegakkan oleh *compiler* C++. Setiap upaya untuk menulis ulang nilai variabel berlabel `const` akan menghentikan proses kompilasi.
- **Memory Placement**: Pada banyak *compiler* modern, konstanta global atau *compile-time* dapat ditempatkan di segmen memori *read-only* (`.rodata`), yang juga memungkinkan optimasi ukuran memori dan kecepatan akses.
- **Qualifier Syntax**: Kata kunci `const` umumnya ditulis di sebelah kiri tipe data (`const int x = 5;`), namun dalam aturan C++ juga valid ditulis di sebelah kanan tipe data dasar (`int const x = 5;`).

## Spesifications
- **Language**: C++ (didukung sejak standar awal C++98 hingga C++23).
- **Keyword**: `const` (Reserved Keyword dalam C++).
- **Supported Data Types**: Seluruh tipe data primitif (`int`, `float`, `double`, `char`, `bool`), tipe data turunan (*array*, *pointer*), serta objek kelas seperti `std::string`.
- **Initialization Requirement**: Wajib diinisialisasi pada baris deklarasi (*declaration statement*).
- **Header Dependency**: Tidak memerlukan *header* khusus karena `const` merupakan bagian inti dari sintaks bahasa C++.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Mendukung deklarasi dasar `const` untuk variabel lokal dan global. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Mendukung `const` serta dilengkapi `constexpr` untuk optimasi *compile-time* yang lebih ketat. |
| **C (C89/C99/C11/C23)** | Didukung | Konsep `const` juga tersedia di C, namun dengan perbedaan kecil pada *linkage* dan aturan *array*. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama C++ mendukung standar `const` secara penuh. |
| **Java (`final`) / JavaScript (`const`)** | Konsep Serupa | Bahasa lain memiliki fungsi serupa dengan kata kunci berbeda atau perilaku *scoping* yang sedikit berbeda. |

## Reference
- W3Schools. (n.d.). *C++ constants*. https://www.w3schools.com/cpp/cpp_variables_constants.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html

```
