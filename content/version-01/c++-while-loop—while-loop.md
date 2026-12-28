| date | 2026-12-28 |
| title | C++ While Loop |
| group | C++ While Loop — While Loop |
| sorts | 13 |
| terms | C++ |
| owner | Selina Arissa |
| description | Materi ini membahas penggunaan while loop dalam C++ untuk menjalankan blok kode secara berulang selama kondisi yang ditentukan bernilai true. |

## General

While loop adalah perulangan dalam C++ yang digunakan untuk menjalankan suatu blok kode secara berulang selama kondisi yang ditentukan masih bernilai true. Perulangan akan berhenti ketika kondisi berubah menjadi false.

While loop biasanya digunakan ketika jumlah pengulangan belum diketahui secara pasti. Program akan terus menjalankan perintah di dalam loop selama kondisi masih terpenuhi.

Sintaks dasar while loop:

```cpp
while (condition) {
  // code block to be executed
}
````

Pada penggunaan while loop, terdapat tiga hal penting, yaitu kondisi sebagai penentu apakah perulangan dilanjutkan, blok kode yang dijalankan berulang kali, dan perubahan nilai variabel agar perulangan dapat berhenti.

Contohnya, variabel `i` dimulai dari 0 dan program akan terus mencetak nilainya selama `i` kurang dari 5. Setelah setiap perulangan, nilai `i` ditambah 1 menggunakan operator `i++`.

Jika variabel yang digunakan dalam kondisi tidak mengalami perubahan, perulangan dapat berjalan terus-menerus atau disebut infinite loop.

### Attribute

`while` : Keyword untuk memulai perulangan selama kondisi bernilai true.
`condition` : Kondisi yang diperiksa sebelum blok kode dijalankan.
`int` : Tipe data untuk menyimpan bilangan bulat.
`i` : Variabel penghitung yang digunakan untuk mengontrol jumlah perulangan.
`countdown` : Variabel yang digunakan untuk menghitung mundur.
`<` : Operator perbandingan untuk memeriksa apakah nilai di sebelah kiri lebih kecil dari nilai di sebelah kanan.
`>` : Operator perbandingan untuk memeriksa apakah nilai di sebelah kiri lebih besar dari nilai di sebelah kanan.
`<=` : Operator untuk memeriksa apakah suatu nilai lebih kecil atau sama dengan nilai lainnya.
`++` : Operator increment untuk menambah nilai variabel sebanyak 1.
`--` : Operator decrement untuk mengurangi nilai variabel sebanyak 1.
`+=` : Operator penugasan untuk menambahkan nilai ke variabel.
`cout` : Perintah untuk menampilkan output ke layar.
`\n` : Karakter untuk membuat baris baru pada output.
`{ }` : Kurung kurawal untuk membatasi blok kode perulangan.

### Example

Contoh berikut menunjukkan penggunaan while loop untuk mencetak angka secara berurutan, menghitung mundur, dan menjalankan perulangan berdasarkan kondisi tertentu.

### code snipet 1

```cpp
int i = 0;

while (i < 5) {
  cout << i << "\n";
  i++;
}
```

Penjelasan:

Variabel `i` dimulai dari angka 0. Selama nilai `i` masih kurang dari 5, program akan menampilkan nilai tersebut. Setelah setiap perulangan, nilai `i` bertambah 1. Ketika nilai mencapai 5, kondisi menjadi false sehingga perulangan berhenti.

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
int countdown = 3;

while (countdown > 0) {
  cout << countdown << "\n";
  countdown--;
}

cout << "Happy New Year!!\n";
```

Penjelasan:

Program melakukan hitung mundur dimulai dari angka 3. Selama nilai `countdown` lebih besar dari 0, program menampilkan angka tersebut kemudian mengurangi nilainya sebanyak 1. Setelah mencapai 0, perulangan berhenti dan program menampilkan pesan Happy New Year!!

Output:

```text
3
2
1
Happy New Year!!
```

### code snipet 3

```cpp
int i = 0;

while (i <= 10) {
  cout << i << "\n";
  i += 2;
}
```

Penjelasan:

Program dimulai dengan nilai `i` sebesar 0. Selama nilai `i` kurang dari atau sama dengan 10, program menampilkan angka tersebut. Operator `i += 2` digunakan untuk menambah nilai variabel sebanyak 2 setiap kali perulangan berlangsung. Dengan demikian, program hanya menampilkan bilangan genap dari 0 sampai 10.

Output:

```text
0
2
4
6
8
10
```

### code snipet 4

```cpp
int numbers = 12345;
int revNumbers = 0;

while (numbers) {
  revNumbers = revNumbers * 10 + numbers % 10;
  numbers /= 10;
}

cout << "Reversed numbers: " << revNumbers << "\n";
```

Penjelasan:

Program digunakan untuk membalik urutan angka dari suatu bilangan. Variabel `numbers` menyimpan angka awal 12345, sedangkan `revNumbers` digunakan untuk menyimpan hasil pembalikan.

Di dalam perulangan, operator `% 10` mengambil angka terakhir dari bilangan. Angka tersebut kemudian dimasukkan ke `revNumbers`. Selanjutnya, `numbers /= 10` menghilangkan angka terakhir dari bilangan awal. Proses berulang sampai nilai `numbers` menjadi 0.

Output:

```text
Reversed numbers: 54321
```

### code snipet 5

```cpp
int dice = 1;

while (dice <= 6) {
  if (dice < 6) {
    cout << "No Yatzy\n";
  } else {
    cout << "Yatzy!\n";
  }

  dice = dice + 1;
}
```

Penjelasan:

Program menggabungkan while loop dengan pernyataan if dan else untuk menggambarkan permainan Yatzy. Variabel `dice` dimulai dari 1 dan terus bertambah sampai 6.

Selama nilai dadu kurang dari 6, program menampilkan "No Yatzy". Ketika nilai dadu mencapai 6, program menampilkan "Yatzy!". Setelah itu, perulangan berhenti karena kondisi `dice <= 6` tidak lagi terpenuhi.

Output:

```text
No Yatzy
No Yatzy
No Yatzy
No Yatzy
No Yatzy
Yatzy!
```

### Security and Privacy
Tidak ada.

### Technical Summary
While loop digunakan untuk menjalankan perintah secara berulang selama kondisi bernilai true. Perulangan dapat dikontrol menggunakan variabel penghitung, operator increment, decrement, atau perubahan nilai lainnya. Jika kondisi menjadi false, perulangan akan berhenti. Perubahan nilai variabel harus diperhatikan agar program tidak mengalami infinite loop.

### Spesifications
Tidak ada.

### Compability
Tidak ada.

### Reference
W3Schools. (n.d.). C++ do while loop. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_do_while_loop.asp