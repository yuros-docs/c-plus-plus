---
date: 2026-12-28T10:00:00+07:00 
title: "C++ Special Characters"
group: "c++"
sorts: 40
terms: "programing"
owner: Aisyah Nabilah
description: "Menulis karakter khusus dalam teks"
---

## General

Ada karakter yang tidak bisa ditulis langsung di dalam string, contohnya petik dua, karena C++ akan menganggap teksnya sudah berakhir. Untuk itu digunakan escape character.

## Attribute

**Tanda backslash**

Escape character diawali tanda `\`. Tulis `\"` untuk petik dua, `\'` untuk petik satu, dan `\\` untuk menampilkan backslash.

**Baris baru dan tab**

Kode `\n` dipakai untuk pindah baris, sedangkan `\t` memberi jarak seperti tombol Tab.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Petik dua
        cout << "Ibu berkata, \"Makan dulu.\"\n";
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. Petik satu
        cout << "Hari Jum\'at\n";
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. Backslash
        cout << "C:\\Data\\tugas\n";
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Baris baru
        cout << "Satu\nDua\nTiga\n";
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Tab
        cout << "Nama\tNilai\nAni\t90\n";
        return 0;
    }
```

## Security and Privacy

Tidak ada dampak khusus terhadap keamanan dan privasi.

## Technical Summary

Materi C++ Special Characters: menulis karakter khusus dalam teks.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- Microsoft Learn. (n.d.). *Literal string*. https://learn.microsoft.com/id-id/cpp/cpp/string-and-character-literals-cpp?view=msvc-170
