---
date: 2026-12-28T10:00:00+07:00
title: "C++ Access Strings"
group: "c++"
sorts: 39
terms: "programing"
owner: Aisyah Nabilah
description: "Mengambil dan mengubah karakter dalam teks"
---

## General

Setiap karakter di dalam string memiliki nomor urut yang disebut indeks. Dengan indeks, kita bisa mengambil atau mengganti satu karakter tertentu.

## Attribute

**Mengakses karakter**

Tulis nama variabel diikuti nomor indeks di dalam kurung siku, contohnya `nama[0]`. Indeks dimulai dari 0, sehingga karakter terakhir berada pada `length() - 1`.

**Mengubah karakter**

Karakter bisa diganti dengan cara `nama[0] = 'S';` menggunakan petik satu. Fungsi `at()` juga bisa dipakai dan akan memberi error jika indeksnya melewati batas.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Karakter pertama
        string ibukota = "Jakarta";
        cout << ibukota[0] << endl;                    // J
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string ibukota = "Jakarta";
        // 2. Karakter terakhir
        cout << ibukota[ibukota.length() - 1] << endl; // a
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. Mengubah karakter
        string benda = "Buku";
        benda[0] = 'S';
        cout << benda << endl;                         // Suku
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. at()
        string buah = "Apel";
        cout << buah.at(2) << endl;                    // e
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string buah = "Apel";
        // 5. Membaca semua karakter
        for (char huruf : buah) cout << huruf << " ";  // A p e l
        return 0;
    }
```

## Security and Privacy

Indeks di luar batas pada `[]` menyebabkan perilaku tidak terduga. Gunakan `at()` atau cek panjang teks dulu.

## Technical Summary

Materi C++ Access Strings: mengambil dan mengubah karakter dalam teks.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- DosenIT. (n.d.). *Akses String*. https://dosenit.com/c-3/string-di-c-aksesaccessing-string
