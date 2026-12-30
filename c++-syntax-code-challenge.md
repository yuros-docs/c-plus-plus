---
date: 2026-12-28T09:00:00+07:00
title: "C++ Syntax – Code Challenge"
group: "C++"
sorts: 13
terms: "programming"
owner: Bilqis Nurjasmine
description: "Latihan santai tantangan kode (Code Challenge) buat nguji ketelitian nulis sintaks dasar C++, cout, dan tanda titik koma."
---

## General
Bagian **Code Challenge** di materi sintaks C++ ini semacam latihan singkat buat nguji seberapa teliti kita nulis struktur dasar program yang baru dipelajari. Biasanya kita dikasih kerangka kode yang masih bolong atau ada salah ketik sedikit, lalu tugas kita melengkapi atau ngebenerinnya supaya bisa jalan mulus tanpa error.

Yang paling sering diuji di tantangan ini ada tiga hal: penulisan fungsi utama `int main()`, pemakaian `cout << "..."` lengkap dengan tanda kutip ganda buat nampilin teks, dan jangan sampai kelupaan tanda titik koma (`;`) di ujung tiap baris perintah sebelum `return 0;`.

## Attribute
- **Kelengkapan Kerangka:** Pastikan `#include <iostream>`, `using namespace std;`, dan `int main() {}` tertulis lengkap.
- **Perintah Cetak Teks:** Pakai `cout << "teks"` sesuai tulisan yang diminta soal.
- **Ketelitian Tanda Baca:** Cek tanda kutip ganda `""`, kurung kurawal `{}`, dan titik koma `;` di setiap baris.
- **Lolos Kompilasi:** Kode berhasil di-build tanpa peringatan error dan ngeluarin teks yang persis sama.

## Example
Ini beberapa contoh latihan *Code Challenge* sederhana beserta jawaban kodenya:

### code snipet 1
```cpp
// Tantangan 1: Lengkapi perintah buat nampilin kata "Berhasil!" ke layar
#include <iostream>
using namespace std;

int main() {
  cout << "Berhasil!";
  return 0;
}
```

### code snipet 2
```cpp
// Tantangan 2: Benerin error sintaks (huruf kapital 'Cout' salah dan titik koma hilang)
#include <iostream>
using namespace std;

int main() {
  cout << "Sintaks sudah diperbaiki";
  return 0;
}
```

### code snipet 3
```cpp
// Tantangan 3: Cetak dua kalimat nyambung pakai dua baris cout terpisah
#include <iostream>
using namespace std;

int main() {
  cout << "Belajar C++ ";
  cout << "itu menyenangkan!";
  return 0;
}
```

### code snipet 4
```cpp
// Tantangan 4: Lengkapi fungsi utama main() dan nilai balik standar program
#include <iostream>
using namespace std;

int main() {
  cout << "Tantangan fungsi utama selesai.";
  return 0;
}
```

### code snipet 5
```cpp
// Tantangan 5: Gabungin cetak teks dan angka dalam dua statement berurutan
#include <iostream>
using namespace std;

int main() {
  cout << "Tahun sekarang: ";
  cout << 2026;
  return 0;
}
```

## Security and Privacy
Ngebiasain diri ngecek detail kecil kayak tanda kurung dan titik koma sejak latihan dasar ngelatih ketelitian mata kita. Kebiasaan teliti kayak gini kepake banget pas nanti nulis kode aplikasi beneran supaya nggak gampang lolos bug sepele.

## Technical Summary
Di editor latihan interaktif kayak W3Schools, kode jawaban yang kita kirim bakal dikompilasi di server terisolasi pakai compiler standar C++, terus hasil teks yang muncul di konsol (`stdout`) dicocokin otomatis sama kunci jawaban sistem.

## Spesifications
- **Bagian yang Diuji:** Struktur `int main()`, objek `cout`, operator `<<`, teks bertanda kutip `""`, dan titik koma `;`.
- **Syarat Lulus Tantangan:** Nggak ada *compilation error* dan hasil cetak teksnya sesuai permintaan soal.

## Compability

| Media Latihan | Dukungan Eksekusi | Keterangan |
| :--- | :--- | :--- |
| W3Schools Code Challenge | Browser Web | Langsung ngecek kebenaran kode secara instan tanpa perlu install aplikasi. |
| IDE Lokal (Code::Blocks / VS Code) | Windows, Linux, macOS | Cocok buat latihan mandiri dan nyobain variasi soal lainnya. |

## Reference
- Refsnes Data. (2026). *C++ Syntax - Code Challenge*. W3Schools. https://www.w3schools.com/cpp/cpp_syntax.asp
- Lippman, S. B., Lajoie, J., & Moo, B. E. (2012). *C++ Primer* (5th ed.). Addison-Wesley.
