| date  | 2026-12-28  |
| title | C++ If...Else  |
| group | C++ If...Else – Code Challenge  |
| sorts | 10  |
| terms | C++ |
| owner | Selina Arissa |
| description | Materi ini berisi latihan pemrograman C++ untuk menerapkan pernyataan if dan else dalam menentukan keputusan berdasarkan kondisi tertentu. |

## General

Code Challenge merupakan latihan pemrograman yang digunakan untuk menguji pemahaman tentang materi yang telah dipelajari. Pada bagian If...Else Code Challenge, pengguna diminta menyelesaikan sebuah program dengan menggunakan pernyataan if dan else.

Tantangan pada materi ini adalah membuat program yang menentukan apakah seseorang diperbolehkan masuk berdasarkan usianya. Program harus memiliki variabel bertipe int bernama age, kemudian memeriksa apakah usia tersebut sudah mencapai 18 tahun atau lebih menggunakan operator >=.

Jika kondisi terpenuhi, program menampilkan pesan "Allowed". Sebaliknya, jika kondisi tidak terpenuhi, program menampilkan pesan "Not allowed".

## Attribute

- `#include <iostream>` : Library untuk menggunakan fitur input dan output dalam C++.
- `using namespace std` : Digunakan agar dapat menggunakan elemen standar C++ tanpa menuliskan awalan `std::`.
- `int` : Tipe data untuk menyimpan bilangan bulat.
- `age` : Variabel untuk menyimpan usia seseorang.
- `if` : Pernyataan untuk menjalankan kode apabila kondisi bernilai true.
- `else` : Pernyataan untuk menjalankan kode apabila kondisi pada if bernilai false.
- `>=` : Operator perbandingan untuk memeriksa apakah suatu nilai lebih besar atau sama dengan nilai lainnya.
- `cout` : Perintah untuk menampilkan output ke layar.
- `return 0` : Menandakan bahwa program selesai dijalankan dengan normal.
- `main()` : Fungsi utama yang menjadi titik awal eksekusi program.

## Example

Contoh berikut mengikuti tantangan dari W3Schools. Program harus dilengkapi dengan variabel usia dan pernyataan if...else untuk menentukan apakah seseorang diperbolehkan masuk.

### code snipet 1

```cpp
#include <iostream>
using namespace std;

int main() {
  int age = 20;

  if (age >= 18) {
    cout << "Allowed";
  } else {
    cout << "Not allowed";
  }

  return 0;
}
````

Penjelasan:

Program menyimpan usia 20 pada variabel `age`. Selanjutnya, program memeriksa apakah usia tersebut lebih besar atau sama dengan 18. Karena kondisi terpenuhi, program menampilkan pesan "Allowed".

Output:

```text
Allowed
```

### code snipet 2

```cpp
#include <iostream>
using namespace std;

int main() {
  int age = 16;

  if (age >= 18) {
    cout << "Allowed";
  } else {
    cout << "Not allowed";
  }

  return 0;
}
```

Penjelasan:

Contoh ini merupakan variasi dari tantangan dengan usia 16 tahun. Karena usia belum mencapai 18 tahun, kondisi bernilai false sehingga program menjalankan bagian else.

Output:

```text
Not allowed
```

### code snipet 3

```cpp
#include <iostream>
using namespace std;

int main() {
  int age = 18;

  if (age >= 18) {
    cout << "Allowed";
  } else {
    cout << "Not allowed";
  }

  return 0;
}
```

Penjelasan:

Program memeriksa usia tepat 18 tahun. Karena operator yang digunakan adalah `>=`, usia yang sama dengan 18 tetap memenuhi kondisi sehingga program menampilkan "Allowed".

Output:

```text
Allowed
```

### code snipet 4

```cpp
#include <iostream>
using namespace std;

int main() {
  int age = 17;

  if (age >= 18) {
    cout << "Allowed";
  } else {
    cout << "Not allowed";
  }

  return 0;
}
```

Penjelasan:

Program menggunakan usia 17 tahun. Nilai tersebut masih lebih kecil dari 18, sehingga kondisi pada if tidak terpenuhi dan program menjalankan perintah pada else.

Output:

```text
Not allowed
```

### code snipet 5

```cpp
#include <iostream>
using namespace std;

int main() {
  int age = 25;

  if (age >= 18) {
    cout << "Allowed";
  } else {
    cout << "Not allowed";
  }

  return 0;
}
```

Penjelasan:
Program menggunakan usia 25 tahun. Karena usia tersebut lebih besar dari 18, kondisi bernilai true dan program menampilkan pesan "Allowed".

Output:

```text
Allowed
```

### Security and Privacy
Tidak ada.

### Technical Summary
If...Else Code Challenge melatih penggunaan variabel, operator perbandingan, serta pernyataan if dan else. Program menentukan hasil berdasarkan kondisi usia, yaitu menampilkan "Allowed" jika usia minimal 18 tahun dan "Not allowed" jika usia kurang dari 18 tahun.

### Spesifications
Tidak ada.

### Compability
Tidak ada.

### Reference
W3Schools. (n.d.). C++ conditions code challenge. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_challenges_conditions.asp