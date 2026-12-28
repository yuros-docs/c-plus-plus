| date | 2026-12-28 |
| title | C++ If...Else  |
| group | C++ If...Else – Real-Life Examples |
| sorts | 9 |
| terms | C++ |
| owner | Selina Arissa |
| description | Materi ini membahas penerapan pernyataan if, else, dan else if dalam contoh kehidupan sehari-hari menggunakan bahasa pemrograman C++. |

## General

Real-Life Examples merupakan contoh penerapan pernyataan kondisi dalam C++ untuk menyelesaikan permasalahan yang sering ditemukan dalam kehidupan sehari-hari. Pernyataan if, else, dan else if digunakan agar program dapat mengambil keputusan berdasarkan kondisi tertentu.

Pada materi ini, contoh penerapannya meliputi pemeriksaan kode pintu, menentukan bilangan positif atau negatif, menentukan kelayakan seseorang untuk memilih, memeriksa status kewarganegaraan, menentukan bilangan genap atau ganjil, serta memeriksa suhu.

Dengan menggunakan pernyataan kondisi, program dapat memberikan hasil atau tindakan yang berbeda sesuai dengan nilai yang dimasukkan.

## Attribute

- `if` : Memeriksa kondisi. Jika kondisi bernilai true, kode di dalam blok if dijalankan.
- `else` : Menjalankan kode apabila kondisi pada if bernilai false.
- `else if` : Memeriksa kondisi tambahan apabila kondisi sebelumnya bernilai false.
- `int` : Tipe data untuk menyimpan bilangan bulat.
- `bool` : Tipe data untuk menyimpan nilai true atau false.
- `doorCode` : Variabel untuk menyimpan kode pintu yang dimasukkan.
- `myNum` : Variabel untuk menyimpan bilangan yang akan diperiksa.
- `myAge` : Variabel untuk menyimpan usia seseorang.
- `votingAge` : Variabel untuk menyimpan batas usia minimum untuk memilih.
- `isCitizen` : Variabel boolean untuk menunjukkan status kewarganegaraan.
- `temperature` : Variabel untuk menyimpan nilai suhu.
- `==` : Operator perbandingan untuk memeriksa apakah dua nilai sama.
- `>` : Operator untuk memeriksa apakah suatu nilai lebih besar dari nilai lainnya.
- `<` : Operator untuk memeriksa apakah suatu nilai lebih kecil dari nilai lainnya.
- `>=` : Operator untuk memeriksa apakah suatu nilai lebih besar atau sama dengan nilai lainnya.
- `%` : Operator modulus untuk mendapatkan sisa hasil pembagian.
- `cout` : Perintah untuk menampilkan output ke layar.
- `\n` : Karakter untuk membuat baris baru pada output.

## Example

Contoh berikut menunjukkan penerapan pernyataan kondisi dalam berbagai situasi kehidupan sehari-hari. Setiap contoh menggunakan kondisi yang berbeda untuk menentukan hasil yang akan ditampilkan oleh program.

### code snipet 1

```cpp
int doorCode = 1337;

if (doorCode == 1337) {
  cout << "Correct code.\nThe door is now open.\n";
} else {
  cout << "Wrong code.\nThe door remains closed.\n";
}
````

Penjelasan:

Program memeriksa apakah kode pintu yang tersimpan pada variabel `doorCode` sama dengan 1337. Jika kode sesuai, program menampilkan pesan bahwa pintu terbuka. Jika tidak sesuai, program menampilkan pesan bahwa pintu tetap tertutup.

Output:

```text
Correct code.
The door is now open.
```

### code snipet 2

```cpp
int myNum = 10;

if (myNum > 0) {
  cout << "The value is a positive number.\n";
} else if (myNum < 0) {
  cout << "The value is a negative number.\n";
} else {
  cout << "The value is 0.\n";
}
```

Penjelasan:

Program memeriksa nilai pada variabel `myNum`. Jika nilainya lebih besar dari 0, program menyatakan bahwa bilangan tersebut positif. Jika lebih kecil dari 0, program menyatakan bahwa bilangan tersebut negatif. Jika kedua kondisi tidak terpenuhi, berarti nilainya adalah 0.

Output:

```text
The value is a positive number.
```

### code snipet 3

```cpp
int myAge = 25;
int votingAge = 18;

if (myAge >= votingAge) {
  cout << "Old enough to vote!\n";
} else {
  cout << "Not old enough to vote.\n";
}
```

Penjelasan:

Program memeriksa apakah usia seseorang sudah memenuhi batas minimum untuk memilih. Variabel `myAge` berisi usia 25 tahun, sedangkan `votingAge` berisi batas usia 18 tahun. Karena usia seseorang lebih besar dari batas tersebut, program menampilkan bahwa orang tersebut sudah cukup umur untuk memilih.

Output:

```text
Old enough to vote!
```

### code snipet 4

```cpp
int age = 20;
bool isCitizen = true;

if (age >= 18) {
  cout << "Old enough to vote.\n";

  if (isCitizen) {
    cout << "And you are a citizen, so you can vote!\n";
  } else {
    cout << "But you must be a citizen to vote.\n";
  }
} else {
  cout << "Not old enough to vote.\n";
}
```

Penjelasan:

Program menggunakan nested if, yaitu pernyataan if yang berada di dalam pernyataan if lainnya. Pertama, program memeriksa apakah usia seseorang sudah mencapai 18 tahun. Setelah itu, program memeriksa apakah orang tersebut merupakan warga negara. Karena kedua kondisi terpenuhi, program menyatakan bahwa orang tersebut dapat memilih.

Output:

```text
Old enough to vote.
And you are a citizen, so you can vote!
```

### code snipet 5

```cpp
int myNum = 5;

if (myNum % 2 == 0) {
  cout << myNum << " is even.\n";
} else {
  cout << myNum << " is odd.\n";
}
```

Penjelasan:

Program menentukan apakah suatu bilangan termasuk genap atau ganjil dengan menggunakan operator modulus (`%`). Jika bilangan dibagi 2 menghasilkan sisa 0, maka bilangan tersebut genap. Jika sisanya bukan 0, maka bilangan tersebut ganjil. Karena 5 dibagi 2 menghasilkan sisa 1, program menampilkan bahwa bilangan tersebut ganjil.

Output:

```text
5 is odd.
```

### Security and Privacy
Tidak ada.

### Technical Summary
Pernyataan kondisi dalam C++ dapat diterapkan untuk menyelesaikan berbagai permasalahan sederhana. Penggunaan if, else, dan else if memungkinkan program menentukan tindakan berdasarkan kondisi yang terpenuhi. Nested if juga dapat digunakan ketika suatu keputusan membutuhkan pemeriksaan kondisi tambahan.

### Spesifications
Tidak ada.

### Compability
Tidak ada.

### Reference
W3Schools. (n.d.). C++ if else examples. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_conditions_reallife.asp