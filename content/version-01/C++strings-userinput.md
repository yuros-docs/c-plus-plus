---
date: 2026-12-28T10:00:00+07:00
title: "C++ User Input Strings"
group: "c++"
sorts: 41
terms: "programing"
owner: Aisyah Nabilah
description: "Menerima teks yang diketik pengguna"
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

```cpp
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
```

### 2

```cpp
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
```

### 3

```cpp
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
```

### 4

```cpp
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
```

### 5

```cpp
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
```

## Security and Privacy

Input pengguna harus diperiksa (kosong atau terlalu panjang). Jangan menampilkan atau menyimpan data pribadi tanpa perlu.

## Technical Summary

Materi C++ User Input Strings: menerima teks yang diketik pengguna.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- filesop. (2020). *String pada C++*. https://www.filesop.com/2020/05/string-pada-c-belajar-c-17.html
