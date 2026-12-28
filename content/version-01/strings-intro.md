---
date: 2026-12-28
title: C++ Strings intro
group: Strings
sorts: 1
terms: programing
owner: Aisyah Nabilah
description: Dasar tipe data string untuk menyimpan teks
---

## General

String digunakan untuk menyimpan data berupa teks, misalnya nama, alamat, atau kalimat. Sebuah string tersusun dari deretan karakter, termasuk huruf, angka, spasi, dan tanda baca. Di C++, string adalah class dari pustaka `<string>`, sehingga sudah punya banyak fungsi bawaan untuk mengolah teks.

## Attribute

**Membuat string**

Untuk membuat string, gunakan kata kunci `string`, lalu tulis nama variabelnya. Nilainya diapit tanda petik dua, contohnya `string salam = "Halo";`. Nilai juga bisa diisi belakangan setelah variabel dibuat.

**Perbedaan string dan char**

Tipe `string` dipakai untuk teks dan memakai petik dua, sedangkan `char` hanya menyimpan satu karakter dan memakai petik satu, contohnya `'A'`.

## Example

### 1

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Deklarasi lalu isi
        string nama;
        nama = "Budi";
        cout << nama << endl;          // Budi
        return 0;
    }

### 2

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. Langsung diisi
        string kota = "Bandung";
        cout << kota << endl;          // Bandung
        return 0;
    }

### 3

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. Berisi spasi dan tanda baca
        string salam = "Halo, selamat pagi!";
        cout << salam << endl;         // Halo, selamat pagi!
        return 0;
    }

### 4

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Mengulang karakter
        string garis(10, '-');
        cout << garis << endl;         // ----------
        return 0;
    }

### 5

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. String kosong
        string kosong = "";
        cout << kosong.empty() << endl; // 1
        return 0;
    }

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
- [filesop: String pada C++](https://www.filesop.com/2020/05/string-pada-c-belajar-c-17.html)
-
