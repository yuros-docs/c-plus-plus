| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Maps (Peta Key-Value) |
| group | C++ |
| sorts | 61 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Maps (Peta Key-Value), mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

---

## General

`map` adalah associative container pada C++ STL yang menyimpan pasangan `key` dan `value` dengan `key` unik yang diurutkan secara otomatis.

| Aspek | Keterangan |
|---|---|
| Jenis container | Associative container STL |
| Header | `<map>` |
| Struktur data | Pasangan `key`-`value` terurut berdasarkan `key` |

## Attribute

Fungsi dan operasi penting

- `map<tipe_key, tipe_value> nama;`: membuat map.
- `nama[key] = value`: menambah atau mengubah pasangan data.
- `at(key)`: mengambil nilai berdasarkan kunci.
- `insert({key, value})`: memasukkan pasangan.
- `erase(key)`: menghapus pasangan berdasarkan kunci.
- `count(key)`: memeriksa apakah key tersedia.
- `size()`: menghitung pasangan data.
- `clear()`: menghapus seluruh pasangan.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Maps (Peta Key-Value)**.

### Contoh 1 — Membuat map

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<string, int> umur = {
        {"Andi", 20},
        {"Budi", 21},
        {"Citra", 19}
    };
    cout << umur["Budi"];
    return 0;
}
```

**Penjelasan:** Nama menjadi key dan umur menjadi value. Program mengambil nilai yang berpasangan dengan key Budi.

**Output:**
```text
21
```

### Contoh 2 — Menambahkan pasangan data

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<string, string> ibuKota;
    ibuKota["Indonesia"] = "Jakarta";
    ibuKota["Jepang"] = "Tokyo";
    cout << ibuKota["Jepang"];
    return 0;
}
```

**Penjelasan:** Operator `[]` membuat pasangan key dan value. Program menampilkan ibu kota yang terkait dengan Jepang.

**Output:**
```text
Tokyo
```

### Contoh 3 — Mengubah value

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<string, int> stok;
    stok["Pensil"] = 10;
    stok["Pensil"] = 25;
    cout << stok["Pensil"];
    return 0;
}
```

**Penjelasan:** Key Pensil sudah ada. Penugasan kedua mengganti nilai stok dari 10 menjadi 25, bukan membuat key baru.

**Output:**
```text
25
```

### Contoh 4 — Menghapus pasangan

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<int, string> mahasiswa = {
        {1, "Alya"}, {2, "Rafi"}, {3, "Nina"}
    };
    mahasiswa.erase(2);
    for (auto data : mahasiswa)
        cout << data.first << ": " << data.second << endl;
    return 0;
}
```

**Penjelasan:** `erase(2)` menghapus pasangan dengan key 2. `first` menunjukkan key dan `second` menunjukkan value.

**Output:**
```text
1: Alya
3: Nina
```

### Contoh 5 — Menelusuri seluruh isi map

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<string, int> nilai = {
        {"Alya", 90}, {"Bima", 85}, {"Citra", 95}
    };
    for (auto data : nilai) {
        cout << data.first << " mendapat " << data.second << endl;
    }
    return 0;
}
```

**Penjelasan:** Perulangan membaca setiap pasangan key-value. Karena map terurut berdasarkan key, nama ditampilkan menurut urutan key.

**Output:**
```text
Alya mendapat 90
Bima mendapat 85
Citra mendapat 95
```

## Security and Privacy

Map menyimpan data dalam bentuk pasangan key dan value. Setiap key bersifat unik dan digunakan untuk menemukan value yang terkait. Elemen map tersusun berdasarkan key.

## Technical Summary

`map` merupakan associative container STL. Operasi yang umum digunakan adalah `insert()`, `[]`, `at()`, `erase()`, `find()`, `size()`, dan `empty()`. Header: `<map>`.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: `<map>`
- Bentuk data: pasangan key-value
- Key: unik dan tersusun berdasarkan aturan perbandingan.

## Compatibility

| Komponen | Status Kompatibilitas | Catatan |
|---|---|---|
| Compiler C++ dengan STL | Didukung | Memerlukan aturan perbandingan `key` |
| Algoritma STL | Didukung | Sesuai pasangan `first`/`second` |
| Alternatif `unordered_map` | Pertimbangan | Cocok bila urutan `key` tidak dibutuhkan |

## Reference

W3Schools. (n.d.). *C++ maps*. https://www.w3schools.com/cpp/cpp_maps.asp  
W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/default.asp