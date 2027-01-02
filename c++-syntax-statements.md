---
date: 2026-12-28T09:00:00+07:00
title: "C++ Syntax – Statements"
group: "C++"
sorts: 12
terms: "programming"
owner: Bilqis Nurjasmine
description: "Penjelasan santai soal statements (perintah tunggal) di C++, urutan eksekusi dari atas ke bawah, dan kenapa tanda titik koma (;) itu wajib."
---

## General
Program komputer sebenarnya cuma kumpulan daftar perintah yang harus dikerjain satu per satu. Di C++, setiap satu baris perintah tunggal itu disebut **statement**. Umumnya, satu program C++ punya banyak statement yang dijalankan secara berurutan dari baris paling atas sampai baris paling bawah di dalam `main()`.

Aturan main paling krusial di sini: setiap statement di C++ **wajib ditutup pakai tanda titik koma (`;`)**. Tanda titik koma ini jadi penanda buat compiler kalau satu perintah udah selesai dan siap lanjut ke perintah berikutnya. Kalau sampai kelupaan satu titik koma aja, proses kompilasi bakal langsung berhenti dan muncul pesan error.

## Attribute
- **Statement:** Satu instruksi lengkap di dalam program (misalnya nampilin teks, bikin variabel, atau ngitung angka).
- **Titik Koma / Semicolon (`;`):** Tanda baca wajib di ujung setiap statement tunggal C++.
- **Eksekusi Berurutan:** Cara kerja standar program yang ngejalanin perintah satu demi satu dari atas ke bawah.
- **Error `expected ';'`:** Pesan kesalahan khas yang muncul pas ada statement yang lupa dikasih titik koma.

## Example
Ini beberapa contoh sederhana buat lihat urutan jalan statement dan peran titik koma (`;`):

### code snipet 1
```cpp
// Satu statement tunggal yang ditutup rapi pakai titik koma (;)
#include <iostream>
using namespace std;

int main() {
  cout << "Ini adalah satu statement.";
  return 0;
}
```

### code snipet 2
```cpp
// Tiga statement berbeda yang dijalankan urut dari atas ke bawah
#include <iostream>
using namespace std;

int main() {
  cout << "Langkah 1: Siapkan data. ";
  cout << "Langkah 2: Proses data. ";
  cout << "Langkah 3: Selesai.";
  return 0;
}
```

### code snipet 3
```cpp
// Gabungan statement bikin variabel, ngitung, dan nampilin hasil
#include <iostream>
using namespace std;

int main() {
  int a = 8;
  int b = 4;
  int hasil = a + b;
  cout << "Hasil penjumlahan: " << hasil;
  return 0;
}
```

### code snipet 4
```cpp
// Contoh error pas salah satu statement lupa dikasih titik koma di ujungnya
#include <iostream>
using namespace std;

int main() {
  cout << "Baris pertama aman;" << endl;
  cout << "Baris kedua lupa titik koma" // Error: expected ';' before 'return'
  return 0;
}
```

### code snipet 5
```cpp
// Beberapa statement dalam satu baris tetap jalan asal dipisah titik koma (tapi kurang enak dibaca)
#include <iostream>
using namespace std;

int main() {
  int x = 5; int y = 10; cout << x + y;
  return 0;
}
```

## Security and Privacy
Biasain nulis satu statement per baris secara rapi biar kodenya gampang dicek kalau ada bug. Numpuk banyak statement dalam satu baris atau nggak sengaja naruh titik koma tepat setelah kondisi `if (kondisi);` bisa bikin pengecekan keamanan dilewatin begitu aja dan nyebabin celah logika di aplikasi.

## Technical Summary
Di aturan tata bahasa C++, tanda titik koma (`;`) berfungsi sebagai pengakhir perintah (*statement terminator*). Compiler terus ngebaca token kode sampai ketemu karakter `;` buat nutup satu unit perintah—artinya pindah baris (*Enter*) aja nggak cukup buat memisahkan dua perintah di C++.

## Spesifications
- **Karakter Penutup Statement:** Titik koma `;` (kode ASCII 59).
- **Alur Eksekusi Default:** Sekuensial (dari atas ke bawah) di dalam blok `{}`.
- **Yang Nggak Pakai Titik Koma:** Baris `#include` dan kurung kurawal penutup fungsi `}`.

## Compability

| Aspek Statement | Bahasa Pemrograman Lain | Keterangan |
| :--- | :--- | :--- |
| Wajib Titik Koma (`;`) | C, C++, Java, C# | Sama-sama ketat mewajibkan titik koma di akhir tiap perintah tunggal. |
| Titik Koma Opsional | JavaScript, TypeScript, Python | JS/TS punya fitur otomatis pasang titik koma, sedangkan C++ wajib manual. |
| Urutan Eksekusi | Semua Compiler C++ | Jalan konsisten di GCC, Clang, maupun MSVC. |

## Reference
- Refsnes Data. (2026). *C++ Statements*. W3Schools. https://www.w3schools.com/cpp/cpp_statements.asp
- ISO/IEC. (2020). *ISO/IEC 14882:2020 Information technology — Programming languages — C++ (Clause 8: Statements)*.
