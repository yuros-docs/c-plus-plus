---
date: 2026-12-28T09:00:00+07:00
title: "C++ Syntax"
group: "C++"
sorts: 11
terms: "programming"
owner: Bilqis Nurjasmine
description: "Penjelasan santai aturan dasar penulisan sintaks C++, mulai dari file header, namespace std, fungsi main(), sampai aturan huruf besar-kecil."
---

## General
**Sintaks C++** itu ibarat tata bahasa atau aturan penulisan supaya kode yang kita ketik bisa dimengerti sama compiler. Biasanya, program C++ dibuka dengan baris `#include <iostream>` buat manggil pustaka input-output standar, lalu disusul `using namespace std;` supaya kita bisa langsung pakai perintah standar kayak `cout` tanpa ngetik awalan yang panjang.

Setelah itu, ada fungsi wajib bernama **`int main()`**. Semua kode yang ditaruh di dalam tanda kurung kurawal `{}` milik `main()` inilah yang bakal pertama kali dijalankan komputer. Satu hal penting: C++ itu **case-sensitive** (sensitif sama huruf besar-kecil), jadi `cout` dan `Cout` dianggap dua hal yang beda total. Di bagian penutup `main()`, ada `return 0;` sebagai tanda program selesai jalan dengan mulus.

## Attribute
- **`#include <iostream>`:** File header wajib buat fitur cetak teks (`cout`) dan baca input (`cin`).
- **`using namespace std;`:** Jalan pintas biar perintah pustaka standar nggak perlu ditulis pakai awalan `std::` terus-terusan.
- **`int main()`:** Pintu masuk utama program C++; setiap aplikasi C++ pasti mulai jalan dari fungsi ini.
- **Kurung Kurawal `{}`:** Pembatas awal dan akhir isi kode di dalam sebuah fungsi atau blok logika.
- **`return 0;`:** Tanda buat sistem operasi bahwa fungsi `main()` udah beres tanpa error.
- **Case-Sensitive:** Aturan ketat bahwa penulisan huruf kapital dan huruf kecil nggak boleh ketuker.

## Example
Ini beberapa contoh sederhana buat memahami bagian-bagian penting sintaks C++:

### code snipet 1
```cpp
// Kerangka sintaks C++ lengkap dengan baris kosong biar enak dibaca
#include <iostream>
using namespace std;

int main() {
  cout << "Memahami struktur sintaks C++";
  return 0;
}
```

### code snipet 2
```cpp
// Gaya penulisan tanpa 'using namespace std;' (pakai std:: secara langsung)
#include <iostream>

int main() {
  std::cout << "Menggunakan awalan std:: secara eksplisit";
  return 0;
}
```

### code snipet 3
```cpp
// Bukti sifat case-sensitive: 'angka' dan 'Angka' dianggap dua variabel berbeda
#include <iostream>
using namespace std;

int main() {
  int angka = 10;
  int Angka = 25;
  cout << angka + Angka;
  return 0;
}
```

### code snipet 4
```cpp
// Komentar catatan di dalam kode bakal dilewatin begitu aja sama compiler
#include <iostream>
using namespace std;

int main() {
  /* Catatan panjang di sini nggak akan
     ikut dijalankan sebagai kode program */
  cout << "Komentar diabaikan oleh compiler";
  return 0;
}
```

### code snipet 5
```cpp
// Contoh error sintaks kalau kurung kurawal penutup '}' kelupaan
#include <iostream>
using namespace std;

int main() {
  cout << "Cek kelengkapan kurung kurawal";
  return 0;
} // Kalau '}' ini hilang, program nggak bakal bisa dikompilasi
```

## Security and Privacy
Kalau nanti kamu ngerjain proyek C++ yang gede dan pakai banyak library luar sekaligus, sebaiknya hindari nulis `using namespace std;` di dalam file header (`.h`). Soalnya bisa bikin nama fungsi bentrok (*namespace collision*) sama library lain. Pakai awalan `std::` secara langsung jauh lebih aman dan bersih.

## Technical Summary
Pas proses kompilasi dimulai, bagian *Preprocessor* bakal ngebaca semua baris berawalan tanda pagar (`#`) kayak `#include <iostream>` dan nyalin isinya ke dalam kode kita. Setelah itu, *parser* ngecek kelengkapan kurung kurawal `{}` dan kesesuaian huruf besar-kecil sebelum ngubah kode jadi instruksi mesin.

## Spesifications
- **Perintah Preprocessor:** Selalu diawali tanda `#` dan nggak perlu diakhiri titik koma.
- **Fungsi Utama:** `int main()` atau `int main(int argc, char* argv[])`.
- **Pembatas Blok:** Kurung kurawal buka `{` dan tutup `}`.
- **Spasi & Baris Kosong:** Diabaikan sama compiler (kecuali yang ada di dalam tanda kutip teks), jadi bebas dipakai buat ngerapihin tampilan kode.

## Compability

| Elemen Sintaks | Standar C++ | Keterangan |
| :--- | :--- | :--- |
| `#include <iostream>` | C++98 sampai C++23 | Standar baku yang jalan di semua compiler modern. |
| `std::cout` eksplisit | C++98 sampai C++23 | Sangat disarankan buat proyek multi-file biar bebas konflik nama. |
| Otomatis `return 0;` di `main()` | C++98 ke atas | Khusus di fungsi `main()`, kalau `return 0;` nggak ditulis pun compiler modern otomatis nganggapnya `return 0;`. |

## Reference
- Refsnes Data. (2026). *C++ Syntax*. W3Schools. https://www.w3schools.com/cpp/cpp_syntax.asp
- Stroustrup, B. (2013). *The C++ Programming Language* (4th ed.). Addison-Wesley.
