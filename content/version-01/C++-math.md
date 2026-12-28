---
date: 2026-12-28
title: C++ Math
group: Math
sorts: 1
terms: programing
owner: Aisyah Nabilah
description: Fungsi matematika max, min, sqrt, round, dan log
---

## General

C++ menyediakan banyak fungsi matematika siap pakai, sehingga kita tidak perlu menulis rumus hitungnya dari awal. Kita cukup memanggil nama fungsinya dan memasukkan angka yang ingin dihitung.

## Attribute

**Mencari nilai terbesar dan terkecil**

Fungsi `max(x, y)` mengembalikan nilai yang paling besar, sedangkan `min(x, y)` mengembalikan yang paling kecil. Keduanya berada di `<algorithm>` dan kedua nilainya harus bertipe sama.

**Fungsi dari cmath**

`sqrt()` mencari akar kuadrat, `round()` membulatkan ke bilangan bulat terdekat, dan `log()` menghitung logaritma natural (basis e). Ketiganya memakai pustaka `<cmath>`.

## Example

### 1

    #include <iostream>
    #include <string>
    #include <algorithm>
    #include <cmath>
    using namespace std;

    int main() {
        // 3. Nilai ujian
        int nilaiAni = 80, nilaiBudi = 92;
        cout << max(nilaiAni, nilaiBudi) << endl; // 92
        return 0;
    }

### 2

    #include <iostream>
    #include <string>
    #include <algorithm>
    #include <cmath>
    using namespace std;

    int main() {
        // 3. Harga termurah
        int tokoA = 15000, tokoB = 12500;
        cout << min(tokoA, tokoB) << endl;   // 12500
        return 0;
    }

### 3

    #include <iostream>
    #include <string>
    #include <algorithm>
    #include <cmath>
    using namespace std;

    int main() {
        // 4. Pythagoras
        double alas = 3, tinggi = 4;
        cout << sqrt(alas*alas + tinggi*tinggi) << endl; // 5
        return 0;
    }

### 4

    #include <iostream>
    #include <string>
    #include <algorithm>
    #include <cmath>
    using namespace std;

    int main() {
        // 5. Dua angka di belakang koma
        cout << round(3.14159 * 100) / 100 << endl;    // 3.14
        return 0;
    }

### 5

    #include <iostream>
    #include <string>
    #include <algorithm>
    #include <cmath>
    using namespace std;

    int main() {
        // 5. Basis 2
        cout << log(8) / log(2) << endl;     // 3
        return 0;
    }

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
- [filesop: Fungsi Matematika](https://www.filesop.com/2020/06/fungsi-matematika-pada-c-belajar-c-18.html)
