| date | 2026-12-28 |
| title | C++ Booleans |
| group | C++ Booleans – Code Challenge |
| sorts | 2 |
| terms | C++ |
| owner | Selina Arissa |
| description | Tantangan pemrograman Boolean untuk memeriksa apakah usia memenuhi batas usia minimum menggunakan operator perbandingan. |

## General

Booleans Code Challenge merupakan latihan untuk menguji pemahaman tentang penggunaan Boolean dalam bahasa pemrograman C++.
Pada tantangan ini, pengguna diminta untuk menyelesaikan beberapa langkah di dalam fungsi `main()`.
Langkah pertama adalah mendeklarasikan dua variabel bertipe `int` dengan nama `age` dan `minAge`.
Langkah kedua adalah memberikan nilai pada kedua variabel tersebut.
Langkah ketiga adalah menggunakan `cout` untuk menampilkan hasil perbandingan `age >= minAge`.
Operator `>=` digunakan untuk memeriksa apakah nilai `age` lebih besar dari atau sama dengan nilai `minAge`.
W3Schools memberikan contoh penyelesaian dengan nilai `age = 20` dan `minAge = 18`. Karena 20 lebih besar dari 18, hasil perbandingannya adalah `1` (true).

## Attributes

- `#include <iostream>`: Library untuk menggunakan input dan output.
- `using namespace std`: Digunakan agar elemen dari namespace `std` dapat digunakan tanpa menuliskan awalan `std::`.
- `int`: Tipe data untuk menyimpan bilangan bulat.
- `main()`: Fungsi utama tempat instruksi program dijalankan.
- `age`: Variabel yang menyimpan nilai usia.
- `minAge`: Variabel yang menyimpan batas usia minimum.
- `cout`: Digunakan untuk menampilkan hasil ke layar.
- `>=`: Operator perbandingan lebih besar dari atau sama dengan.
- `return 0`: Menandakan program selesai dijalankan.

## Example

### Code Snippet 1

Mendeklarasikan variabel `age` dan `minAge`, kemudian menampilkan hasil perbandingan keduanya. Contoh ini mengikuti solusi yang diberikan W3Schools.

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 20;
    int minAge = 18;

    cout << (age >= minAge);

    return 0;
}
```

Output:
```text
1
```

### Code Snippet 2

Membandingkan usia yang sama dengan batas usia minimum.

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 18;
    int minAge = 18;

    cout << (age >= minAge);

    return 0;
}
```

Output:
```text
1
```

### Code Snippet 3

Membandingkan usia yang lebih kecil dari batas usia minimum.

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 16;
    int minAge = 18;

    cout << (age >= minAge);

    return 0;
}
```

Output:
```text
0
```

### Code Snippet 4

Membandingkan usia yang lebih besar dari batas usia minimum.

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 25;
    int minAge = 18;

    cout << (age >= minAge);

    return 0;
}
```

Output:
```text
1
```

### Code Snippet 5

Membandingkan usia dengan batas minimum yang berbeda.

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 20;
    int minAge = 21;

    cout << (age >= minAge);

    return 0;
}
```

Output:
```text
0
```

## Security and Privacy
Tidak ada

## Technical Summary
Boolean digunakan untuk menyimpan hasil kondisi logika. Nilainya dapat diperiksa menggunakan pernyataan if dan else untuk menentukan output program. 

## Specifications
Tidak ada

## Compatibility
Tidak ada

## Reference
W3Schools. (n.d.). C++ booleans code challenge. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_challenges_booleans.asp