---
date: 2026-12-28
title: C++ String Length
group: Strings
sorts: 4
terms: programing
owner: Aisyah Nabilah
description: Menghitung panjang teks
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

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. length()
        string negara = "Indonesia";
        cout << negara.length() << endl;    // 9
        return 0;
    }

### 2

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. size(), spasi ikut dihitung
        string teks = "Halo Dunia";
        cout << teks.size() << endl;        // 10
        return 0;
    }

### 3

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. String kosong
        string nihil;
        cout << nihil.length() << endl;     // 0
        return 0;
    }

### 4

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Escape character dihitung satu
        string baris = "a\nb";
        cout << baris.length() << endl;     // 3
        return 0;
    }

### 5

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Cek password
        string sandi = "rahasia";
        if (sandi.length() < 8) cout << "Terlalu pendek" << endl;
        return 0;
    }

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
- [Kelas Terbuka: Operasi pada String](https://hmsi.apps.ukrida.ac.id/lessons/belajar-c-dasar-51-operasi-pada-string/)
