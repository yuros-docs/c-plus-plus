| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Iterators (Iterator) |
| group |  |
| sorts | 8 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Iterators (Iterator), mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

## General



## Attribute

Fungsi dan istilah penting

- `begin()`: menunjuk elemen pertama.
- `end()`: menunjuk posisi setelah elemen terakhir, bukan elemen terakhir itu sendiri.
- `++it`: menggeser iterator ke elemen berikutnya.
- `*it`: mengambil nilai pada posisi yang ditunjuk iterator.
- `it->first` dan `it->second`: mengakses key dan value ketika iterator menunjuk elemen map.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Iterators (Iterator)**.

### Contoh 1 — Iterator pada vector

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> angka = {10, 20, 30};
    vector<int>::iterator it;
    for (it = angka.begin(); it != angka.end(); ++it)
        cout << *it << " ";
    return 0;
}
```

**Penjelasan:** Iterator dimulai dari `begin()` dan bergerak sampai sebelum `end()`. Tanda `*` digunakan untuk mengambil nilai yang ditunjuk.

**Output:**
```text
10 20 30
```

### Contoh 2 — Iterator dengan auto

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<string> buku = {"Sejarah", "Sains", "Sastra"};
    for (auto it = buku.begin(); it != buku.end(); ++it)
        cout << *it << endl;
    return 0;
}
```

**Penjelasan:** Kata kunci `auto` membuat compiler menentukan tipe iterator secara otomatis.

**Output:**
```text
Sejarah
Sains
Sastra
```

### Contoh 3 — Iterator pada set

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> nilai = {40, 10, 30, 20};
    for (auto it = nilai.begin(); it != nilai.end(); ++it)
        cout << *it << " ";
    return 0;
}
```

**Penjelasan:** Iterator menelusuri elemen set. Karena set terurut, hasilnya ditampilkan dari nilai terkecil.

**Output:**
```text
10 20 30 40
```

### Contoh 4 — Iterator pada map

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<string, int> umur = {{"Alya", 19}, {"Bima", 20}};
    for (auto it = umur.begin(); it != umur.end(); ++it)
        cout << it->first << " = " << it->second << endl;
    return 0;
}
```

**Penjelasan:** `first` mengakses key berupa nama, sedangkan `second` mengakses value berupa umur.

**Output:**
```text
Alya = 19
Bima = 20
```

### Contoh 5 — Mengubah nilai melalui iterator

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> angka = {1, 2, 3};
    for (auto it = angka.begin(); it != angka.end(); ++it)
        *it = *it * 2;
    for (int x : angka) cout << x << " ";
    return 0;
}
```

**Penjelasan:** Iterator menunjuk setiap elemen dan nilainya dikalikan dua. Setelah perubahan, vector berisi 2, 4, dan 6.

**Output:**
```text
2 4 6
```

## Security and Privacy

Iterator adalah objek yang digunakan untuk menunjuk dan menelusuri elemen dalam container STL, seperti `vector`, `set`, dan `map`. Iterator membantu algoritma mengakses elemen tanpa harus mengetahui cara container menyimpan datanya.

## Technical Summary

Iterator menyediakan operasi seperti `begin()` untuk menunjuk elemen pertama, `end()` untuk posisi setelah elemen terakhir, `++` untuk berpindah, serta `*` untuk mengakses elemen yang ditunjuk. Jenis iterator dan operasi yang didukung bergantung pada container.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: mengikuti container yang digunakan, misalnya `<vector>`, `<set>`, atau `<map>`.
- Fungsi: menelusuri dan mengakses elemen container.
- Batas iterator: `end()` bukan elemen yang dapat dibaca atau di-dereference.

## Compatibility

Iterator dapat digunakan dengan container dan algoritma STL yang sesuai. Tidak semua iterator mendukung operasi yang sama; misalnya, iterator pada beberapa container tidak mendukung penambahan angka atau akses acak. Perhatikan validitas iterator setelah container diubah.

## Reference

- W3Schools — C++ Tutorial: https://www.w3schools.com/cpp/default.asp
- W3Schools — C++ Iterators (Iterator): https://www.w3schools.com/cpp/cpp_iterators.asp
