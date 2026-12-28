| date | 2026-12-28 |
| title | C++ Switch  |
| group | C++ Switch — Switch |
| sorts | 11 |
| terms | C++ |
| owner | Selina Arissa |
| description | Materi ini membahas penggunaan switch statement dalam C++ untuk memilih dan menjalankan satu blok kode dari beberapa pilihan berdasarkan nilai suatu ekspresi. |

## General

Switch statement adalah pernyataan kondisi dalam C++ yang digunakan untuk memilih satu dari beberapa blok kode yang akan dijalankan. Switch dapat menjadi alternatif dari penggunaan banyak pernyataan if dan else if ketika program perlu memeriksa satu nilai dengan beberapa kemungkinan pilihan.

Cara kerja switch dimulai dengan mengevaluasi nilai ekspresi yang terdapat di dalam tanda kurung. Setelah itu, nilai tersebut dibandingkan dengan setiap nilai pada case. Jika ditemukan nilai yang sesuai, program akan menjalankan kode pada case tersebut.

Struktur switch terdiri dari beberapa bagian, yaitu switch, case, break, dan default. Keyword break digunakan untuk menghentikan eksekusi di dalam switch setelah pilihan yang sesuai dijalankan. Sementara itu, default digunakan untuk menjalankan kode apabila tidak ada case yang cocok.

Sintaks dasar switch:

```cpp
switch (expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}
````

### Attribute

`switch` : Keyword untuk memulai pernyataan switch dan menentukan ekspresi yang akan diperiksa.
`expression` : Ekspresi atau nilai yang akan dibandingkan dengan setiap case.
`case` : Keyword untuk menentukan pilihan nilai yang akan dibandingkan dengan ekspresi switch.
`x`, `y` : Nilai yang digunakan sebagai pilihan dalam case.
`break` : Keyword untuk menghentikan eksekusi dan keluar dari blok switch.
`default` : Keyword untuk menentukan kode yang dijalankan apabila tidak ada case yang sesuai.
`int` : Tipe data untuk menyimpan bilangan bulat.
`day` : Variabel yang menyimpan nomor hari.
`cout` : Perintah untuk menampilkan output ke layar.
`;` : Tanda untuk mengakhiri sebuah pernyataan dalam C++.
`{ }` : Tanda kurung kurawal untuk membatasi blok kode switch.

### Example

Contoh berikut memperlihatkan penggunaan switch untuk menentukan nama hari berdasarkan nomor hari serta penggunaan default ketika nilai tidak sesuai dengan pilihan case.

### code snipet 1

```cpp
int day = 4;

switch (day) {
  case 1:
    cout << "Monday";
    break;
  case 2:
    cout << "Tuesday";
    break;
  case 3:
    cout << "Wednesday";
    break;
  case 4:
    cout << "Thursday";
    break;
  case 5:
    cout << "Friday";
    break;
  case 6:
    cout << "Saturday";
    break;
  case 7:
    cout << "Sunday";
    break;
}
```

Penjelasan:

Program menggunakan variabel `day` dengan nilai 4. Nilai tersebut dibandingkan dengan setiap case. Karena nilai 4 sesuai dengan case 4, program menampilkan nama hari Thursday. Keyword break menghentikan proses switch setelah pilihan ditemukan.

Output:

```text
Thursday
```

### code snipet 2

```cpp
int day = 4;

switch (day) {
  case 6:
    cout << "Today is Saturday";
    break;
  case 7:
    cout << "Today is Sunday";
    break;
  default:
    cout << "Looking forward to the Weekend";
}
```

Penjelasan:

Program memeriksa nilai `day` yang berisi 4. Nilai tersebut tidak sesuai dengan case 6 maupun case 7. Oleh karena itu, program menjalankan bagian default dan menampilkan pesan yang telah ditentukan.

Output:

```text
Looking forward to the Weekend
```

### code snipet 3

```cpp
int day = 6;

switch (day) {
  case 6:
    cout << "Today is Saturday";
    break;
  case 7:
    cout << "Today is Sunday";
    break;
  default:
    cout << "Looking forward to the Weekend";
}
```

Penjelasan:

Contoh ini merupakan variasi dari contoh penggunaan default. Variabel `day` berisi 6 sehingga sesuai dengan case 6. Program menampilkan pesan bahwa hari ini adalah Saturday, kemudian berhenti karena terdapat keyword break.

Output:

```text
Today is Saturday
```

### code snipet 4

```cpp
int day = 7;

switch (day) {
  case 6:
    cout << "Today is Saturday";
    break;
  case 7:
    cout << "Today is Sunday";
    break;
  default:
    cout << "Looking forward to the Weekend";
}
```

Penjelasan:

Program memeriksa nilai 7 pada variabel `day`. Karena nilai tersebut sesuai dengan case 7, program menampilkan pesan bahwa hari ini adalah Sunday. Setelah itu, break menghentikan eksekusi switch.

Output:

```text
Today is Sunday
```

### code snipet 5

```cpp
int day = 2;

switch (day) {
  case 1:
    cout << "Monday";
    break;
  case 2:
    cout << "Tuesday";
    break;
  case 3:
    cout << "Wednesday";
    break;
  default:
    cout << "Invalid day";
}
```

Penjelasan:

Contoh ini merupakan variasi penggunaan switch dengan tiga pilihan case dan satu default. Karena variabel `day` bernilai 2, program menjalankan case 2 dan menampilkan Tuesday. Jika nilai tidak sesuai dengan pilihan yang tersedia, program akan menjalankan default.

Output:

```text
Tuesday
```

### Security and Privacy
Tidak ada.

### Technical Summary
Switch statement digunakan untuk memilih satu blok kode berdasarkan nilai suatu ekspresi. Case berfungsi sebagai pilihan nilai, break menghentikan eksekusi switch, sedangkan default dijalankan ketika tidak ada case yang sesuai.

### Spesifications
Tidak ada.

### Compability
Tidak ada.

### Reference
W3Schools. (n.d.). C++ switch. Retrieved December 28, 2026, from https://www.w3schools.com/cpp/cpp_switch.asp