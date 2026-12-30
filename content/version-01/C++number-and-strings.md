---
date: 2026-12-28T10:00:00+07:00
title: "C++ Numbers and Strings"
group: "c++"
sorts: 37
terms: "programing"
owner: Aisyah Nabilah
description: "Perbedaan penjumlahan angka dan penyambungan teks"
---

## General

Di C++, tanda `+` dipakai untuk menjumlahkan angka sekaligus menyambung teks. Hasilnya tergantung pada tipe data yang digunakan, sehingga kita perlu tahu apakah sebuah nilai disimpan sebagai angka atau teks.

## Attribute

**Angka dan teks**

Jika dua variabel bertipe angka dijumlahkan, hasilnya adalah hitungan, misalnya 10 + 20 menjadi 30. Jika keduanya bertipe `string`, hasilnya disambung, sehingga "10" + "20" menjadi "1020".

**Menggabungkan teks dengan angka**

Angka tidak bisa langsung disambung ke `string` dengan `+` untuk membentuk string baru. Ubah dulu angkanya menjadi teks menggunakan `to_string()`.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. int + int
        int a = 15, b = 5;
        cout << a + b << endl;              // 20
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. string + string
        string c = "15", d = "5";
        cout << c + d << endl;              // 155
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. double + double
        double e = 1.5, f = 2.25;
        cout << e + f << endl;              // 3.75
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Teks berisi angka tetap teks
        string g = "Kelas ", h = "12";
        cout << g + h << endl;              // Kelas 12
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Campuran harus dikonversi
        string i = "Umur: ";
        int umur = 17;
        cout << i + to_string(umur) << endl; // Umur: 17
        return 0;
    }
```

## Security and Privacy

Tidak ada dampak khusus terhadap keamanan dan privasi.

## Technical Summary

Materi C++ Numbers and Strings: perbedaan penjumlahan angka dan penyambungan teks.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- Microsoft Learn. (n.d.). *string*. https://learn.microsoft.com/id-id/cpp/standard-library/string?view=msvc-170 
