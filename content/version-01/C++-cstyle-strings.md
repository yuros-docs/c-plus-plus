---
date: 2026-12-28T10:00:00+07:00
title: "C++ C-Style Strings"
group: "c++"
sorts: 43
terms: "programing"
owner: Aisyah nabilah
description: "Teks berbentuk array char warisan bahasa C"
---

## General

C-style string adalah cara lama membuat teks yang diwarisi dari bahasa C. Teks disimpan sebagai array bertipe `char`, bukan sebagai `string`.

## Attribute

**Membuat C-style string**

Contohnya `char hai[] = "Halo";`. Di akhir teks ada karakter `\0` sebagai penanda selesai, sehingga kata Halo memakai 5 tempat.

**Fungsi dari cstring**

Pustaka `<cstring>` menyediakan `strlen` untuk panjang teks, `strcpy` untuk menyalin, `strcat` untuk menyambung, dan `strcmp` untuk membandingkan.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    #include <cstring>
    using namespace std;

    int main() {
        // 1. Deklarasi
        char hai[] = "Halo";
        cout << hai << endl;                // Halo
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    #include <cstring>
    using namespace std;

    int main() {
        char hai[] = "Halo";
        // 2. strlen dan sizeof
        cout << strlen(hai) << endl;        // 4
        cout << sizeof(hai) << endl;        // 5
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    #include <cstring>
    using namespace std;

    int main() {
        char hai[] = "Halo";
        // 3. strcpy: menyalin
        char salinan[10];
        strcpy(salinan, hai);
        cout << salinan << endl;            // Halo
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    #include <cstring>
    using namespace std;

    int main() {
        // 4. strcat: menyambung
        char gabung[20] = "Halo ";
        strcat(gabung, "Dunia");
        cout << gabung << endl;             // Halo Dunia
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    #include <cstring>
    using namespace std;

    int main() {
        char hai[] = "Halo";
        // 5. strcmp: 0 berarti sama
        if (strcmp(hai, "Halo") == 0) cout << "Sama" << endl;
        return 0;
    }
```

## Security and Privacy

`strcpy` dan `strcat` tidak memeriksa ukuran array. Array yang terlalu kecil menyebabkan buffer overflow. `std::string` lebih aman.

## Technical Summary

Materi C++ C-Style Strings: teks berbentuk array char warisan bahasa C.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- pandragama. (n.d.). *Chapter 06: Array dan string*. https://github.com/pandragama/modul-pemrograman-cpp/wiki/Chapter-06:-Array-dan-String
