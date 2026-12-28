| date | 2026-12-28 |
| title | C++ Booleans |
| group | C++ Booleans Real-Life Example |
| sorts | 1 |
| terms | C++ |
| owner | Selina Arissa |
| description | Contoh penggunaan Boolean untuk menentukan apakah seseorang sudah memenuhi batas usia untuk memilih. |

## General

Boolean dapat digunakan dalam contoh kehidupan nyata untuk mengetahui apakah seseorang sudah cukup umur untuk memberikan suara dalam pemilihan (voting).
Pada contoh pertama, digunakan operator perbandingan `>=` untuk memeriksa apakah usia seseorang (`myAge`) lebih besar dari atau sama dengan batas usia untuk memilih (`votingAge`), yaitu 18 tahun.

Kode yang digunakan:

```cpp
int myAge = 25;
int votingAge = 18;
cout << (myAge >= votingAge);
```

Hasil perbandingan tersebut adalah `1` (true), yang berarti seseorang berusia 25 tahun sudah memenuhi batas usia untuk memilih.

Pada contoh kedua, kode tersebut dikembangkan dengan menggunakan pernyataan `if...else`, sehingga program dapat menjalankan tindakan yang berbeda berdasarkan hasil perbandingan.
Jika `myAge` lebih besar dari atau sama dengan `18`, program menampilkan pesan "Old enough to vote!". Sebaliknya, jika kondisi tidak terpenuhi, program menampilkan pesan "Not old enough to vote.".

Kode yang digunakan:

```cpp
int myAge = 25;
int votingAge = 18;

if (myAge >= votingAge) {
    cout << "Old enough to vote!";
} else {
    cout << "Not old enough to vote.";
}
```

Hasilnya adalah "Old enough to vote!" karena usia yang dimiliki memenuhi batas usia yang ditentukan.

Boolean merupakan dasar dari semua perbandingan dan kondisi dalam C++.

## Attributes

- `int`: Tipe data untuk menyimpan bilangan bulat.
- `myAge`: Variabel yang menyimpan usia seseorang.
- `votingAge`: Variabel yang menyimpan batas usia untuk memilih.
- `>=`: Operator perbandingan lebih besar dari atau sama dengan.
- `cout`: Digunakan untuk menampilkan hasil ke layar.
- `if`: Pernyataan untuk memeriksa kondisi.
- `else`: Pernyataan alternatif ketika kondisi tidak terpenuhi.

## Example

### Code Snippet 1

Membandingkan usia seseorang dengan batas usia memilih menggunakan operator `>=`.

```cpp
int myAge = 25;
int votingAge = 18;

cout << (myAge >= votingAge);
```

Output:
```text
1
```

### Code Snippet 2

Membandingkan usia yang sama dengan batas usia memilih.

```cpp
int myAge = 18;
int votingAge = 18;

cout << (myAge >= votingAge);
```

Output:
```text
1
```

### Code Snippet 3

Membandingkan usia yang belum memenuhi batas usia memilih.

```cpp
int myAge = 16;
int votingAge = 18;

cout << (myAge >= votingAge);
```

Output:
```text
0
```

### Code Snippet 4

Menggunakan `if...else` untuk menampilkan pesan jika usia sudah memenuhi batas usia memilih.

```cpp
int myAge = 25;
int votingAge = 18;

if (myAge >= votingAge) {
    cout << "Old enough to vote!";
} else {
    cout << "Not old enough to vote.";
}
```

Output:
```text
Old enough to vote!
```

### Code Snippet 5

Menggunakan `if...else` untuk menampilkan pesan jika usia belum memenuhi batas usia memilih.

```cpp
int myAge = 16;
int votingAge = 18;

if (myAge >= votingAge) {
    cout << "Old enough to vote!";
} else {
    cout << "Not old enough to vote.";
}
```

Output:
```text
Not old enough to vote.
```

## Security and Privacy
Tidak ada

## Technical Summary
Boolean merupakan tipe data yang hanya memiliki dua nilai, yaitu true dan false. Tipe data ini digunakan untuk merepresentasikan kondisi dan membantu program menentukan keputusan berdasarkan nilai logika.

## Specifications
Tidak ada

## Compatibility
Tidak ada

## Reference
W3Schools. (n.d.). C++ booleans. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_booleans.asp