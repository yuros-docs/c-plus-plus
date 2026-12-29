| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Queues (Antrean) |
| group | C++ |
| sorts | 58 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Queues (Antrean), mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

---

## General

`queue` adalah container adaptor pada C++ STL yang menerapkan aturan **FIFO (First In, First Out)**—elemen pertama yang masuk akan keluar lebih dahulu. Akses elemen tidak menggunakan indeks, melainkan melalui ujung depan (`front()`) dan belakang (`back()`).

| Aspek | Keterangan |
|---|---|
| Prinsip kerja | FIFO (First In, First Out) |
| Header | `<queue>` |
| Operasi utama | `push()`, `pop()`, `front()`, `back()`, `size()`, `empty()` |

## Attribute

Fungsi dan operasi penting

- `push(nilai)`: menambahkan data di bagian belakang antrean.
- `pop()`: menghapus data paling depan.
- `front()`: melihat elemen paling depan.
- `back()`: melihat elemen paling belakang.
- `size()`: menghitung jumlah elemen.
- `empty()`: memeriksa apakah antrean kosong.
- Header: `#include <queue>`.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Queues (Antrean)**.

### Contoh 1 — Membuat antrean

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<string> antrean;
    antrean.push("Andi");
    antrean.push("Budi");
    antrean.push("Citra");
    cout << antrean.front();
    return 0;
}
```

**Penjelasan:** Tiga nama dimasukkan ke antrean. `front()` menampilkan orang yang berada paling depan.

**Output:**
```text
Andi
```

### Contoh 2 — Menghapus data paling depan

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<int> nomor;
    nomor.push(101);
    nomor.push(102);
    nomor.push(103);
    nomor.pop();
    cout << nomor.front();
    return 0;
}
```

**Penjelasan:** Nomor 101 dihapus karena berada paling depan. Nomor 102 menjadi elemen pertama.

**Output:**
```text
102
```

### Contoh 3 — Melihat elemen belakang

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<string> kota;
    kota.push("Jakarta");
    kota.push("Bandung");
    kota.push("Bogor");
    cout << kota.back();
    return 0;
}
```

**Penjelasan:** `back()` mengambil informasi elemen yang terakhir dimasukkan, yaitu Bogor.

**Output:**
```text
Bogor
```

### Contoh 4 — Menghitung jumlah antrean

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<string> pelanggan;
    pelanggan.push("Rina");
    pelanggan.push("Doni");
    pelanggan.push("Salsa");
    cout << pelanggan.size();
    return 0;
}
```

**Penjelasan:** `size()` menghasilkan jumlah data yang masih ada dalam antrean.

**Output:**
```text
3
```

### Contoh 5 — Melayani antrean sampai habis

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<string> layanan;
    layanan.push("Pelanggan 1");
    layanan.push("Pelanggan 2");
    layanan.push("Pelanggan 3");

    while (!layanan.empty()) {
        cout << "Melayani " << layanan.front() << endl;
        layanan.pop();
    }
    return 0;
}
```

**Penjelasan:** Program memproses orang yang berada di depan, kemudian menghapusnya. Proses berulang sampai antrean kosong.

**Output:**
```text
Melayani Pelanggan 1
Melayani Pelanggan 2
Melayani Pelanggan 3
```

## Security and Privacy

Queue menyimpan elemen dengan prinsip FIFO (First In, First Out). Elemen yang masuk lebih dahulu akan menjadi elemen yang keluar lebih dahulu, seperti antrean.

## Technical Summary

Queue merupakan container adaptor STL. Operasi utamanya meliputi `push()` untuk menambah data, `pop()` untuk menghapus data terdepan, `front()` untuk melihat data terdepan, `back()` untuk melihat data terakhir, serta `size()` dan `empty()`. Header: `<queue>`.

## Specifications

- Bahasa: C++
- Pustaka: Standard Template Library (STL)
- Header: `<queue>`
- Tipe data: ditentukan melalui parameter template, misalnya `queue<int>`.
- Pola pemrosesan: FIFO.

## Compatibility

| Komponen | Status Kompatibilitas | Catatan |
|---|---|---|
| Compiler C++ (GCC, Clang, MSVC) | Didukung | Memerlukan dukungan STL standar |
| Akses indeks (`[]`) | Tidak didukung | Gunakan `front()` dan `back()` |
| Container dasar | Didukung | Sesuai persyaratan adaptor `queue` |

## Reference

W3Schools. (n.d.). *C++ queues*. https://www.w3schools.com/cpp/cpp_queues.asp  
W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/default.asp