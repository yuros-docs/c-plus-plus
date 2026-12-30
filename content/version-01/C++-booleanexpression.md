---
date: 2026-12-28T10:00:00+07:00
title: "C++ Boolean Expressions"
group: "c++"
sorts: 49
terms: "programing"
owner: Aisyah Nabilah
description: "Membandingkan nilai dan menyimpan hasilnya"
---

## General

Ekspresi boolean adalah perbandingan yang menghasilkan nilai benar atau salah. Ekspresi ini menjadi dasar bagi program untuk mengambil keputusan.

## Attribute

**Operator perbandingan**

Operator yang digunakan adalah `>`, `<`, `>=`, `<=`, `==`, dan `!=`. Perlu diingat, `=` dipakai untuk mengisi nilai, sedangkan `==` untuk membandingkan.

**Menyimpan hasil perbandingan**

Hasilnya bisa disimpan ke variabel `bool`, contohnya `bool isLulus = nilai >= 75;`. Variabel itu lalu bisa dipakai pada `if`.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Lebih besar
        cout << (10 > 9) << endl;       // 1
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. Sama dengan
        cout << (10 == 15) << endl;     // 0
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Variabel
        int umurSiswa = 16;
        cout << (umurSiswa >= 17) << endl;   // 0
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Lebih besar
        int x = 10, y = 9;
        bool isGreater = x > y;
        cout << isGreater << endl;      // 1
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Dipakai pada if
        int suhu = 35;
        bool isPanas = suhu > 30;
        if (isPanas) cout << "Panas" << endl; // Panas
        return 0;
    }
```

## Security and Privacy

Tidak ada dampak khusus terhadap keamanan dan privasi.

## Technical Summary

Materi C++ Boolean Expressions: membandingkan nilai dan menyimpan hasilnya.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- TLX TOKI. (n.d.). *Boolean*. https://tlx.toki.id/courses/basic-cpp/chapters/05/problems/B
