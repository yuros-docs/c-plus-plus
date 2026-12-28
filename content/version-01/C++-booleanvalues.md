---
date: 2026-12-28 
title: C++ Booleans
group: Booleans
sorts: 1
terms: programing
owner: Aisyah Nabilah
description: Tipe data bool dan boolalpha
---

## General

Boolean adalah tipe data yang hanya memiliki dua nilai, yaitu `true` (benar) atau `false` (salah). Tipe ini cocok untuk keadaan seperti ya atau tidak, dan nyala atau mati.

## Attribute

**Membuat variabel boolean**

Gunakan kata kunci `bool`, contohnya `bool lulus = true;`. Saat ditampilkan, `true` muncul sebagai 1 dan `false` sebagai 0.

**Menampilkan dengan boolalpha**

Jika ingin yang muncul kata true atau false, gunakan `boolalpha` pada `cout`. Pengaturan ini berlaku terus sampai dimatikan dengan `noboolalpha`.

## Example

### 1

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Nilai benar
        bool lampuNyala = true;
        cout << lampuNyala << endl;    // 1
        return 0;
    }

### 2

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. Nilai salah
        bool hujan = false;
        cout << hujan << endl;         // 0
        return 0;
    }

### 3

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Menyalakan
        bool seru = true;
        cout << boolalpha << seru << endl;      // true
        return 0;
    }

### 4

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. Pada perbandingan
        cout << (7 > 3) << endl;                // true
        return 0;
    }

### 5

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Dengan keterangan
        bool lulus = true;
        cout << "Lulus: " << boolalpha << lulus << endl; // Lulus: true
        return 0;
    }

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
- [TLX TOKI: Boolean](https://tlx.toki.id/courses/basic-cpp/chapters/05/problems/B)
