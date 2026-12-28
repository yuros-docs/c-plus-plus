---
date: 2026-12-28
title: C++ Convert Strings and Numbers
group: Strings
sorts: 10
terms: programing
owner: Aisyah nabilah
description: Mengubah teks menjadi angka dan sebaliknya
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

### 2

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

### 3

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

### 4

    #include <iostream>
    #include <string>
    #include <stdexcept>
    using namespace std;

    int main() {
        // 4. Huruf di belakang diabaikan
        cout << stoi("42abc") << endl;            // 42
        return 0;
    }

### 5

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

## Reference

- [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/)
- [E-Learning KemenPPPA: Fungsi stoi()](https://latihan-elearning.kemenpppa.go.id/blog/index.php?entryid=102)
- [Microsoft Learn: string](https://learn.microsoft.com/id-id/cpp/standard-library/string?view=msvc-170)
