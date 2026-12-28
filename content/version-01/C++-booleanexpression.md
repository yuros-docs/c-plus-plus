---
date: 2026-12-28
title: C++ Boolean Expressions
group: Booleans
sorts: 2
terms: programing
owner: Aisyah Nabilah
description: Membandingkan nilai dan menyimpan hasilnya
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

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Lebih besar
        cout << (10 > 9) << endl;       // 1
        return 0;
    }

### 2

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. Sama dengan
        cout << (10 == 15) << endl;     // 0
        return 0;
    }

### 3

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Variabel
        int umurSiswa = 16;
        cout << (umurSiswa >= 17) << endl;   // 0
        return 0;
    }

### 4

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

### 5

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

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
- [TLX TOKI: Boolean](https://tlx.toki.id/courses/basic-cpp/chapters/05/problems/B)
