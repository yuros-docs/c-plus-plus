|             |                                                                                |
| ----------- | ------------------------------------------------------------------------------ |
| Date        | 2026-12-28                                                                     |
| Title       | C++ Function Parameters - Return Values                                        |
| Group       | C++                                                                            |
| Sorts       | 2                                                                              |
| Terms       | Programming, C++, Function, Parameters, Arguments                                                                  |
| Owner       | Nauval Putra Din Cavel                                                      |
| Description | Documentation about C++ Function Parameters - Return Values on W3Schools page. |

### General

### 1\. Pengertian Return Values

Dalam bahasa pemrograman C++, Return Values atau nilai kembalian merupakan nilai yang dihasilkan oleh suatu fungsi setelah menjalankan instruksi tertentu. Nilai tersebut dapat dikirimkan kembali ke bagian program yang memanggil fungsi tersebut.

Pada contoh fungsi sebelumnya, digunakan kata kunci `void` yang menunjukkan bahwa fungsi tidak mengembalikan nilai. Namun, apabila sebuah fungsi perlu menghasilkan suatu nilai, kita dapat menggunakan tipe data seperti `int`, `string`, atau tipe data lainnya sebagai pengganti `void`.

Untuk mengembalikan nilai dari suatu fungsi, bahasa C++ menggunakan kata kunci `return` yang dituliskan di dalam badan fungsi.

### 2\. Sintaks Return Values

Berikut merupakan bentuk umum penulisan fungsi yang menggunakan nilai kembalian:

```cpp
return_type functionName(parameter) {
    // kode yang akan dijalankan
    return value;
}
```

Keterangan:

* `return_type`: Menentukan tipe data dari nilai yang akan dikembalikan oleh fungsi.

* `functionName`: Nama fungsi yang digunakan untuk mengidentifikasi dan memanggil fungsi.

* `parameter`: Variabel yang digunakan untuk menerima nilai ketika fungsi dipanggil.

* `return`: Kata kunci yang digunakan untuk mengembalikan hasil fungsi.

* `value`: Nilai atau hasil yang akan dikirimkan kembali kepada bagian program yang memanggil fungsi.

### 3\. Cara Kerja Return Values

Ketika suatu fungsi dipanggil, program akan menjalankan instruksi yang terdapat di dalam badan fungsi. Setelah mencapai pernyataan `return`, fungsi akan mengembalikan nilai yang ditentukan kepada pemanggilnya.

Nilai kembalian tersebut dapat langsung ditampilkan menggunakan `cout`, disimpan ke dalam variabel, atau digunakan dalam proses perhitungan lainnya.

Sebagai contoh:

```cpp
int myFunction(int x) {
    return 5 + x;
}
```

Pada contoh tersebut, fungsi `myFunction()` menggunakan tipe data `int` dan menerima satu parameter bernama `x`.

Fungsi kemudian menjumlahkan nilai `x` dengan angka `5` dan mengembalikan hasilnya menggunakan kata kunci `return`.

Jika fungsi dipanggil dengan nilai `3`, hasil yang dikembalikan adalah `8`.

### 4\. Return Values dengan Dua Parameter

Fungsi C++ juga dapat menggunakan dua parameter atau lebih untuk menghasilkan suatu nilai.

Contohnya adalah fungsi yang digunakan untuk menjumlahkan dua bilangan.

```cpp
int myFunction(int x, int y) {
    return x + y;
}
```

Pada fungsi tersebut, terdapat dua parameter, yaitu `x` dan `y`. Kedua parameter digunakan untuk menerima nilai yang akan dijumlahkan.

Hasil penjumlahan kemudian dikembalikan menggunakan kata kunci `return`.

### 5\. Menyimpan Nilai Kembalian ke dalam Variabel

Selain menampilkan nilai kembalian secara langsung, hasil dari suatu fungsi juga dapat disimpan ke dalam variabel.

Contohnya:

```cpp
int myFunction(int x, int y) {
    return x + y;
}

int main() {
    int z = myFunction(5, 3);
    cout << z;

    return 0;
}
```

Pada contoh tersebut, fungsi `myFunction()` mengembalikan hasil penjumlahan dari dua bilangan.

Hasil tersebut kemudian disimpan ke dalam variabel `z`. Selanjutnya, program menampilkan nilai yang tersimpan di dalam variabel tersebut menggunakan `cout`.

### 6\. Practical Example

W3Schools memberikan contoh penerapan Return Values melalui program sederhana yang digunakan untuk menggandakan suatu bilangan sebanyak lima kali.

Program tersebut menggunakan fungsi `doubleGame()` untuk mengalikan nilai yang diterima dengan angka `2`.

```cpp
int doubleGame(int x) {
    return x * 2;
}
```

