| Field | Value |
|---|---|
| date | 2026-12-27 |
| title | C++ Namespaces (Ruang Nama) |
| group | C++  |
| sorts | 66 |
| terms | programming |
| owner | Muhammad Abdul Aziz |
| description | Dokumentasi materi C++ Namespaces (Ruang Nama), mencakup pengertian, konsep utama, atribut penting, dan contoh penerapan dalam C++. |

---

## General

Namespace adalah ruang lingkup bernama untuk mengelompokkan identifier (variabel, fungsi, kelas) agar tidak terjadi benturan nama, terutama pada proyek besar atau integrasi pustaka.

| Aspek | Keterangan |
|---|---|
| Kata kunci | `namespace` |
| Operator akses | `::` (scope resolution) |
| Deklarasi singkat | `using namespace ...` / `using ...::...` |

## Attribute

Cara menggunakan namespace

- Membuat namespace dengan kata kunci `namespace`.
- Mengakses anggota namespace dengan operator ruang lingkup `::`.
- Menggunakan `using namespace nama;` agar anggota namespace dapat dipanggil tanpa menuliskan nama namespace berulang kali.
- Menggunakan `using nama::anggota;` jika hanya ingin mengambil anggota tertentu.

## Example

Berikut lima potongan kode untuk memperlihatkan penerapan konsep **C++ Namespaces (Ruang Nama)**.

### Contoh 1 — Mengakses anggota dengan operator `::`

```cpp
#include <iostream>
using namespace std;

namespace kampus {
    string nama = "UIN Jakarta";
}

int main() {
    cout << kampus::nama;
    return 0;
}
```

**Penjelasan:** Variabel `nama` berada di dalam namespace `kampus`. Operator `::` digunakan untuk mengaksesnya.

**Output:**
```text
UIN Jakarta
```

### Contoh 2 — Menggunakan dua namespace dengan nama variabel sama

```cpp
#include <iostream>
using namespace std;

namespace pertama {
    int nilai = 80;
}

namespace kedua {
    int nilai = 95;
}

int main() {
    cout << pertama::nilai << endl;
    cout << kedua::nilai;
    return 0;
}
```

**Penjelasan:** Kedua namespace memiliki variabel bernama `nilai`, tetapi keduanya tidak bertabrakan karena berada di ruang nama berbeda.

**Output:**
```text
80
95
```

### Contoh 3 — Menggunakan `using namespace`

```cpp
#include <iostream>
using namespace std;

namespace salam {
    void sapa() {
        cout << "Selamat belajar C++";
    }
}

int main() {
    using namespace salam;
    sapa();
    return 0;
}
```

**Penjelasan:** Setelah `using namespace salam;`, fungsi `sapa()` dapat dipanggil tanpa awalan `salam::`.

**Output:**
```text
Selamat belajar C++
```

### Contoh 4 — Mengambil satu anggota namespace

```cpp
#include <iostream>
using namespace std;

namespace data {
    int jumlah = 25;
    int tahun = 2026;
}

int main() {
    using data::jumlah;
    cout << jumlah;
    return 0;
}
```

**Penjelasan:** `using data::jumlah;` hanya memperkenalkan anggota `jumlah`, bukan seluruh isi namespace `data`.

**Output:**
```text
25
```

### Contoh 5 — Namespace yang berisi fungsi dan variabel

```cpp
#include <iostream>
using namespace std;

namespace matematika {
    int tambah(int a, int b) {
        return a + b;
    }

    int kali(int a, int b) {
        return a * b;
    }
}

int main() {
    cout << matematika::tambah(4, 3) << endl;
    cout << matematika::kali(4, 3);
    return 0;
}
```

**Penjelasan:** Namespace `matematika` mengelompokkan dua fungsi. Keduanya dipanggil menggunakan nama namespace dan operator `::`.

**Output:**
```text
7
12
```

## Security and Privacy

Namespace adalah ruang lingkup bernama yang digunakan untuk mengelompokkan fungsi, variabel, dan kelas serta mencegah benturan nama dalam program.

## Technical Summary

Namespace dibuat menggunakan kata kunci `namespace`. Anggota namespace dapat diakses dengan operator cakupan `::`, misalnya `std::cout`. Program juga dapat memakai deklarasi `using` untuk mempersingkat penulisan, tetapi penggunaannya perlu dibatasi agar tidak menimbulkan konflik nama.

## Specifications

- Bahasa: C++
- Kata kunci: `namespace`
- Operator akses: `::`
- Standar: fitur dasar namespace tersedia sejak C++98.
- Penggunaan: mengelompokkan identifier dan mengurangi konflik nama.

## Compatibility

| Komponen | Status Kompatibilitas | Catatan |
|---|---|---|
| Compiler C++ modern (GCC, Clang, MSVC) | Didukung | Fitur dasar tersedia sejak C++98 |
| Pustaka standar & pihak ketiga | Didukung | Gunakan penamaan konsisten untuk hindari konflik |

## Reference

W3Schools. (n.d.). *C++ namespaces*. https://www.w3schools.com/cpp/cpp_namespaces.asp  
W3Schools. (n.d.). *C++ tutorial*. https://www.w3schools.com/cpp/default.asp