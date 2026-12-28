---
date: 2026-12-28 
title: C++ Special Characters
group: Strings
sorts: 6
terms: programing
owner: Aisyah Nabilah
description: Menulis karakter khusus dalam teks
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

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Petik dua
        cout << "Ibu berkata, \"Makan dulu.\"\n";
        return 0;
    }

### 2

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. Petik satu
        cout << "Hari Jum\'at\n";
        return 0;
    }

### 3

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. Backslash
        cout << "C:\\Data\\tugas\n";
        return 0;
    }

### 4

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Baris baru
        cout << "Satu\nDua\nTiga\n";
        return 0;
    }

### 5

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Tab
        cout << "Nama\tNilai\nAni\t90\n";
        return 0;
    }

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
- [Microsoft Learn: Literal string](https://learn.microsoft.com/id-id/cpp/cpp/string-and-character-literals-cpp?view=msvc-170)
