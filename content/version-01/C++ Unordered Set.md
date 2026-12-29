| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Unordered Set |
| group | C++ |
| sorts | 63 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Unordered Set, mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

---

## General

`unordered_set` adalah unordered associative container pada C++ STL yang menyimpan elemen unik berbasis hashing tanpa menjamin urutan iterasi.

| Aspek | Keterangan |
|---|---|
| Jenis container | Unordered associative container STL |
| Header | `<unordered_set>` |
| Keunikan & urutan | Elemen unik, urutan tidak dijamin |

## Attribute

Fungsi dan operasi penting

- `insert(nilai)`: memasukkan elemen.
- `erase(nilai)`: menghapus elemen.
- `count(nilai)`: memeriksa keberadaan elemen.
- `find(nilai)`: mencari elemen.
- `size()`: menghitung jumlah elemen.
- `empty()`: memeriksa apakah kosong.
- `clear()`: menghapus seluruh isi.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Unordered Set**.

### Contoh 1 — Membuat unordered_set

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    unordered_set<int> angka = {10, 20, 30};
    cout << angka.size();
    return 0;
}
```

**Penjelasan:** Tiga angka dimasukkan ke unordered set. `size()` menghitung jumlah elemen unik. Urutan angka saat ditampilkan tidak dijamin.

**Output:**
```text
3
```

### Contoh 2 — Menghindari duplikasi

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    unordered_set<string> nama;
    nama.insert("Ayu");
    nama.insert("Bima");
    nama.insert("Ayu");
    cout << nama.size();
    return 0;
}
```

**Penjelasan:** Nama Ayu dimasukkan dua kali, tetapi hanya satu salinan yang disimpan.

**Output:**
```text
2
```

### Contoh 3 — Memeriksa keberadaan elemen

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    unordered_set<int> nomor = {2, 4, 6, 8};
    if (nomor.count(6))
        cout << "Angka 6 tersedia";
    else
        cout << "Angka 6 tidak tersedia";
    return 0;
}
```

**Penjelasan:** `count(6)` memeriksa apakah angka 6 terdapat dalam set.

**Output:**
```text
Angka 6 tersedia
```

### Contoh 4 — Menghapus elemen

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    unordered_set<string> warna = {"Merah", "Hijau", "Biru"};
    warna.erase("Hijau");
    cout << warna.size();
    return 0;
}
```

**Penjelasan:** Elemen Hijau dihapus sehingga jumlah elemen tersisa dua.

**Output:**
```text
2
```

### Contoh 5 — Menampilkan semua elemen

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    unordered_set<string> bahasa = {"C++", "Python", "Java"};
    for (string item : bahasa)
        cout << item << endl;
    return 0;
}
```

**Penjelasan:** Perulangan menampilkan setiap elemen. Perlu diingat, urutan hasil dapat berbeda-beda karena unordered set tidak menjamin urutan.

**Output:**
```text
Python
Java
C++
```

## Security and Privacy

Unordered set adalah container yang menyimpan elemen unik tanpa mengurutkannya. Penyimpanan dan pencarian elemen menggunakan mekanisme hash.

## Technical Summary

`unordered_set` merupakan unordered associative container STL. Operasi pentingnya antara lain `insert()`, `erase()`, `find()`, `count()`, `size()`, dan `empty()`. Header: `<unordered_set>`.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: `<unordered_set>`
- Isi: elemen unik
- Tipe data: harus didukung fungsi hash dan perbandingan kesetaraan.
- Urutan iterasi: tidak dijamin terurut.

## Compatibility

| Komponen | Status Kompatibilitas | Catatan |
|---|---|---|
| Compiler C++ dengan STL | Didukung | Memerlukan fungsi hash & kesetaraan |
| Algoritma STL | Didukung | Sesuai kemampuan iterator |
| Alternatif `set` | Pertimbangan | Gunakan `set` jika elemen harus terurut |

## Reference

W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/default.asp  
W3Schools. (n.d.). *C++ unordered set*. https://www.w3schools.com/cpp/cpp_unordered_set.asp