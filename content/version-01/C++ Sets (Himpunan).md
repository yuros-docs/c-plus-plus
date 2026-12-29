| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Sets (Himpunan) |
| group | C++ |
| sorts | 60 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Sets (Himpunan), mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

---

## General

`set` adalah associative container pada C++ STL yang menyimpan elemen unik secara terurut berdasarkan aturan perbandingan. Duplikasi nilai otomatis diabaikan.

| Aspek | Keterangan |
|---|---|
| Jenis container | Associative container STL |
| Header | `<set>` |
| Keunikan & urutan | Elemen unik dan tersusun otomatis |

## Attribute

Fungsi dan operasi penting

- `insert(nilai)`: menambahkan elemen.
- `erase(nilai)`: menghapus elemen tertentu.
- `count(nilai)`: memeriksa keberadaan nilai; pada set hasilnya 1 jika ada dan 0 jika tidak.
- `find(nilai)`: mencari elemen dan mengembalikan iterator.
- `size()`: menghitung jumlah elemen.
- `empty()`: memeriksa apakah set kosong.
- `clear()`: menghapus seluruh elemen.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Sets (Himpunan)**.

### Contoh 1 — Membuat set dan menghilangkan duplikat

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> angka = {4, 2, 4, 1, 2};
    for (int x : angka) cout << x << " ";
    return 0;
}
```

**Penjelasan:** Nilai yang sama hanya disimpan satu kali. Set juga menampilkan angka dalam urutan menaik.

**Output:**
```text
1 2 4
```

### Contoh 2 — Menambahkan elemen

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<string> buah = {"Apel", "Jeruk"};
    buah.insert("Mangga");
    for (string x : buah) cout << x << endl;
    return 0;
}
```

**Penjelasan:** `insert()` menambahkan Mangga ke dalam set. Hasil ditampilkan menurut urutan set.

**Output:**
```text
Apel
Jeruk
Mangga
```

### Contoh 3 — Menghapus elemen

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> nilai = {70, 80, 90};
    nilai.erase(80);
    for (int x : nilai) cout << x << " ";
    return 0;
}
```

**Penjelasan:** `erase(80)` menghapus nilai 80 dari set.

**Output:**
```text
70 90
```

### Contoh 4 — Memeriksa apakah data tersedia

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<string> jurusan = {"Ilmu Perpustakaan", "Sosiologi"};
    cout << jurusan.count("Sosiologi") << endl;
    cout << jurusan.count("Hukum");
    return 0;
}
```

**Penjelasan:** Sosiologi ditemukan sehingga hasilnya 1. Hukum tidak ditemukan sehingga hasilnya 0.

**Output:**
```text
1
0
```

### Contoh 5 — Menghitung jumlah data

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> nomor = {10, 20, 30, 40};
    cout << "Jumlah elemen: " << nomor.size();
    return 0;
}
```

**Penjelasan:** `size()` menghitung jumlah elemen unik yang tersimpan.

**Output:**
```text
Jumlah elemen: 4
```

## Security and Privacy

Set adalah container yang menyimpan elemen unik, sehingga nilai yang sama tidak disimpan lebih dari satu kali. Elemen pada `set` tersusun secara terurut berdasarkan aturan perbandingan.

## Technical Summary

`set` merupakan associative container STL. Operasi pentingnya meliputi `insert()`, `erase()`, `find()`, `count()`, `size()`, dan `empty()`. Header: `<set>`.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: `<set>`
- Isi: elemen unik dan tersusun
- Tipe data: ditentukan melalui parameter template, misalnya `set<int>`.

## Compatibility

| Komponen | Status Kompatibilitas | Catatan |
|---|---|---|
| Compiler C++ dengan STL | Didukung | Memerlukan operator pembanding yang valid |
| Algoritma STL | Didukung | Sesuai dengan iterator `set` |
| Alternatif `unordered_set` | Pertimbangan | Gunakan jika urutan tidak diperlukan |

## Reference

W3Schools. (n.d.). *C++ sets*. https://www.w3schools.com/cpp/cpp_sets.asp  
W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/default.asp