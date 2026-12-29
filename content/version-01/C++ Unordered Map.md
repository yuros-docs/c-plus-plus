| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Unordered Map |
| group | C++ |
| sorts | 62 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Unordered Map, mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

---

## General

`unordered_map` menyimpan pasangan `key` dan `value` menggunakan hash table tanpa menjamin urutan elemen. Umumnya cepat untuk akses, penyisipan, dan penghapusan pada kasus rata-rata.

| Aspek | Keterangan |
|---|---|
| Jenis container | Unordered associative container STL |
| Header | `<unordered_map>` |
| Perbedaan utama | Tidak mengurutkan `key` seperti `map` |

## Attribute

Perbedaan map dan unordered_map

- `map`: pasangan data diurutkan berdasarkan key.
- `unordered_map`: pasangan data tidak diurutkan.
- Keduanya menggunakan key unik.
- `unordered_map` umumnya memiliki waktu operasi rata-rata yang cepat, tetapi urutan elemen tidak dijamin.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Unordered Map**.

### Contoh 1 — Membuat unordered_map

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
    unordered_map<string, int> umur = {
        {"Andi", 20}, {"Budi", 21}, {"Citra", 19}
    };
    cout << umur["Andi"];
    return 0;
}
```

**Penjelasan:** Data disimpan sebagai pasangan nama dan umur. Key Andi digunakan untuk mengambil value 20.

**Output:**
```text
20
```

### Contoh 2 — Menambahkan data

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
    unordered_map<string, int> stok;
    stok["Buku"] = 12;
    stok["Pulpen"] = 30;
    cout << stok["Pulpen"];
    return 0;
}
```

**Penjelasan:** Dua pasangan data ditambahkan menggunakan operator `[]`. Program menampilkan stok Pulpen.

**Output:**
```text
30
```

### Contoh 3 — Mengubah nilai berdasarkan key

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
    unordered_map<string, int> nilai;
    nilai["Matematika"] = 80;
    nilai["Matematika"] = 95;
    cout << nilai.at("Matematika");
    return 0;
}
```

**Penjelasan:** Nilai untuk key Matematika diperbarui menjadi 95. `at()` digunakan untuk mengakses nilai yang sudah tersedia.

**Output:**
```text
95
```

### Contoh 4 — Memeriksa key

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
    unordered_map<int, string> kode = {
        {101, "Buku"}, {102, "Pensil"}
    };
    if (kode.count(101) > 0)
        cout << "Kode ditemukan";
    else
        cout << "Kode tidak ditemukan";
    return 0;
}
```

**Penjelasan:** `count(101)` menghasilkan nilai lebih dari nol jika key 101 ada.

**Output:**
```text
Kode ditemukan
```

### Contoh 5 — Menghapus data

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
    unordered_map<string, int> jumlah;
    jumlah["Merah"] = 5;
    jumlah["Biru"] = 8;
    jumlah.erase("Merah");
    cout << jumlah.size();
    return 0;
}
```

**Penjelasan:** Data dengan key Merah dihapus. Tersisa satu pasangan, yaitu Biru.

**Output:**
```text
1
```

## Security and Privacy

Unordered map menyimpan pasangan key dan value dengan key yang unik. Berbeda dari `map`, elemen tidak disusun berdasarkan urutan key, melainkan dikelola menggunakan mekanisme hash.

## Technical Summary

`unordered_map` merupakan unordered associative container STL. Operasi utamanya meliputi `insert()`, `[]`, `at()`, `erase()`, `find()`, `count()`, `size()`, dan `empty()`. Header: `<unordered_map>`.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: `<unordered_map>`
- Bentuk data: pasangan key-value
- Key: unik dan memerlukan fungsi hash serta kesetaraan yang sesuai.
- Urutan iterasi: tidak dijamin terurut.

## Compatibility

| Komponen | Status Kompatibilitas | Catatan |
|---|---|---|
| Compiler C++ dengan STL | Didukung | Tipe `key` harus mendukung hash & kesetaraan |
| Urutan terjamin | Tidak didukung | Gunakan `map` bila urutan `key` wajib |
| Algoritma STL | Didukung | Sesuai dengan iterator yang tersedia |

## Reference

W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/default.asp  
W3Schools. (n.d.). *C++ unordered map*. https://www.w3schools.com/cpp/cpp_unordered_map.asp