| date | 2026-12-28 |
| title | C++ If...Else |
| group | C++ If...Else – Short Hand If...Else |
| sorts | 6 |
| terms | C++ |
| owner | Selina Arissa |
| description | Dokumentasi mengenai penggunaan ternary operator dalam C++ sebagai bentuk singkat dari pernyataan if...else untuk menentukan hasil berdasarkan suatu kondisi. |

## General

Short Hand If...Else atau disebut juga **ternary operator** merupakan bentuk singkat dari pernyataan `if...else`. Disebut ternary karena menggunakan tiga operand, yaitu kondisi, nilai ketika kondisi benar, dan nilai ketika kondisi salah.

Ternary operator menghasilkan nilai berdasarkan kondisi yang diperiksa. Jika kondisi bernilai `true`, program memilih nilai pertama. Jika kondisi bernilai `false`, program memilih nilai kedua.

Ternary operator dapat digunakan untuk menggantikan beberapa baris kode menjadi satu baris, terutama untuk kondisi `if...else` yang sederhana.

**Sintaks:**

```cpp
variable = (condition) ? expressionTrue : expressionFalse;
```

Keterangan:
- `variable`: variabel untuk menyimpan hasil.
- `condition`: kondisi yang diperiksa.
- `?`: pemisah antara kondisi dan nilai ketika kondisi benar.
- `expressionTrue`: nilai yang dipilih jika kondisi benar.
- `:`: pemisah antara nilai ketika kondisi benar dan salah.
- `expressionFalse`: nilai yang dipilih jika kondisi salah.

W3Schools memberikan contoh menggunakan variabel `time` dengan nilai 20. Program memeriksa apakah waktu kurang dari 18. Karena kondisi tersebut salah, hasil yang dipilih adalah `"Good evening."`.

Hasil ternary operator juga dapat langsung ditampilkan menggunakan `cout` tanpa harus disimpan terlebih dahulu ke dalam variabel.

Selain itu, W3Schools menjelaskan **Nested Ternary**, yaitu penggunaan ternary operator di dalam ternary operator lainnya untuk menangani lebih dari dua kemungkinan hasil. Namun, penggunaan yang terlalu banyak dapat membuat kode lebih sulit dibaca.

## Attribute

- `?`: operator untuk memisahkan kondisi dengan hasil ketika kondisi benar.
- `:`: operator untuk memisahkan hasil ketika kondisi benar dan salah.
- `condition`: kondisi yang akan diperiksa.
- `expressionTrue`: nilai yang digunakan ketika kondisi bernilai true.
- `expressionFalse`: nilai yang digunakan ketika kondisi bernilai false.
- `int`: tipe data untuk menyimpan bilangan bulat.
- `string`: tipe data untuk menyimpan teks.
- `time`: variabel yang menyimpan nilai waktu.
- `result`: variabel untuk menyimpan hasil ternary operator.
- `message`: variabel untuk menyimpan pesan hasil pemeriksaan.
- `<`: operator perbandingan kurang dari.
- `%`: operator modulus untuk mendapatkan sisa pembagian.
- `==`: operator perbandingan sama dengan.
- `cout`: perintah untuk menampilkan keluaran program.

## Example

Berikut lima contoh penggunaan ternary operator. Empat contoh pertama mengikuti contoh pada W3Schools, sedangkan contoh kelima mengikuti latihan pada halaman materi tersebut.

### code snipet 1

```cpp
int time = 20;

if (time < 18) {
    cout << "Good day.";
} else {
    cout << "Good evening.";
}
```

Penjelasan: Contoh ini menunjukkan penggunaan if...else biasa sebagai pembanding sebelum menggunakan ternary operator. Karena nilai `time` adalah 20, kondisi `time < 18` bernilai false sehingga program menampilkan `"Good evening."`.

Output:
```text
Good evening.
```

### code snipet 2

```cpp
int time = 20;
string result = (time < 18) ? "Good day." : "Good evening.";
cout << result;
```

Penjelasan: Program memeriksa apakah `time` kurang dari 18. Karena kondisi bernilai false, program memilih `"Good evening."` dan menyimpannya dalam variabel `result`.

Output:
```text
Good evening.
```

### code snipet 3

```cpp
int time = 20;
cout << ((time < 18) ? "Good day." : "Good evening.");
```

Penjelasan: Ternary operator digunakan langsung di dalam perintah `cout`. Hasil kondisi langsung ditampilkan tanpa perlu menyimpan hasil ke variabel.

Output:
```text
Good evening.
```

### code snipet 4

```cpp
int time = 22;

string message = (time < 12) ? "Good morning."
    : (time < 18) ? "Good afternoon."
    : "Good evening.";

cout << message;
```

Penjelasan: Contoh ini menggunakan Nested Ternary untuk menentukan pesan berdasarkan waktu. Karena nilai `time` adalah 22, kedua kondisi bernilai false sehingga program memilih `"Good evening."`.

Output:
```text
Good evening.
```

### code snipet 5

```cpp
int num = 7;
string result = (num % 2 == 0) ? "Even" : "Odd";
cout << result;
```

Penjelasan: Program memeriksa apakah angka 7 habis dibagi 2 menggunakan operator modulus (`%`). Karena hasil sisanya bukan 0, kondisi bernilai false dan program memilih `"Odd"`.

Output:
```text
Odd
```

## Security and Privacy
Tidak ada 

## Technical Summary
Operator ternary (? :) merupakan bentuk singkat dari if...else. Operator ini menggunakan tiga bagian, yaitu kondisi, nilai ketika kondisi true, dan nilai ketika kondisi false. 

## Spesifications
Tidak ada

## Compability
Tidak ada

## Reference
W3Schools. (n.d.). C++ shorthand if else. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_conditions_shorthand.asp 