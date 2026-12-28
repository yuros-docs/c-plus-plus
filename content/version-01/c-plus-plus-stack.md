| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Stacks (Tumpukan) |
| group |  |
| sorts | 1 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Stacks (Tumpukan), mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

## General

### A. Pengertian

`stack` adalah struktur data yang menyimpan beberapa elemen dengan aturan **LIFO (Last In, First Out)**. Artinya, data yang terakhir dimasukkan akan menjadi data pertama yang dikeluarkan. Cara kerjanya dapat dibayangkan seperti tumpukan piring: piring yang terakhir diletakkan di bagian paling atas akan diambil terlebih dahulu.

Stack termasuk bagian dari Standard Template Library (STL) C++. Elemen stack hanya dapat diakses dari bagian paling atas. Kita tidak dapat mengambil elemen berdasarkan nomor indeks seperti pada `vector`.

### B. Fungsi dan operasi penting

- `push(nilai)`: menambahkan elemen ke bagian atas stack.
- `pop()`: menghapus elemen paling atas. Fungsi ini tidak mengembalikan nilai yang dihapus.
- `top()`: melihat atau mengubah elemen paling atas.
- `size()`: mengetahui jumlah elemen.
- `empty()`: memeriksa apakah stack kosong. Hasilnya `true` jika kosong dan `false` jika berisi.
- Header yang diperlukan: `#include <stack>`.

### C. Cara kerja

Misalnya stack berisi angka 10, 20, lalu 30. Angka 30 berada di posisi paling atas. Ketika `pop()` dipanggil, angka 30 dihapus sehingga angka 20 menjadi elemen paling atas.

## Attribute

Fungsi dan operasi penting

- `push(nilai)`: menambahkan elemen ke bagian atas stack.
- `pop()`: menghapus elemen paling atas. Fungsi ini tidak mengembalikan nilai yang dihapus.
- `top()`: melihat atau mengubah elemen paling atas.
- `size()`: mengetahui jumlah elemen.
- `empty()`: memeriksa apakah stack kosong. Hasilnya `true` jika kosong dan `false` jika berisi.
- Header yang diperlukan: `#include <stack>`.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Stacks (Tumpukan)**.

### Contoh 1 — Membuat stack dan menambahkan data

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> angka;
    angka.push(10);
    angka.push(20);
    angka.push(30);
    cout << angka.top();
    return 0;
}
```

**Penjelasan:** Program membuat stack bertipe bilangan bulat, kemudian memasukkan tiga angka. `top()` menampilkan angka yang terakhir dimasukkan.

**Output:**
```text
30
```

### Contoh 2 — Menghapus elemen teratas

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<string> buku;
    buku.push("Sejarah");
    buku.push("Komputer");
    buku.push("Sastra");
    buku.pop();
    cout << buku.top();
    return 0;
}
```

**Penjelasan:** `pop()` menghapus `"Sastra"`, sehingga elemen teratas berikutnya adalah `"Komputer"`.

**Output:**
```text
Komputer
```

### Contoh 3 — Mengetahui jumlah elemen

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> nilai;
    nilai.push(80);
    nilai.push(90);
    nilai.push(75);
    cout << "Jumlah data: " << nilai.size();
    return 0;
}
```

**Penjelasan:** `size()` menghitung banyaknya elemen yang masih tersimpan di stack.

**Output:**
```text
Jumlah data: 3
```

### Contoh 4 — Memeriksa stack kosong

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> data;
    cout << boolalpha << data.empty() << endl;
    data.push(5);
    cout << boolalpha << data.empty();
    return 0;
}
```

**Penjelasan:** Pada awalnya stack kosong sehingga hasilnya `true`. Setelah angka 5 dimasukkan, hasilnya menjadi `false`. `boolalpha` menampilkan kata `true` atau `false`.

**Output:**
```text
true
false
```

### Contoh 5 — Mengambil semua isi stack

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> nomor;
    nomor.push(1);
    nomor.push(2);
    nomor.push(3);

    while (!nomor.empty()) {
        cout << nomor.top() << " ";
        nomor.pop();
    }
    return 0;
}
```

**Penjelasan:** Perulangan berjalan selama stack belum kosong. Setiap putaran menampilkan elemen teratas lalu menghapusnya. Karena aturan LIFO, urutannya terbalik dari urutan pemasukan.

**Output:**
```text
3 2 1
```

## Security and Privacy

Stack menyimpan elemen dengan prinsip LIFO. Data terakhir yang dimasukkan akan menjadi data pertama yang dikeluarkan.

## Technical Summary

Stack merupakan container adaptor STL yang menggunakan container lain sebagai penyimpanan. Operasi utamanya adalah `push()`, `pop()`, `top()`, `size()`, dan `empty()`. Header: `<stack>`.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: `<stack>`
- Tipe data: ditentukan melalui parameter template, misalnya `stack<int>` atau `stack<string>`.
- Aturan akses: elemen hanya diakses dari bagian teratas.

## Compatibility

Stack tersedia pada compiler C++ yang mendukung STL, seperti GCC, Clang, dan Microsoft Visual C++. Dapat digunakan bersama tipe data dan container pendukung yang sesuai. Tidak menyediakan akses indeks seperti `vector`.

## Reference

- W3Schools — C++ Tutorial: https://www.w3schools.com/cpp/default.asp
- W3Schools — C++ Stacks (Tumpukan): https://www.w3schools.com/cpp/cpp_stacks.asp