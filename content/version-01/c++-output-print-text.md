---
date: 2026-12-28T09:00:00+07:00
title: "C++ Output – Print Text"
group: "C++"
sorts: 14
terms: "programming"
owner: Bilqis Nurjasmine
description: "Panduan santai cara nampilin teks ke layar konsol di C++ pakai cout, operator <<, dan tanda kutip ganda."
---

## General
Kalau mau nampilin teks atau hasil tulisan ke layar konsol di C++, senjata utamanya adalah objek **`cout`** (dibaca: *see-out*) yang dipasangkan sama operator **`<<`**. Setiap teks yang mau dicetak wajib diapit tanda kutip ganda (`""`). Kalau lupa ngasih tanda kutip ganda, compiler bakal ngira teks itu nama variabel dan langsung ngeluarin pesan error.

Kamu bebas nulis perintah `cout` sebanyak apa pun di dalam program. Tapi ada satu hal yang perlu diingat: `cout` **nggak otomatis pindah baris** setelah mencetak teks. Jadi kalau kamu nulis dua `cout` berturut-turut tanpa pemisah, hasil tulisannya bakal tampil nempel menyambung dalam satu baris yang sama.

## Attribute
- **`cout` (*Character Output*):** Objek bawaan dari `<iostream>` buat ngirim dan nampilin teks ke layar konsol.
- **Operator `<<` (Insertion Operator):** Tanda panah masuk yang nyalurin data teks atau angka ke dalam `cout`.
- **Tanda Kutip Ganda (`""`):** Pembungkus wajib buat nilai teks (*string literal*) biar nggak dikira nama variabel.
- **Hasil Menyambung Satu Baris:** Sifat asli `cout` yang langsung nyambungin teks berikutnya di baris yang sama kalau nggak dikasih baris baru.

## Example
Ini beberapa contoh kode sederhana buat nyobain berbagai gaya cetak teks pakai `cout`:

### code snipet 1
```cpp
// Nyetak satu kalimat sederhana ke layar pakai cout dan <<
#include <iostream>
using namespace std;

int main() {
  cout << "Halo, Dunia Pemrograman!";
  return 0;
}
```

### code snipet 2
```cpp
// Dua perintah cout berurutan (hasilnya tampil menyambung dalam satu baris)
#include <iostream>
using namespace std;

int main() {
  cout << "Nama: Bilqis Nurjasmine.";
  cout << "Jurusan: Rekayasa Perangkat Lunak.";
  return 0;
}
```

### code snipet 3
```cpp
// Kasih spasi di ujung kalimat pertama biar nggak nempel sama kalimat kedua
#include <iostream>
using namespace std;

int main() {
  cout << "Selamat pagi, ";
  cout << "selamat belajar C++!";
  return 0;
}
```

### code snipet 4
```cpp
// Gabungin cetak teks dan angka sekaligus pakai operator << berantai
#include <iostream>
using namespace std;

int main() {
  cout << "Nomor materi ke-" << 14 << " telah selesai.";
  return 0;
}
```

### code snipet 5
```cpp
// Contoh error kalau nampilin teks tanpa tanda kutip ganda ("")
#include <iostream>
using namespace std;

int main() {
  // cout << Halo Dunia; // Error: teks tanpa kutip dianggap variabel tak dikenal
  cout << "Halo Dunia";
  return 0;
}
```

## Security and Privacy
Pas lagi nyetak info ke terminal pakai `cout`, pastikan jangan nampilin data sensitif kayak password, API key, atau token rahasia secara terbuka—apalagi kalau output konsolnya direkam ke dalam file log server. Selain itu, hindari nyetak teks mentah langsung dari input user luar tanpa dicek dulu biar tampilan terminal nggak berantakan.

## Technical Summary
Di balik layar, `std::cout` adalah objek aliran keluaran standar (*output stream*) yang nyambung langsung ke layar terminal sistem operasi (`stdout`). Setiap kali operator `<<` dijalankan, deretan karakter di dalam tanda kutip disalin ke *output buffer* lalu ditampilin ke layar konsol secara berurutan.

## Spesifications
- **Header yang Dibutuhkan:** `#include <iostream>`
- **Nama Lengkap Objek:** `std::cout` (turunan dari kelas `std::ostream`).
- **Tanda Kutip Teks:** Wajib pakai kutip ganda `"` buat kalimat/string (kutip tunggal `'` cuma buat satu huruf/karakter aja).

## Compability

| Komponen Output | Dukungan Standar C++ | Keterangan |
| :--- | :--- | :--- |
| `cout << "teks"` | Semua versi C++ (C++98 – C++23) | Jalan seragam di Command Prompt Windows, Linux Terminal, dan macOS. |
| Operator `<<` berantai | Semua versi C++ | Bisa nyetak gabungan `string`, angka bulat (`int`), desimal (`double`), dan karakter sekaligus. |

## Reference
- Refsnes Data. (2026). *C++ Output (Print Text)*. W3Schools. https://www.w3schools.com/cpp/cpp_output.asp
- cppreference.com. (2026). *std::cout, std::wcout - C++ Standard Library Reference*. https://en.cppreference.com/w/cpp/io/cout
