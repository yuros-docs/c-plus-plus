---
date: 2026-12-28
title: C++ User Input Strings
group: Strings
sorts: 7
terms: programing
owner: Aisyah Nabilah
description: Menerima teks yang diketik pengguna
---

## General

Program bisa menerima teks yang diketik pengguna melalui keyboard. Teks tersebut disimpan ke dalam variabel `string` untuk kemudian diolah atau ditampilkan.

## Attribute

**Memakai cin**

Perintah `cin >> nama;` hanya membaca sampai spasi pertama. Jika pengguna mengetik dua kata, yang tersimpan hanya kata pertama.

**Memakai getline()**

Fungsi `getline(cin, nama)` membaca satu baris penuh termasuk spasi. Jika dipakai setelah `cin >>`, tulis `getline(cin >> ws, nama)` agar tombol Enter yang tersisa tidak ikut terbaca.

## Example

### 1

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Satu kata
        string panggilan;
        cout << "Nama panggilan: ";
        cin >> panggilan;
        cout << panggilan << endl;
        return 0;
    }

### 2

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. Satu baris penuh
        string lengkap;
        cout << "Nama lengkap: ";
        getline(cin >> ws, lengkap);
        cout << lengkap << endl;
        return 0;
    }

### 3

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. Dua kata sekaligus
        string kata1, kata2;
        cout << "Ketik dua kata: ";
        cin >> kata1 >> kata2;
        cout << kata1 << " " << kata2 << endl;
        return 0;
    }

### 4

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Angka lalu teks
        int usia;
        string alamat;
        cout << "Usia: ";
        cin >> usia;
        cout << "Alamat: ";
        getline(cin >> ws, alamat);
        cout << usia << " " << alamat << endl;
        return 0;
    }

### 5

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Berhenti di koma
        string kotaAsal;
        cout << "Kota,Provinsi: ";
        getline(cin >> ws, kotaAsal, ',');
        cout << kotaAsal << endl;
        return 0;
    }

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
- [filesop: String pada C++](https://www.filesop.com/2020/05/string-pada-c-belajar-c-17.html)
