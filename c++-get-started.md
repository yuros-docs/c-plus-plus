---
date: 2026-12-28T09:00:00+07:00
title: "C++ Get Started"
group: "C++"
sorts: 10
terms: "programming"
owner: Bilqis Nurjasmine
description: "Panduan santai nyiapin alat tempur buat ngoding C++, mulai dari install IDE, compiler, sampai ngejalanin program pertama."
---

## General
Buat mulai ngoding C++, kita cuma butuh dua alat utama: **text editor** buat nulis kodenya, dan **compiler** (kayak GCC) buat nerjemahin kode C++ jadi bahasa mesin yang dimengerti komputer. Cara paling praktis buat pemula adalah install **IDE** (*Integrated Development Environment*) seperti Code::Blocks, Eclipse, atau Visual Studio karena di dalamnya udah sepaket editor sekaligus compiler-nya.

Setelah IDE terpasang, cara pakainya gampang banget: tinggal bikin file baru berakhiran `.cpp` (misalnya `program_pertama.cpp`), ketik kerangka kode C++-nya, lalu klik tombol **Build and Run** (di Code::Blocks tinggal pencet F9). Program bakal otomatis dikompilasi dan langsung muncul hasilnya di jendela terminal/konsol.

## Attribute
- **Text Editor:** Tempat ngetik dan ngedit file kode sumber berakhiran `.cpp`.
- **Compiler (GCC / Clang / MSVC):** Mesin penerjemah kode `.cpp` jadi aplikasi biner siap jalan (`.exe` di Windows).
- **IDE (Code::Blocks, Visual Studio, Eclipse):** Aplikasi lengkap yang nyatuin editor kode, compiler, dan alat pencari bug dalam satu layar.
- **Ekstensi File `.cpp`:** Tanda pengenal standar supaya file kode kita kebaca sebagai file C++.
- **Build and Run:** Proses kompilasi kode sekaligus langsung ngejalanin hasil aplikasinya.

## Example
Ini beberapa contoh kode pengujian awal setelah IDE dan compiler C++ selesai dipasang:

### code snipet 1
```cpp
// File: program_pertama.cpp
// Tes jalanin program pertama kali setelah install IDE
#include <iostream>
using namespace std;

int main() {
  cout << "Compiler C++ siap digunakan!";
  return 0;
}
```

### code snipet 2
```cpp
// Nampilin identitas pemilik dokumentasi di jendela konsol
#include <iostream>
using namespace std;

int main() {
  cout << "Pemilik Dokumentasi: Bilqis Nurjasmine";
  return 0;
}
```

### code snipet 3
```cpp
// Nyoba ngitung operasi matematika simpel pas Build & Run
#include <iostream>
using namespace std;

int main() {
  cout << 2026 - 2005;
  return 0;
}
```

### code snipet 4
```cpp
// Nampilin info lingkungan kerja yang dipakai ngoding
#include <iostream>
using namespace std;

int main() {
  cout << "IDE: Code::Blocks | Bahasa: C++";
  return 0;
}
```

### code snipet 5
```cpp
// Ngetes program selesai tanpa error (mengembalikan nilai 0)
#include <iostream>
using namespace std;

int main() {
  cout << "Proses build dan run selesai tanpa error.";
  return 0;
}
```

## Security and Privacy
Pastikan kamu download installer IDE dan compiler (misalnya `codeblocks-mingw-setup.exe` atau Visual Studio) langsung dari website resminya. Hindari download paket compiler bajakan atau dari situs nggak jelas karena compiler punya izin penuh buat bikin file eksekusi di komputer, jadi rawan disisipi malware kalau sumbernya asal-asalan.

## Technical Summary
Begitu kamu klik *Build and Run*, IDE bakal manggil compiler (`g++`) di belakang layar buat ngecek kebenaran sintaks, nyambungin pustaka standar C++, dan ngebentuk file aplikasi executable di folder proyek. Setelah jadi, jendela konsol otomatis kebuka buat ngejalanin file tersebut dan nampilin status *process returned 0* kalau beres tanpa masalah.

## Spesifications
- **Compiler Andalan:** GNU Compiler Collection (`g++`), LLVM Clang (`clang++`), dan MSVC (`cl.exe`).
- **IDE Ramah Pemula:** Code::Blocks (paket MinGW), Dev-C++, Visual Studio Community, atau VS Code.
- **Perintah Kompilasi Manual Lewat Terminal:** `g++ program_pertama.cpp -o program_pertama`

## Compability

| Lingkungan / Alat | Sistem Operasi | Keterangan |
| :--- | :--- | :--- |
| Code::Blocks + MinGW | Windows, Linux | Ringan, simpel buat pemula, dan udah langsung bawa compiler GCC. |
| Visual Studio Community | Windows | Fitur super lengkap buat proyek skala besar dengan compiler MSVC. |
| GCC / Clang Terminal | Linux, macOS, Windows (WSL) | Bisa ngompilasi langsung lewat command line tanpa perlu IDE berat. |
| Online Editor (W3Schools Tryit) | Semua OS (lewat Browser) | Praktis buat nyoba kode C++ cepat tanpa perlu install apa-apa. |

## Reference
- Refsnes Data. (2026). *C++ Getting Started*. W3Schools. https://www.w3schools.com/cpp/cpp_getstarted.asp
- Free Software Foundation. (2026). *GCC, the GNU Compiler Collection Documentation*. https://gcc.gnu.org/onlinedocs/
