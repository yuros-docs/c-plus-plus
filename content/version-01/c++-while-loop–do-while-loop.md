| date | 2026-12-28 |
| title | C++ While Loop |
| group | C++ While Loop – Do/While Loop |
| sorts | 14 |
| terms | C++ |
| owner | Selina Arissa |
| description | Materi ini membahas penggunaan do/while loop dalam C++ untuk menjalankan blok kode minimal satu kali sebelum kondisi diperiksa. |

## General

Do/while loop adalah salah satu jenis perulangan dalam C++ yang digunakan untuk menjalankan blok kode secara berulang selama kondisi bernilai true. Do/while merupakan variasi dari while loop, tetapi memiliki perbedaan pada urutan pemeriksaan kondisinya.

Pada while loop, kondisi diperiksa terlebih dahulu sebelum blok kode dijalankan. Sementara itu, pada do/while loop, blok kode dijalankan terlebih dahulu, kemudian kondisi diperiksa. Hal ini membuat do/while loop selalu menjalankan kode minimal satu kali, meskipun kondisi sejak awal bernilai false.

Sintaks dasar do/while loop:

```cpp
do {
  // code block to be executed
}
while (condition);
````

Bagian do digunakan untuk memulai blok kode yang akan dijalankan. Setelah blok kode selesai, while memeriksa kondisi untuk menentukan apakah perulangan akan diulang kembali atau dihentikan.

Pada do/while loop, tanda titik koma (`;`) setelah kondisi while wajib dituliskan. Selain itu, variabel yang digunakan dalam kondisi perlu mengalami perubahan agar perulangan dapat berhenti dan tidak menjadi infinite loop.

### Attribute

`do` : Keyword untuk memulai blok kode yang akan dijalankan terlebih dahulu sebelum kondisi diperiksa.
`while` : Keyword untuk memeriksa kondisi dan menentukan apakah perulangan dilanjutkan.
`condition` : Kondisi yang menentukan apakah perulangan akan dijalankan kembali.
`int` : Tipe data untuk menyimpan bilangan bulat.
`i` : Variabel penghitung yang digunakan untuk mengontrol jumlah perulangan.
`number` : Variabel untuk menyimpan angka yang dimasukkan pengguna.
`cout` : Perintah untuk menampilkan output ke layar.
`cin` : Perintah untuk menerima input dari pengguna.
`++` : Operator increment untuk menambah nilai variabel sebanyak 1.
`<` : Operator perbandingan untuk memeriksa apakah suatu nilai lebih kecil dari nilai lainnya.
`>` : Operator perbandingan untuk memeriksa apakah suatu nilai lebih besar dari nilai lainnya.
`\n` : Karakter untuk membuat baris baru pada output.
`;` : Tanda untuk mengakhiri pernyataan, termasuk setelah kondisi while pada do/while loop.
`{ }` : Kurung kurawal untuk membatasi blok kode perulangan.

### Example

Contoh berikut menunjukkan penggunaan do/while loop untuk mencetak angka, menjalankan perulangan ketika kondisi awal bernilai false, serta meminta input dari pengguna.

### code snipet 1

```cpp
int i = 0;

do {
  cout << i << "\n";
  i++;
}
while (i < 5);
```

Penjelasan:

Variabel `i` dimulai dari angka 0. Program menjalankan blok kode terlebih dahulu dengan menampilkan nilai `i`, kemudian menambah nilainya sebanyak 1. Setelah itu, kondisi `i < 5` diperiksa. Selama kondisi bernilai true, perulangan akan terus dijalankan. Ketika nilai mencapai 5, perulangan berhenti.

Output:

```text
0
1
2
3
4
```

### code snipet 2

```cpp
int i = 10;

do {
  cout << "i is " << i << "\n";
  i++;
}
while (i < 5);
```

Penjelasan:

Variabel `i` dimulai dari angka 10, sedangkan kondisi yang digunakan adalah `i < 5`. Kondisi tersebut sebenarnya sudah bernilai false sejak awal. Namun, karena menggunakan do/while, blok kode tetap dijalankan satu kali sebelum kondisi diperiksa. Setelah itu, perulangan berhenti.

Output:

```text
i is 10
```

### code snipet 3

```cpp
int number;

do {
  cout << "Enter a positive number: ";
  cin >> number;
}
while (number > 0);
```

Penjelasan:

Program meminta pengguna memasukkan angka. Perintah tersebut akan dijalankan terlebih dahulu, kemudian program memeriksa apakah angka yang dimasukkan lebih besar dari 0. Jika angka masih positif, program akan meminta input kembali. Jika pengguna memasukkan 0 atau angka negatif, perulangan berhenti.

Output (contoh input):

```text
Enter a positive number: 5
Enter a positive number: 3
Enter a positive number: 0
```

### code snipet 4

```cpp
int i = 1;

do {
  cout << i << "\n";
  i++;
}
while (i <= 3);
```

Penjelasan:

Contoh ini merupakan variasi untuk memperlihatkan penggunaan do/while dalam mencetak angka dari 1 sampai 3. Program menampilkan nilai `i`, kemudian menambah nilainya sebanyak 1. Perulangan akan berhenti ketika nilai `i` lebih besar dari 3.

Output:

```text
1
2
3
```

### code snipet 5

```cpp
int i = 5;

do {
  cout << "Number: " << i << "\n";
  i--;
}
while (i > 0);
```

Penjelasan:

Program melakukan hitung mundur dari angka 5 sampai 1. Variabel `i` dikurangi 1 setiap kali perulangan berlangsung menggunakan operator decrement (`--`). Ketika nilai `i` mencapai 0, kondisi `i > 0` bernilai false sehingga perulangan berhenti.

Output:

```text
Number: 5
Number: 4
Number: 3
Number: 2
Number: 1
```

### Security and Privacy
Tidak ada.

### Technical Summary
Do/while loop merupakan perulangan yang menjalankan blok kode terlebih dahulu sebelum memeriksa kondisi. Perulangan ini selalu berjalan minimal satu kali, meskipun kondisi awal bernilai false. Jika kondisi bernilai true, perulangan akan diulang kembali. Jika kondisi bernilai false, perulangan berhenti.

### Spesifications
Tidak ada.

### Compability
Tidak ada.

### Reference

W3Schools – C++ Do/While Loop: [https://www.w3schools.com/CPP/cpp_do_while_loop.asp](https://www.w3schools.com/CPP/cpp_do_while_loop.asp?utm_source=chatgpt.com)