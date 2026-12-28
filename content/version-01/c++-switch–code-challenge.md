| date | 2026-12-28 |
| title | C++ Switch  |
| group | C++ Switch – Code Challenge |
| sorts | 12 |
| terms | C++ |
| owner | Selina Arissa |
| description | Materi ini berisi latihan pemrograman C++ untuk menerapkan switch statement dalam menentukan pilihan pesanan berdasarkan nilai yang dimasukkan. |

## General

Switch Code Challenge merupakan latihan untuk menguji pemahaman mengenai penggunaan switch statement dalam C++. Pada tantangan ini, pengguna diminta memperbaiki kode program yang belum lengkap agar dapat menampilkan pesanan pelanggan dengan benar.

Permasalahan yang diberikan adalah membuat program pemesanan minuman. Terdapat dua pilihan, yaitu Coffee dan Tea. Program menggunakan variabel `choice` untuk menyimpan nomor pilihan pelanggan, kemudian nilai tersebut diperiksa menggunakan switch.

Beberapa bagian yang harus dilengkapi adalah nilai variabel choice, ekspresi pada switch, nomor pada setiap case, serta pemindahan pesan "Invalid choice" ke bagian default.

## Attribute

- `#include <iostream>` : Library untuk menggunakan fitur input dan output dalam C++.
- `using namespace std` : Memungkinkan penggunaan elemen standar C++ tanpa menuliskan awalan `std::`.
- `int` : Tipe data untuk menyimpan bilangan bulat.
- `main()` : Fungsi utama yang menjadi titik awal eksekusi program.
- `choice` : Variabel untuk menyimpan nomor pilihan minuman pelanggan.
- `switch` : Pernyataan untuk memilih blok kode berdasarkan nilai variabel.
- `case` : Menentukan nilai pilihan yang akan dibandingkan dengan nilai switch.
- `break` : Menghentikan eksekusi switch setelah pilihan yang sesuai dijalankan.
- `default` : Menjalankan kode apabila tidak ada case yang sesuai.
- `cout` : Perintah untuk menampilkan output ke layar.
- `return 0` : Menandakan program selesai dijalankan dengan normal.
- `;` : Tanda untuk mengakhiri pernyataan dalam C++.
- `{ }` : Kurung kurawal untuk membatasi blok kode.

## Example

Contoh berikut mengikuti tantangan dari W3Schools yang berjudul Fix Customer Order. Program harus diperbaiki agar pilihan Coffee dan Tea dapat dikenali oleh switch serta menampilkan pesan yang sesuai.

### code snipet 1

```cpp
#include <iostream>
using namespace std;

int main() {
  int choice = 1;

  // 1 = Coffee
  // 2 = Tea

  switch (choice) {
    case 1:
      cout << "You ordered Coffee";
      break;

    case 2:
      cout << "You ordered Tea";
      break;

    default:
      cout << "Invalid choice";
  }

  return 0;
}
````

Penjelasan:

Ini merupakan solusi dari tantangan W3Schools. Variabel `choice` diisi dengan nilai 1, yang berarti pelanggan memilih Coffee. Nilai tersebut diperiksa oleh switch dan cocok dengan case 1. Program kemudian menampilkan pesan pesanan Coffee.

Output:

```text
You ordered Coffee
```

### code snipet 2

```cpp
#include <iostream>
using namespace std;

int main() {
  int choice = 2;

  // 1 = Coffee
  // 2 = Tea

  switch (choice) {
    case 1:
      cout << "You ordered Coffee";
      break;

    case 2:
      cout << "You ordered Tea";
      break;

    default:
      cout << "Invalid choice";
  }

  return 0;
}
```

Penjelasan:

Contoh ini menggunakan nilai `choice` sebesar 2. Karena nilai tersebut sesuai dengan case 2, program menampilkan bahwa pelanggan memesan Tea.

Output:

```text
You ordered Tea
```

### code snipet 3

```cpp
#include <iostream>
using namespace std;

int main() {
  int choice = 3;

  switch (choice) {
    case 1:
      cout << "You ordered Coffee";
      break;

    case 2:
      cout << "You ordered Tea";
      break;

    default:
      cout << "Invalid choice";
  }

  return 0;
}
```

Penjelasan:

Variabel `choice` berisi angka 3, sedangkan pilihan yang tersedia hanya 1 dan 2. Karena tidak ada case yang sesuai, program menjalankan bagian default dan menampilkan pesan bahwa pilihan tidak valid.

Output:

```text
Invalid choice
```

### code snipet 4

```cpp
#include <iostream>
using namespace std;

int main() {
  int choice = 1;

  switch (choice) {
    case 1:
      cout << "You ordered Coffee";
      break;

    case 2:
      cout << "You ordered Tea";
      break;

    default:
      cout << "Invalid choice";
  }

  return 0;
}
```

Penjelasan:

Contoh ini kembali menggunakan pilihan 1 untuk memesan Coffee. Ketika nilai `choice` sesuai dengan case 1, program menjalankan perintah pada case tersebut. Keyword break memastikan program tidak melanjutkan eksekusi ke case berikutnya.

Output:

```text
You ordered Coffee
```

### code snipet 5

```cpp
#include <iostream>
using namespace std;

int main() {
  int choice = 5;

  switch (choice) {
    case 1:
      cout << "You ordered Coffee";
      break;

    case 2:
      cout << "You ordered Tea";
      break;

    default:
      cout << "Invalid choice";
  }

  return 0;
}
```

Penjelasan:

Contoh ini menggunakan angka 5 yang tidak termasuk dalam pilihan menu. Karena tidak ada case yang cocok, program menjalankan default dan menampilkan pesan "Invalid choice".

Output:

```text
Invalid choice
```

### Security and Privacy
Tidak ada.

### Technical Summary
Switch Code Challenge melatih penggunaan switch, case, break, dan default dalam program pemesanan minuman. Program memeriksa nomor pilihan pelanggan dan menampilkan pesanan yang sesuai. Jika nomor pilihan tidak tersedia, program menampilkan pesan bahwa pilihan tidak valid.

### Spesifications
Tidak ada.

### Compability
Tidak ada.

### Reference
W3Schools. (n.d.). C++ switch code challenge. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_challenges_switch.asp