Fungsi tersebut menerima satu parameter bernama `x` dan mengembalikan hasil perkalian menggunakan kata kunci `return`.

Selanjutnya, fungsi dipanggil berulang kali menggunakan perulangan `for` dengan nilai yang berbeda.

Dengan demikian, program dapat menghasilkan beberapa nilai perkalian tanpa harus menuliskan operasi yang sama berulang kali.

Kesimpulan:

Return Values merupakan konsep penting dalam fungsi C++ yang memungkinkan suatu fungsi mengembalikan hasil pemrosesan kepada bagian program lainnya. Dengan menggunakan tipe data yang sesuai dan kata kunci `return`, hasil fungsi dapat ditampilkan, disimpan, maupun digunakan kembali dalam proses program.

Sumber: W3Schools (n.d.). [C++ The Return Keyword](https://www.w3schools.com/cpp/cpp_function_return.asp?utm_source=chatgpt.com).

### Attribute

Bagian ini menjelaskan atribut dan karakteristik yang terdapat pada penggunaan Return Values dalam bahasa pemrograman C++.

| Attribute           | Description                                                                                              |
| ------------------- | -------------------------------------------------------------------------------------------------------- |
| Return Type         | Menentukan tipe data dari nilai yang akan dikembalikan oleh fungsi.                                      |
| Return Keyword      | Kata kunci return yang digunakan untuk mengembalikan nilai dari fungsi.                                  |
| Return Value        | Nilai yang dihasilkan setelah fungsi menjalankan instruksi tertentu.                                     |
| Function Name       | Nama yang digunakan untuk mengidentifikasi dan memanggil fungsi.                                         |
| Parameters          | Variabel yang digunakan untuk menerima nilai ketika fungsi dipanggil.                                    |
| Arguments           | Nilai yang diberikan kepada parameter ketika fungsi dipanggil.                                           |
| Data Type           | Tipe data yang digunakan untuk menentukan jenis nilai kembalian, seperti int, float, double, dan string. |
| Variable Assignment | Proses menyimpan hasil kembalian fungsi ke dalam sebuah variabel.                                        |
| Void                | Tipe fungsi yang menunjukkan bahwa fungsi tidak mengembalikan nilai.                                     |

Karakteristik Return Values:

* Fungsi dapat mengembalikan nilai sesuai dengan tipe data yang ditentukan.

* Kata kunci `return` digunakan untuk mengirimkan hasil fungsi kepada pemanggil.

* Nilai kembalian dapat langsung ditampilkan atau disimpan ke dalam variabel.

* Fungsi dapat menerima satu parameter maupun beberapa parameter.

* Fungsi yang menggunakan tipe data `void` tidak mengembalikan nilai.

### Example

Bagian ini berisi lima contoh potongan kode program C++ yang menunjukkan penerapan Return Values.

### Code Snippet 1 – Mengembalikan Nilai dari Satu Parameter

```cpp
#include <iostream>
using namespace std;

int myFunction(int x) {
    return 5 + x;
}

int main() {
    cout << myFunction(3);

    return 0;
}
```

Output:

```text
8
```

Penjelasan:

Pada contoh pertama, fungsi `myFunction()` menggunakan tipe data `int` dan memiliki satu parameter bernama `x`.

Fungsi tersebut melakukan operasi penjumlahan antara angka `5` dan nilai yang diterima melalui parameter `x`.

Ketika fungsi dipanggil dengan argumen `3`, fungsi mengembalikan hasil penjumlahan berupa `8`. Hasil tersebut kemudian ditampilkan menggunakan `cout`.

### Code Snippet 2 – Mengembalikan Hasil Penjumlahan Dua Parameter

```cpp
#include <iostream>
using namespace std;

int myFunction(int x, int y) {
    return x + y;
}

int main() {
    cout << myFunction(5, 3);

    return 0;
}
```

Output:

```text
8
```

Penjelasan:

Pada contoh kedua, fungsi `myFunction()` memiliki dua parameter, yaitu `x` dan `y`, yang masing-masing menggunakan tipe data `int`.

Kedua parameter menerima nilai `5` dan `3`. Fungsi kemudian menjumlahkan kedua nilai tersebut dan mengembalikan hasilnya menggunakan kata kunci `return`.

Hasil penjumlahan yang diperoleh adalah `8`.

### Code Snippet 3 – Menyimpan Nilai Kembalian ke dalam Variabel

```cpp
#include <iostream>
using namespace std;

int myFunction(int x, int y) {
    return x + y;
}

int main() {
    int z = myFunction(5, 3);

    cout << z;

    return 0;
}
```

Output:

```text
8
```

Penjelasan:

Pada contoh ketiga, fungsi `myFunction()` digunakan untuk menjumlahkan dua bilangan dan mengembalikan hasilnya.

Berbeda dengan contoh sebelumnya, hasil dari fungsi tidak langsung ditampilkan. Nilai kembalian tersebut terlebih dahulu disimpan ke dalam variabel `z`.

Setelah itu, program menampilkan nilai variabel `z` menggunakan `cout`.

Contoh ini menunjukkan bahwa nilai kembalian suatu fungsi dapat disimpan dan digunakan kembali dalam program.

### Code Snippet 4 – Menggandakan Bilangan Menggunakan Return Values

```cpp
#include <iostream>
using namespace std;

int doubleGame(int x) {
    return x * 2;
}

int main() {
    for (int i = 1; i <= 5; i++) {
        cout << "Double of " << i << " is "
             << doubleGame(i) << endl;
    }

    return 0;
}
```

Output:

```text
Double of 1 is 2
Double of 2 is 4
Double of 3 is 6
Double of 4 is 8
Double of 5 is 10
```

Penjelasan:

Pada contoh keempat, fungsi `doubleGame()` digunakan untuk menggandakan bilangan dengan cara mengalikan nilai parameter `x` dengan angka `2`.

Fungsi tersebut mengembalikan hasil perkalian menggunakan kata kunci `return`.

Di dalam fungsi `main()`, terdapat perulangan `for` yang menjalankan fungsi sebanyak lima kali. Setiap pengulangan memberikan nilai yang berbeda kepada fungsi `doubleGame()`.

Hasil dari setiap pemanggilan fungsi kemudian ditampilkan menggunakan `cout`.

Contoh ini memperlihatkan bahwa nilai kembalian fungsi dapat digunakan bersama perulangan untuk melakukan proses yang sama terhadap beberapa nilai.

### Code Snippet 5 – Mengembalikan Nilai Berdasarkan Kondisi

```cpp
#include <iostream>
using namespace std;

int checkNumber(int number) {
    if (number >= 10) {
        return 1;
    } else {
        return 0;
    }
}

int main() {
    int result = checkNumber(15);

    if (result == 1) {
        cout << "Bilangan memenuhi kondisi.";
    } else {
        cout << "Bilangan tidak memenuhi kondisi.";
    }

    return 0;
}
```

Output:

```text
Bilangan memenuhi kondisi.
```

Penjelasan:

Pada contoh kelima, fungsi `checkNumber()` menerima satu parameter bernama `number` dengan tipe data `int`.

Fungsi tersebut menggunakan percabangan `if` dan `else` untuk memeriksa nilai yang diterima.

* Jika nilai `number` lebih besar atau sama dengan `10`, fungsi mengembalikan nilai `1`.

* Jika nilai `number` kurang dari `10`, fungsi mengembalikan nilai `0`.

Hasil dari pemanggilan fungsi disimpan ke dalam variabel `result`. Selanjutnya, variabel tersebut digunakan sebagai dasar pengambilan keputusan dalam percabangan pada fungsi `main()`.

Contoh ini merupakan pengembangan tambahan untuk menunjukkan bahwa nilai kembalian dapat digunakan dalam proses pengambilan keputusan program.

### Security and Privacy

Penggunaan Return Values dalam fungsi C++ pada dasarnya tidak menimbulkan risiko keamanan dan privasi secara langsung. Namun, penerapannya tetap perlu memperhatikan beberapa aspek berikut:

* Validasi Nilai: Nilai yang dikembalikan oleh fungsi perlu diperiksa agar sesuai dengan kebutuhan program dan tidak menghasilkan informasi yang keliru.

* Ketepatan Tipe Data: Penggunaan tipe data yang tidak sesuai dapat menyebabkan kesalahan dalam pemrosesan nilai. Oleh karena itu, tipe data kembalian harus ditentukan dengan tepat.

* Pengelolaan Informasi: Apabila fungsi digunakan untuk memproses informasi pribadi, hasil yang dikembalikan harus dikelola dengan baik agar tidak ditampilkan atau dibagikan kepada pihak yang tidak berwenang.

* Penanganan Kondisi Kesalahan: Program perlu mempertimbangkan kemungkinan terjadinya kondisi yang tidak sesuai dengan harapan ketika fungsi dijalankan.

* Keakuratan Hasil: Fungsi harus memastikan bahwa nilai yang dikembalikan sesuai dengan proses perhitungan atau pengolahan data yang dilakukan.

Aspek-aspek tersebut merupakan pertimbangan keamanan dalam penerapan fungsi C++, bukan risiko khusus yang dinyatakan secara langsung oleh W3Schools pada halaman materi ini.

### Technical Summary

Return Values merupakan mekanisme dalam bahasa pemrograman C++ yang memungkinkan suatu fungsi mengirimkan hasil pemrosesan kembali kepada bagian program yang memanggilnya.

Ringkasan teknis:

| Technical Aspect     | Description                                                                             |
| -------------------- | --------------------------------------------------------------------------------------- |
| Function Return Type | Menentukan tipe data nilai yang dikembalikan oleh fungsi.                               |
| Return Statement     | Menggunakan kata kunci return untuk mengakhiri eksekusi fungsi dan mengembalikan nilai. |
| Function Parameters  | Digunakan untuk menerima nilai yang akan diproses oleh fungsi.                          |
| Function Arguments   | Nilai yang dikirimkan ketika fungsi dipanggil.                                          |
| Return Expression    | Ekspresi yang menghasilkan nilai untuk dikembalikan oleh fungsi.                        |
| Variable Assignment  | Memungkinkan hasil fungsi disimpan ke dalam variabel.                                   |
| Function Reusability | Memungkinkan fungsi dipanggil kembali dengan nilai parameter yang berbeda.              |

Secara teknis, alur kerja Return Values dapat dijelaskan sebagai berikut:

* Fungsi dideklarasikan menggunakan tipe data kembalian.

* Fungsi menerima parameter apabila diperlukan.

* Instruksi di dalam fungsi dijalankan.

* Pernyataan `return` mengembalikan nilai kepada pemanggil.

* Nilai tersebut dapat ditampilkan, disimpan, atau digunakan dalam operasi lainnya.

### Specifications

Spesifikasi teknis yang berkaitan dengan penggunaan Return Values dalam C++ meliputi:

| Specification           | Description                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| Return Type             | Fungsi harus memiliki tipe kembalian yang sesuai dengan nilai yang dihasilkan.                          |
| Return Keyword          | Kata kunci return digunakan untuk mengembalikan nilai dari fungsi.                                      |
| Data Type Compatibility | Nilai yang dikembalikan harus dapat dikonversi secara valid ke tipe kembalian fungsi sesuai aturan C++. |
| Function Execution      | Pernyataan return mengakhiri eksekusi fungsi yang sedang berjalan.                                      |
| Void Function           | Fungsi dengan tipe void tidak mengembalikan nilai kepada pemanggil.                                     |
| Return Expression       | Ekspresi setelah return menentukan nilai yang dikembalikan oleh fungsi.                                 |

Catatan: W3Schools tidak menetapkan persyaratan versi compiler atau standar C++ tertentu pada halaman Return Values. Spesifikasi di atas menjelaskan aturan umum penggunaan nilai kembalian dalam bahasa C++.

### Compatibility

Penggunaan Return Values dapat dikombinasikan dengan berbagai fitur dan konsep lain dalam bahasa pemrograman C++.

| Technology / Feature   | Compatibility | Description                                                                                                         |
| ---------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------- |
| C++ Data Types         | Compatible    | Nilai kembalian dapat menggunakan tipe data seperti int, float, double, dan string.                                 |
| C++ Functions          | Compatible    | Nilai kembalian digunakan sebagai bagian dari mekanisme kerja fungsi.                                               |
| Function Parameters    | Compatible    | Fungsi dapat mengolah nilai yang diterima melalui satu atau beberapa parameter.                                     |
| Variables              | Compatible    | Hasil fungsi dapat disimpan ke dalam variabel untuk digunakan kembali.                                              |
| Conditional Statements | Compatible    | Nilai kembalian dapat digunakan sebagai dasar pengambilan keputusan menggunakan if dan else.                        |
| Loops                  | Compatible    | Fungsi yang menghasilkan nilai dapat dipanggil berulang kali menggunakan for atau while.                            |
| Arithmetic Operators   | Compatible    | Nilai kembalian dapat digunakan dalam operasi aritmetika.                                                           |
| C++ Standard Library   | Compatible    | Fungsi dapat mengembalikan tipe data yang tersedia dalam pustaka standar C++, selama aturan tipe datanya terpenuhi. |

Kompatibilitas tersebut merupakan hubungan konseptual antara Return Values dan fitur-fitur lain dalam C++, bukan daftar integrasi teknologi eksternal yang diterbitkan secara khusus oleh W3Schools.

### Reference

Berikut merupakan referensi yang digunakan dalam penyusunan dokumentasi ini dengan format APA Style.

* W3Schools. (n.d.). C++ The return keyword. W3Schools. [https://www.w3schools.com/cpp/cpp_function_return.asp](https://www.w3schools.com/cpp/cpp_function_return.asp?utm_source=chatgpt.com)

* W3Schools. (n.d.). C++ return keyword. W3Schools. [https://www.w3schools.com/cpp/ref_keyword_return.asp](https://www.w3schools.com/cpp/ref_keyword_return.asp?utm_source=chatgpt.com)

* W3Schools. (n.d.). C++ functions. W3Schools. [https://www.w3schools.com/cpp/cpp_functions.asp](https://www.w3schools.com/cpp/cpp_functions.asp?utm_source=chatgpt.com)

