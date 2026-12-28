| date | 2026-12-28 |
| title | C++ If...Else – Nested if |
| group | If...Else – Nested if |
| sorts | 7 |
| terms | C++ |
| owner | Selina Arissa |
| description | Dokumentasi mengenai penggunaan nested if dalam C++ untuk memeriksa suatu kondisi di dalam pernyataan if lainnya. |

## General

**Nested if** merupakan penggunaan pernyataan `if` di dalam pernyataan `if` lainnya. Nested if memungkinkan program memeriksa suatu kondisi hanya ketika kondisi sebelumnya sudah bernilai `true`.

Dengan nested if, program dapat melakukan pemeriksaan kondisi secara bertingkat. Jika kondisi pertama benar, program akan melanjutkan pemeriksaan kondisi kedua yang berada di dalamnya.

**Sintaks:**

```cpp
if (condition1) {
    // kode jika condition1 bernilai true

    if (condition2) {
        // kode jika condition1 dan condition2 bernilai true
    }
}
```

W3Schools memberikan contoh menggunakan dua variabel, yaitu `x` dengan nilai 15 dan `y` dengan nilai 25. Program pertama memeriksa apakah `x` lebih besar dari 10. Jika benar, program menampilkan pesan dan melanjutkan pemeriksaan apakah `y` lebih besar dari 20.

Karena kedua kondisi bernilai `true`, kedua pesan ditampilkan.

W3Schools juga memberikan contoh kehidupan nyata, yaitu memeriksa apakah seseorang sudah cukup umur untuk memilih dan apakah orang tersebut merupakan warga negara. Program memeriksa umur terlebih dahulu. Jika umur memenuhi syarat, program melanjutkan pemeriksaan status kewarganegaraan.

Nested if dapat digunakan beberapa tingkat, tetapi terlalu banyak tingkatan dapat membuat kode sulit dibaca. Nested if juga dapat digunakan bersama pernyataan `else` dan `else if`.

## Attribute

- `if`: pernyataan untuk memeriksa suatu kondisi.
- `nested if`: penggunaan pernyataan if di dalam pernyataan if lainnya.
- `condition1`: kondisi pertama yang harus bernilai true agar pemeriksaan berikutnya dijalankan.
- `condition2`: kondisi kedua yang diperiksa di dalam blok if pertama.
- `int`: tipe data untuk menyimpan bilangan bulat.
- `bool`: tipe data untuk menyimpan nilai true atau false.
- `x` dan `y`: variabel yang digunakan dalam contoh perbandingan.
- `age`: variabel yang menyimpan umur.
- `isCitizen`: variabel boolean yang menunjukkan status kewarganegaraan.
- `>`: operator perbandingan lebih besar dari.
- `>=`: operator perbandingan lebih besar dari atau sama dengan.
- `cout`: perintah untuk menampilkan keluaran program.
- `{ }`: tanda pembuka dan penutup blok kode.

## Example

Berikut lima contoh penggunaan nested if. Dua contoh pertama mengikuti contoh pada W3Schools, sedangkan tiga contoh berikutnya merupakan variasi penerapan materi.

### code snipet 1

```cpp
int x = 15;
int y = 25;

if (x > 10) {
    cout << "x is greater than 10\n";

    if (y > 20) {
        cout << "y is also greater than 20\n";
    }
}
```

Penjelasan: Program memeriksa apakah `x` lebih besar dari 10. Karena kondisi pertama benar, program menampilkan pesan dan melanjutkan pemeriksaan apakah `y` lebih besar dari 20. Kondisi kedua juga benar sehingga pesan kedua ditampilkan.

Output:
```text
x is greater than 10
y is also greater than 20
```

### code snipet 2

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

Penjelasan: Program memeriksa apakah umur minimal 18 tahun. Karena umur 20 tahun, program melanjutkan pemeriksaan status kewarganegaraan. Variabel `isCitizen` bernilai true sehingga pesan bahwa seseorang dapat memilih ditampilkan.

Output:
```text
Old enough to vote.
And you are a citizen, so you can vote!
```

### code snipet 3

```cpp
int score = 85;

if (score >= 75) {
    cout << "You passed.\n";

    if (score >= 85) {
        cout << "You got a high score.\n";
    }
}
```

Penjelasan: Program memeriksa apakah nilai minimal 75. Karena nilai 85 memenuhi kondisi, program melanjutkan pemeriksaan kedua. Nilai tersebut juga memenuhi kondisi minimal 85 sehingga kedua pesan ditampilkan.

Output:
```text
You passed.
You got a high score.
```

### code snipet 4

```cpp
int number = 20;

if (number > 0) {
    cout << "Positive number.\n";

    if (number % 2 == 0) {
        cout << "Even number.\n";
    }
}
```

Penjelasan: Program memeriksa apakah angka lebih besar dari 0. Jika benar, program melanjutkan pemeriksaan apakah angka habis dibagi 2. Karena angka 20 memenuhi kedua kondisi, kedua pesan ditampilkan.

Output:
```text
Positive number.
Even number.
```

### code snipet 5

```cpp
int age = 19;

if (age >= 18) {
    cout << "You are an adult.\n";

    if (age < 21) {
        cout << "You are under 21 years old.\n";
    }
}
```

Penjelasan: Program memeriksa apakah umur minimal 18 tahun. Jika benar, program melanjutkan pemeriksaan apakah umur masih di bawah 21 tahun. Karena umur 19 memenuhi kedua kondisi, kedua pesan ditampilkan.

Output:
```text
You are an adult.
You are under 21 years old.
```

## Security and Privacy
Tidak ada.

## Technical Summary
Nested if merupakan penggunaan pernyataan if di dalam pernyataan if lainnya. Struktur ini memungkinkan program memeriksa kondisi tambahan setelah kondisi sebelumnya terpenuhi.

## Spesifications
Tidak ada.

## Compability
Tidak ada.

## Reference
W3Schools. (n.d.). C++ nested if. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_conditions_nested.asp