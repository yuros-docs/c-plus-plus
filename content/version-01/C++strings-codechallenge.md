---
date: 2026-12-28
title: C++ Strings Code Challenge
group: Strings
sorts: 11
terms: programing
owner: Aisyah Nabilah
description: Latihan membuat pesan salam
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

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message = "Hello";
        cout << message;
        return 0;
    }

### 2

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message;
        message = "Hello";
        cout << message;
        return 0;
    }

### 3

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message("Hello");
        cout << message;
        return 0;
    }

### 4

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message{"Hello"};
        cout << message;
        return 0;
    }

### 5

    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        string message = "Hel";
        message += "lo";
        cout << message;
        return 0;
    }

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
