---
date: 2026-12-28T10:00:00+07:00
title: "C++ String Length"
group: "c++"
sorts: 38
terms: "programing"
owner: Aisyah Nabilah
description: "Menghitung panjang teks"
---

## General

Panjang string adalah banyaknya karakter di dalam sebuah teks. Informasi ini berguna, misalnya untuk memeriksa apakah kata sandi sudah cukup panjang.

## Attribute

**Fungsi length() dan size()**

Tulis nama variabel, lalu tanda titik, kemudian `length()` atau `size()`. Keduanya memberikan hasil yang sama, jadi bebas dipilih.

**Apa saja yang dihitung**

Spasi, angka, dan tanda baca ikut dihitung. Yang sebenarnya dihitung adalah byte, sehingga emoji atau huruf beraksen bisa terhitung lebih dari satu.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. length()
        string negara = "Indonesia";
        cout << negara.length() << endl;    // 9
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. size(), spasi ikut dihitung
        string teks = "Halo Dunia";
        cout << teks.size() << endl;        // 10
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. String kosong
        string nihil;
        cout << nihil.length() << endl;     // 0
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Escape character dihitung satu
        string baris = "a\nb";
        cout << baris.length() << endl;     // 3
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Cek password
        string sandi = "rahasia";
        if (sandi.length() < 8) cout << "Terlalu pendek" << endl;
        return 0;
    }
```

## Security and Privacy

Tidak ada dampak khusus terhadap keamanan dan privasi.

## Technical Summary

Materi C++ String Length: menghitung panjang teks.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- cppreference.com. (n.d.). *std::basic_string<CharT,Traits,Allocator>::size*. https://en.cppreference.com/w/cpp/string/basic_string/size
