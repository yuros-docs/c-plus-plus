---
date: 2026-12-28T10:00:00+07:00
title: "C++ String Namespace"
group: "c++"
sorts: 42
terms: "programing"
owner: Aisyah nabilah 
description: "Memakai namespace std atau awalan std"
---

## General

Namespace adalah wadah nama agar nama yang sama tidak saling bentrok. `string`, `cout`, dan `cin` berada di dalam namespace bernama `std`.

## Attribute

**Memakai using namespace std**

Dengan menulis `using namespace std;`, kita bisa langsung menulis `string` dan `cout` tanpa awalan. Cara ini praktis untuk program latihan.

**Memakai awalan std::**

Tanpa baris tersebut, tulis `std::string` dan `std::cout`. Cara ini lebih jelas dan lebih aman untuk program besar.

## Example

### 1

```cpp
    #include <iostream>
    #include <string>
    // Contoh 1: awalan std::
    int main() {
        std::string a = "Halo";
        std::cout << a << std::endl;
    }
```

### 2

```cpp
    #include <iostream>
    #include <string>
    // Contoh 2: seluruh file
    using namespace std;
    int main() {
        string b = "Halo";
        cout << b << endl;
    }
```

### 3

```cpp
    #include <iostream>
    #include <string>
    // Contoh 3: nama tertentu saja
    using std::cout;
    using std::string;
    int main() {
        string c = "Halo";
        cout << c << '\n';
    }
```

### 4

```cpp
    #include <iostream>
    #include <string>
    // Contoh 4: di dalam fungsi saja
    int main() {
        using namespace std;
        string d = "Halo";
        cout << d << endl;
    }
```

### 5

```cpp
    #include <iostream>
    #include <string>
    // Contoh 5: std:: pada input
    int main() {
        std::string e;
        std::getline(std::cin, e);
        std::cout << e;
    }
```

## Security and Privacy

Tidak ada dampak khusus terhadap keamanan dan privasi.

## Technical Summary

Materi C++ String Namespace: memakai namespace std atau awalan std::.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C++11 atau lebih baru | Didukung |
| GCC, Clang, MSVC | Fungsi standar C++ |

## Reference

- W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/
- Petani Kode. (n.d.). *Sintaks Dasar C++*. https://www.petanikode.com/cpp-sintaks/
