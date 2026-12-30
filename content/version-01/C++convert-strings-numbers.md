---
date: 2026-12-28T10:00:00+07:00
title: "C++ Convert Strings and Numbers"
group: "c++"
sorts: 44
terms: "programing"
owner: Aisyah nabilah
description: "Mengubah teks menjadi angka dan sebaliknya"
---

## General

Konversi diperlukan ketika angka tersimpan sebagai teks tetapi ingin dihitung, atau ketika angka ingin digabungkan ke dalam teks.

## Attribute

**Teks menjadi angka**

Gunakan `stoi()` untuk menghasilkan bilangan bulat dan `stod()` untuk bilangan desimal. Jika teksnya tidak diawali angka, program akan memunculkan error.

**Angka menjadi teks**

Gunakan `to_string()`, contohnya `to_string(100)` menghasilkan "100". Untuk bilangan desimal, hasilnya ditulis dengan 6 angka di belakang koma.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    #include <stdexcept>
    using namespace std;

    int main() {
        // 1. stoi
        string n = "25";
        cout << stoi(n) + 5 << endl;              // 30
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    #include <stdexcept>
    using namespace std;

    int main() {
        // 2. stod
        string p = "3.5";
        cout << stod(p) * 2 << endl;              // 7
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    #include <stdexcept>
    using namespace std;

    int main() {
        // 3. to_string
        int skorAkhir = 100;
        cout << to_string(skorAkhir) + " poin" << endl; // 100 poin
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    #include <stdexcept>
    using namespace std;

    int main() {
        // 4. Huruf di belakang diabaikan
        cout << stoi("42abc") << endl;            // 42
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    #include <stdexcept>
    using namespace std;

    int main() {
        // 5. Menangani error
        try {
            cout << stoi("halo");
        } catch (const invalid_argument& err) {
            cout << "Bukan angka" << endl;
        }
        return 0;
    }
```

## Security and Privacy

`stoi()` dan `stod()` melempar error jika input bukan angka. Tangani dengan `try` dan `catch`.

## Technical Summary

Materi C++ Convert Strings and Numbers: mengubah teks menjadi angka dan sebaliknya.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- cppreference.com. (n.d.). *std::stoi, std::stol, std::stoll*. https://en.cppreference.com/w/cpp/string/basic_string/stol
