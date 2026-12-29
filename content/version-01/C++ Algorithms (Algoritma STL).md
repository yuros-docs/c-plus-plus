| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Algorithms (Algoritma STL) |
| group | C++  |
| sorts | 65 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Algorithms (Algoritma STL), mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

---

## General

Algoritma STL menyediakan fungsi generik berbasis rentang iterator (`begin`, `end`) untuk mengolah data, seperti mengurutkan, membalik, mencari, dan menghitung elemen.

| Aspek | Keterangan |
|---|---|
| Header utama | `<algorithm>` |
| Masukan umum | Rentang iterator |
| Contoh fungsi | `sort()`, `reverse()`, `find()`, `count()`, `max_element()`, `min_element()` |

## Attribute

Fungsi yang sering digunakan

- `sort(begin, end)`: mengurutkan elemen secara menaik.
- `reverse(begin, end)`: membalik urutan elemen.
- `find(begin, end, nilai)`: mencari nilai dan mengembalikan iterator ke posisi yang ditemukan; jika tidak ada, hasilnya `end()`.
- `count(begin, end, nilai)`: menghitung jumlah kemunculan nilai.
- `max_element(begin, end)`: menemukan iterator ke nilai terbesar.
- `min_element(begin, end)`: menemukan iterator ke nilai terkecil.
- `binary_search(begin, end, nilai)`: mencari nilai pada rentang yang sudah terurut.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Algorithms (Algoritma STL)**.

### Contoh 1 — Mengurutkan data

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> angka = {5, 2, 8, 1, 3};
    sort(angka.begin(), angka.end());
    for (int x : angka) cout << x << " ";
    return 0;
}
```

**Penjelasan:** `sort()` mengurutkan data dari nilai terkecil ke terbesar.

**Output:**
```text
1 2 3 5 8
```

### Contoh 2 — Membalik urutan

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> angka = {1, 2, 3, 4};
    reverse(angka.begin(), angka.end());
    for (int x : angka) cout << x << " ";
    return 0;
}
```

**Penjelasan:** `reverse()` membalik urutan elemen sehingga elemen terakhir menjadi pertama.

**Output:**
```text
4 3 2 1
```

### Contoh 3 — Mencari elemen

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<string> nama = {"Ayu", "Budi", "Citra"};
    auto hasil = find(nama.begin(), nama.end(), "Budi");
    if (hasil != nama.end())
        cout << "Nama ditemukan";
    else
        cout << "Nama tidak ditemukan";
    return 0;
}
```

**Penjelasan:** `find()` mencari Budi. Jika iterator hasil tidak sama dengan `end()`, berarti data ditemukan.

**Output:**
```text
Nama ditemukan
```

### Contoh 4 — Menghitung kemunculan nilai

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> nilai = {80, 90, 80, 70, 80};
    cout << count(nilai.begin(), nilai.end(), 80);
    return 0;
}
```

**Penjelasan:** `count()` menghitung berapa kali angka 80 muncul dalam vector.

**Output:**
```text
3
```

### Contoh 5 — Mencari nilai terbesar dan terkecil

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> nilai = {75, 90, 65, 85};
    cout << "Terbesar: " << *max_element(nilai.begin(), nilai.end()) << endl;
    cout << "Terkecil: " << *min_element(nilai.begin(), nilai.end());
    return 0;
}
```

**Penjelasan:** `max_element()` dan `min_element()` menghasilkan iterator. Tanda `*` digunakan untuk mengambil nilai yang ditunjuk.

**Output:**
```text
Terbesar: 90
Terkecil: 65
```

## Security and Privacy

Algoritma STL adalah kumpulan fungsi siap pakai untuk mengolah data dalam container, misalnya mencari, mengurutkan, membalik, dan menghitung elemen.

## Technical Summary

Algoritma STL umumnya bekerja menggunakan rentang iterator, biasanya dari `begin()` sampai `end()`. Contohnya `sort()`, `find()`, `count()`, `reverse()`, `max_element()`, dan `min_element()`. Header utama: `<algorithm>`.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: `<algorithm>`
- Masukan umum: rentang iterator
- Persyaratan: operasi algoritma harus sesuai dengan kemampuan iterator dan aturan tipe data.

## Compatibility

| Komponen | Status Kompatibilitas | Catatan |
|---|---|---|
| Container STL | Bergantung iterator | `sort()` butuh random-access iterator (`vector`) |
| `list` / `set` | Terbatas | Tidak langsung cocok untuk semua algoritma |

## Reference

W3Schools. (n.d.). *C++ algorithms*. https://www.w3schools.com/cpp/cpp_algorithms.asp  
W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/default.asp