---
date: 2026-12-2824T10:00:00+07:00
title: "C++ String Concatenation"
group: "c++"
sorts: 36
terms: "programing"
owner: Aisyah Nabilah
description: "Cara menyambung teks"
---

## General

Penggabungan string (concatenation) adalah menyambung dua teks atau lebih menjadi satu. Cara ini sering dipakai, misalnya untuk menyatukan nama depan dan nama belakang. Spasi tidak ditambahkan secara otomatis, jadi harus ditulis sendiri.

## Attribute

**Memakai operator + dan +=**

Operator `+` menghasilkan teks baru tanpa mengubah teks asal. Operator `+=` menempelkan teks ke ujung variabel yang sudah ada, sehingga isi variabel itu berubah. Dua teks di dalam petik tidak bisa langsung dijumlahkan, jadi minimal salah satunya harus variabel `string`.

**Memakai fungsi append()**

Fungsi `append()` juga menambahkan teks ke ujung string, contohnya `web.append(".id");`. Hasilnya sama seperti memakai `+=`.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 1. Operator +
        string depan = "Siti", belakang = "Aminah";
        cout << depan + " " + belakang << endl;   // Siti Aminah
        return 0;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 2. Operator +=
        string kalimat = "Saya";
        kalimat += " belajar C++";
        cout << kalimat << endl;                  // Saya belajar C++
        return 0;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 3. append()
        string web = "kode";
        web.append(".id");
        cout << web << endl;                      // kode.id
        return 0;
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 4. Menambah satu karakter
        string tanya = "Apa";
        tanya += '?';
        cout << tanya << endl;                    // Apa?
        return 0;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
        // 5. Mengulang karakter
        string seru = "Hore";
        seru.append(3, '!');
        cout << seru << endl;                     // Hore!!!
        return 0;
    }
```

## Security and Privacy

Tidak ada dampak khusus terhadap keamanan dan privasi.

## Technical Summary

Materi C++ String Concatenation: cara menyambung teks.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- Duniailkom. (n.d.). *Cara Menyambung String*. https://www.duniailkom.com/tutorial-belajar-cpp-cara-menyambung-string/

 
