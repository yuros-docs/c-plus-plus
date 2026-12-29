| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Deque (Double-Ended Queue) |
| group | C++ |
| sorts | 59 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Deque (Double-Ended Queue), mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

---

## General

`deque` (double-ended queue) adalah sequence container pada C++ STL yang mendukung penyisipan dan penghapusan elemen di kedua ujung (`front` dan `back`) serta akses elemen berbasis indeks.

| Aspek | Keterangan |
|---|---|
| Jenis container | Sequence container STL |
| Header | `<deque>` |
| Operasi utama | `push_front()`, `push_back()`, `pop_front()`, `pop_back()`, `at()`, `[]` |

## Attribute

Fungsi dan operasi penting

- `push_front(nilai)`: menambahkan elemen di depan.
- `push_back(nilai)`: menambahkan elemen di belakang.
- `pop_front()`: menghapus elemen paling depan.
- `pop_back()`: menghapus elemen paling belakang.
- `front()` dan `back()`: melihat elemen depan dan belakang.
- `at(indeks)` atau `[indeks]`: mengakses elemen berdasarkan posisi.
- `size()` dan `empty()`: menghitung isi dan memeriksa kekosongan.
- Header: `#include <deque>`.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Deque (Double-Ended Queue)**.

### Contoh 1 — Membuat deque

```cpp
#include <iostream>
#include <deque>
using namespace std;

int main() {
    deque<string> buah = {"Apel", "Jeruk", "Mangga"};
    cout << buah.front() << endl;
    cout << buah.back();
    return 0;
}
```

**Penjelasan:** Deque dibuat dengan tiga data. `front()` menampilkan Apel dan `back()` menampilkan Mangga.

**Output:**
```text
Apel
Mangga
```

### Contoh 2 — Menambah data di depan

```cpp
#include <iostream>
#include <deque>
using namespace std;

int main() {
    deque<int> angka = {20, 30};
    angka.push_front(10);
    for (int x : angka) cout << x << " ";
    return 0;
}
```

**Penjelasan:** Angka 10 dimasukkan di depan sehingga urutannya menjadi 10, 20, 30.

**Output:**
```text
10 20 30
```

### Contoh 3 — Menambah data di belakang

```cpp
#include <iostream>
#include <deque>
using namespace std;

int main() {
    deque<string> nama = {"Ayu", "Bima"};
    nama.push_back("Cici");
    for (string x : nama) cout << x << " ";
    return 0;
}
```

**Penjelasan:** `push_back()` menambahkan Cici setelah Bima.

**Output:**
```text
Ayu Bima Cici
```

### Contoh 4 — Menghapus dari kedua ujung

```cpp
#include <iostream>
#include <deque>
using namespace std;

int main() {
    deque<int> data = {1, 2, 3, 4, 5};
    data.pop_front();
    data.pop_back();
    for (int x : data) cout << x << " ";
    return 0;
}
```

**Penjelasan:** Elemen pertama, yaitu 1, dan elemen terakhir, yaitu 5, dihapus.

**Output:**
```text
2 3 4
```

### Contoh 5 — Mengakses elemen berdasarkan indeks

```cpp
#include <iostream>
#include <deque>
using namespace std;

int main() {
    deque<string> warna = {"Merah", "Hijau", "Biru"};
    cout << warna[1] << endl;
    cout << warna.at(2);
    return 0;
}
```

**Penjelasan:** Indeks dimulai dari 0. Indeks 1 berisi Hijau, sedangkan indeks 2 berisi Biru.

**Output:**
```text
Hijau
Biru
```

## Security and Privacy

Deque (double-ended queue) adalah struktur data yang memungkinkan penambahan dan penghapusan elemen dari bagian depan maupun belakang.

## Technical Summary

Deque merupakan container sequence dalam STL. Operasi yang umum digunakan antara lain `push_front()`, `push_back()`, `pop_front()`, `pop_back()`, `front()`, `back()`, `at()`, `size()`, dan `empty()`. Header: `<deque>`.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: `<deque>`
- Tipe data: ditentukan melalui parameter template, misalnya `deque<int>`.
- Akses: mendukung akses berdasarkan indeks melalui `[]` atau `at()`.

## Compatibility

| Komponen | Status Kompatibilitas | Catatan |
|---|---|---|
| Compiler C++ dengan STL | Didukung | Cocok untuk operasi di kedua ujung |
| Algoritma STL | Didukung | Sesuai dengan tipe data elemen |
| Alternatif `queue` | Pertimbangan | Mendukung indeks dan operasi depan/belakang |

## Reference

W3Schools. (n.d.). *C++ deque*. https://www.w3schools.com/cpp/cpp_deque.asp  
W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/default.asp