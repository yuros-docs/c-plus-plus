---
date: 2026-12-28T10:00:00+07:00
title: "C++ Strings Code Challenge"
group: "c++"
sorts: 45
terms: "programing"
owner: Aisyah Nabilah
description: "Latihan membuat pesan salam"
---

## General

Code challenge adalah latihan untuk menguji pemahaman tentang string. Tugasnya membuat pesan salam sederhana dan menampilkannya.

## Attribute

**Langkah pengerjaan**

Buat variabel `string` bernama `message`, simpan teks `Hello` di dalamnya, lalu tampilkan menggunakan `cout`.

**Variasi jawaban**

Nilai string bisa diberikan dengan tanda sama dengan, kurung biasa, kurung kurawal, atau disambung bertahap. Semuanya menghasilkan teks yang sama.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message = "Hello";
        cout << message;
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message;
        message = "Hello";
        cout << message;
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message("Hello");
        cout << message;
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message{"Hello"};
        cout << message;
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message = "Hel";
        message += "lo";
        cout << message;
        return 0;
    }
```

## Security and Privacy

Tidak ada dampak khusus terhadap keamanan dan privasi.

## Technical Summary

Materi C++ Strings Code Challenge: latihan membuat pesan salam.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
