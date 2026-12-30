### DOKUMENTASI 3 — C++ Function Parameters: Pass By Reference

### Metadata
---
date: 2026-12-28T22:20:00+07:00
title: "c++ function parameters – pass by reference"
group: "c++ programming"
sorts: 5
terms: "programing"
owner: nauval putra din cavel
description: "documentation on the concept of pass by reference in the c++ programming language. this material explains how to pass parameters by reference so that functions can access and change the values of the original variables passed when the function is called".
---


### General

### Parameter Fungsi – Pass By Reference (Pengiriman Parameter Berdasarkan Referensi)

Dalam bahasa pemrograman C++, parameter fungsi dapat dikirimkan menggunakan metode Pass By Reference. Metode ini memungkinkan sebuah fungsi menerima referensi terhadap variabel asli yang diberikan ketika fungsi dipanggil.

Berbeda dengan metode Pass By Value yang mengirimkan salinan nilai variabel, Pass By Reference memungkinkan fungsi bekerja secara langsung terhadap variabel asli.

Metode ini berguna ketika sebuah fungsi perlu mengubah nilai argumen yang diterimanya. Dengan menggunakan referensi, perubahan yang dilakukan di dalam fungsi akan memengaruhi variabel asli yang berada di luar fungsi tersebut.

### A. Pengertian Pass By Reference

Pass By Reference merupakan metode pengiriman parameter yang menggunakan referensi terhadap variabel asli.

Dalam C++, referensi dibuat menggunakan tanda ampersand (`&`) yang dituliskan setelah tipe data parameter.

Sintaks dasar:

```cpp
void functionName(int &parameter) {
    // kode yang akan dijalankan
}
```

Keterangan:

* `void`: Menunjukkan bahwa fungsi tidak mengembalikan nilai.

* `functionName`: Nama fungsi yang dibuat.

* `int`: Tipe data parameter.

* `&`: Menunjukkan bahwa parameter merupakan referensi.

* `parameter`: Nama variabel referensi yang digunakan di dalam fungsi.

Ketika fungsi dipanggil, variabel diberikan sebagai argumen menggunakan nama variabel tersebut.

Contoh:

```cpp
int number = 10;
functionName(number);
```

Pada contoh tersebut, parameter referensi mengacu pada variabel `number`. Dengan demikian, perubahan terhadap parameter di dalam fungsi juga akan mengubah nilai variabel `number`.

### B. Mengubah Nilai Variabel Asli

Salah satu kegunaan utama Pass By Reference adalah mengubah nilai variabel asli melalui sebuah fungsi.

Berikut merupakan contoh penggunaan fungsi `changeValue()` untuk mengubah nilai sebuah variabel.

```cpp
void changeValue(int &num) {
    num = 50;
}

int main() {
    int value = 10;

    changeValue(value);

    cout << value;

    return 0;
}
```

Output:

```text
50
```

Penjelasan:

Pada contoh tersebut, fungsi `changeValue()` memiliki satu parameter bernama `num` dengan tipe data `int &`.

Variabel `value` pada fungsi `main()` memiliki nilai awal 10. Ketika fungsi `changeValue(value)` dipanggil, parameter `num` mengacu pada variabel asli `value`.

Selanjutnya, perintah `num = 50` mengubah nilai variabel yang dirujuk tersebut menjadi 50.

Ketika nilai `value` ditampilkan menggunakan `cout`, hasilnya adalah 50, bukan 10. Hal ini terjadi karena parameter menggunakan referensi terhadap variabel asli.

### C. Mengirim Dua Variabel Menggunakan Pass By Reference

Selain satu variabel, sebuah fungsi juga dapat menerima beberapa variabel menggunakan metode Pass By Reference.

Contohnya adalah fungsi untuk menukar nilai dua variabel atau yang dikenal sebagai swapping.

Contoh:

```cpp
void swapNums(int &x, int &y) {
    int z = x;
    x = y;
    y = z;
}

int main() {
    int firstNum = 10;
    int secondNum = 20;

    cout << "Before swap: " << "\n";
    cout << firstNum << secondNum << "\n";

    swapNums(firstNum, secondNum);

    cout << "After swap: " << "\n";
    cout << firstNum << secondNum << "\n";

    return 0;
}
```

Output:

```text
Before swap:
1020
After swap:
2010
```

Penjelasan:

Pada contoh tersebut, fungsi `swapNums()` menerima dua parameter referensi, yaitu `x` dan `y`.

Proses pertukaran nilai dilakukan melalui tiga langkah:

* `int z = x;` menyimpan nilai awal `x` ke dalam variabel sementara `z`.

* `x = y;` memberikan nilai `y` kepada `x`.

* `y = z;` memberikan nilai yang sebelumnya disimpan di `z` kepada `y`.

Karena kedua parameter menggunakan referensi, perubahan tersebut juga memengaruhi variabel asli `firstNum` dan `secondNum`.

Sebelum fungsi dipanggil, `firstNum` bernilai 10 dan `secondNum` bernilai 20. Setelah proses pertukaran, nilainya menjadi 20 dan 10.

### D. Mengirim String Menggunakan Pass By Reference

Metode Pass By Reference tidak hanya dapat digunakan pada tipe data bilangan seperti `int`, tetapi juga dapat diterapkan pada tipe data `string`.

Dengan menggunakan referensi, sebuah fungsi dapat mengubah isi variabel string asli.

Contoh:

```cpp
void modifyStr(string &str) {
    str += " World!";
}

int main() {
    string greeting = "Hello";

    modifyStr(greeting);

    cout << greeting;

    return 0;
}
```

Output:

```text
Hello World!
```

Penjelasan:

Pada contoh tersebut, fungsi `modifyStr()` menerima satu parameter referensi bernama `str` dengan tipe data `string`.

Variabel `greeting` memiliki nilai awal `"Hello"`. Ketika fungsi dipanggil, parameter `str` mengacu pada variabel asli tersebut.

Operator `+=` digunakan untuk menambahkan teks `" World!"` ke dalam string yang sudah ada.

Karena parameter menggunakan referensi, perubahan isi string akan langsung memengaruhi variabel `greeting`.

Hasil akhirnya adalah `"Hello World!"`.

### E. Perbedaan Pass By Value dan Pass By Reference

Dalam C++, Pass By Value dan Pass By Reference memiliki cara kerja yang berbeda ketika mengirimkan parameter ke dalam fungsi.

| Aspek             | Pass By Value                          | Pass By Reference                                         |
| ----------------- | -------------------------------------- | --------------------------------------------------------- |
| Cara pengiriman   | Mengirimkan salinan nilai              | Menggunakan referensi terhadap variabel asli              |
| Penggunaan &      | Tidak diperlukan                       | Diperlukan pada parameter referensi                       |
| Perubahan nilai   | Tidak mengubah variabel asli           | Dapat mengubah variabel asli                              |
| Hubungan variabel | Parameter merupakan salinan tersendiri | Parameter menjadi nama lain untuk variabel yang dirujuk   |
| Penggunaan        | Ketika nilai asli tidak perlu diubah   | Ketika fungsi perlu mengakses atau mengubah variabel asli |

Kesimpulan:

Pass By Value digunakan ketika fungsi hanya membutuhkan salinan nilai dari suatu variabel. Sementara itu, Pass By Reference digunakan ketika fungsi perlu bekerja dengan variabel asli dan memungkinkan perubahan nilai dilakukan secara langsung.

### Attribute

Bagian ini menjelaskan atribut dan karakteristik yang berkaitan dengan penggunaan Pass By Reference dalam bahasa C++.

| Attribute           | Description                                                                       |
| ------------------- | --------------------------------------------------------------------------------- |
| Reference Operator  | Menggunakan tanda ampersand (&) untuk mendeklarasikan parameter referensi.        |
| Data Type           | Dapat menggunakan berbagai tipe data, seperti int, float, double, dan string.     |
| Reference Parameter | Parameter yang mengacu pada variabel asli yang diberikan ketika fungsi dipanggil. |
| Original Variable   | Variabel asli yang nilainya dapat diakses atau diubah melalui fungsi.             |
| Function Call       | Fungsi dipanggil dengan memberikan variabel sebagai argumen.                      |
| Direct Modification | Perubahan pada parameter referensi dapat memengaruhi variabel asli.               |
| Multiple References | Fungsi dapat menerima lebih dari satu parameter referensi.                        |
| String Modification | Referensi dapat digunakan untuk mengubah isi variabel string.                     |

Karakteristik utama:

* Menggunakan operator `&` pada deklarasi parameter.

* Tidak membuat salinan nilai seperti pada Pass By Value.

* Memungkinkan fungsi mengubah nilai variabel asli.

* Dapat digunakan untuk satu maupun beberapa parameter.

* Mendukung berbagai tipe data yang dapat dijadikan referensi.

* Perubahan yang dilakukan melalui parameter referensi dapat terlihat setelah fungsi selesai dijalankan.

### Example

Bagian ini berisi lima contoh implementasi Pass By Reference dalam bahasa C++.

Tiga contoh pertama mengikuti contoh yang terdapat dalam dokumentasi W3Schools. Dua contoh berikutnya merupakan pengembangan tambahan untuk memperjelas penerapan referensi dalam program.

### Example 1 – Mengubah Nilai Variabel Menggunakan Referensi

Kode program:

```cpp
#include <iostream>
using namespace std;

void changeValue(int &num) {
    num = 50;
}

int main() {
    int value = 10;

    cout << "Before: " << value << endl;

    changeValue(value);

    cout << "After: " << value << endl;

    return 0;
}
```

Output:

```text
Before: 10
After: 50
```

Penjelasan:

Fungsi `changeValue()` menerima parameter referensi `num` bertipe `int`.

Variabel `value` memiliki nilai awal 10. Ketika fungsi dipanggil, parameter `num` mengacu pada variabel `value`.

Perintah `num = 50` mengubah nilai variabel asli menjadi 50. Oleh karena itu, ketika program menampilkan kembali nilai `value`, hasilnya adalah 50.

### Example 2 – Menukar Dua Variabel Menggunakan Referensi

Kode program:

```cpp
#include <iostream>
using namespace std;

void swapNums(int &x, int &y) {
    int z = x;
    x = y;
    y = z;
}

int main() {
    int firstNum = 10;
    int secondNum = 20;

    cout << "Before swap:" << endl;
    cout << "First number: " << firstNum << endl;
    cout << "Second number: " << secondNum << endl;

    swapNums(firstNum, secondNum);

    cout << "\nAfter swap:" << endl;
    cout << "First number: " << firstNum << endl;
    cout << "Second number: " << secondNum << endl;

    return 0;
}
```

Output:

```text
Before swap:
First number: 10
Second number: 20

After swap:
First number: 20
Second number: 10
```

Penjelasan:

Fungsi `swapNums()` menerima dua parameter referensi, yaitu `x` dan `y`.

Variabel sementara `z` digunakan untuk menyimpan nilai awal `x` sebelum kedua nilai ditukar.

Karena parameter menggunakan referensi, proses pertukaran tersebut mengubah nilai asli dari `firstNum` dan `secondNum`.

### Example 3 – Mengubah String Menggunakan Referensi

Kode program:

```cpp
#include <iostream>
#include <string>
using namespace std;

void modifyStr(string &str) {
    str += " World!";
}

int main() {
    string greeting = "Hello";

    cout << "Before: " << greeting << endl;

    modifyStr(greeting);

    cout << "After: " << greeting << endl;

    return 0;
}
```

Output:

```text
Before: Hello
After: Hello World!
```

Penjelasan:

Fungsi `modifyStr()` menerima parameter referensi bertipe `string`.

Operator `+=` digunakan untuk menambahkan teks `" World!"` pada isi variabel string.

Karena `str` mengacu pada variabel `greeting`, perubahan yang dilakukan di dalam fungsi juga memengaruhi isi variabel aslinya.

### Example 4 – Menambahkan Nilai pada Variabel Menggunakan Referensi

Kode program:

```cpp
#include <iostream>
using namespace std;

void tambahNilai(int &angka, int tambahan) {
    angka += tambahan;
}

int main() {
    int nilai = 100;

    cout << "Nilai awal: " << nilai << endl;

    tambahNilai(nilai, 25);

    cout << "Nilai setelah ditambah: " << nilai << endl;

    return 0;
}
```

Output:

```text
Nilai awal: 100
Nilai setelah ditambah: 125
```

Penjelasan:

Fungsi `tambahNilai()` memiliki dua parameter, yaitu `angka` dan `tambahan`.

Parameter `angka` menggunakan referensi, sedangkan `tambahan` dikirimkan menggunakan metode Pass By Value.

Ketika fungsi dipanggil, nilai 25 ditambahkan pada variabel `nilai` yang awalnya bernilai 100.

Hasil penjumlahan tersebut adalah 125. Karena `angka` menggunakan referensi, perubahan nilainya langsung memengaruhi variabel `nilai` yang berada di dalam fungsi `main()`.

### Example 5 – Mengubah Nilai Beberapa Variabel Sekaligus

Kode program:

```cpp
#include <iostream>
using namespace std;

void updateData(int &umur, int &nilai) {
    umur = 21;
    nilai = 95;
}

int main() {
    int umur = 20;
    int nilai = 80;

    cout << "Data sebelum perubahan:" << endl;
    cout << "Umur: " << umur << endl;
    cout << "Nilai: " << nilai << endl;

    updateData(umur, nilai);

    cout << "\nData setelah perubahan:" << endl;
    cout << "Umur: " << umur << endl;
    cout << "Nilai: " << nilai << endl;

    return 0;
}
```

Output:

```text
Data sebelum perubahan:
Umur: 20
Nilai: 80

Data setelah perubahan:
Umur: 21
Nilai: 95
```

Penjelasan:

Fungsi `updateData()` menerima dua parameter referensi, yaitu `umur` dan `nilai`.

Kedua parameter tersebut digunakan untuk mengubah nilai variabel asli yang diberikan ketika fungsi dipanggil.

Pada awal program, variabel `umur` bernilai 20 dan `nilai` bernilai 80.

Setelah fungsi `updateData()` dijalankan, kedua variabel mengalami perubahan menjadi 21 dan 95.

Contoh ini menunjukkan bahwa sebuah fungsi dapat menggunakan beberapa parameter referensi untuk mengubah lebih dari satu variabel asli dalam satu kali pemanggilan.

### Security and Privacy

Penggunaan Pass By Reference dalam bahasa C++ dapat memberikan kemudahan dalam mengubah data secara langsung. Namun, metode ini juga perlu diperhatikan dari sisi keamanan dan privasi karena fungsi dapat memengaruhi variabel asli yang diterimanya.

### A. Security (Keamanan)

* Perubahan data secara langsung: Fungsi yang menggunakan referensi dapat mengubah nilai variabel asli. Oleh karena itu, perubahan data harus dilakukan sesuai kebutuhan program.

* Validasi nilai: Data yang diterima melalui parameter referensi perlu diperiksa agar tidak menyebabkan kesalahan dalam proses pengolahan.

* Pengendalian akses data: Fungsi sebaiknya hanya mengubah variabel yang memang diperlukan untuk menghindari perubahan data yang tidak diinginkan.

* Penggunaan referensi secara tepat: Penggunaan referensi harus memperhatikan masa berlaku objek yang dirujuk agar tidak menyebabkan akses terhadap objek yang sudah tidak berlaku.

### B. Privacy (Privasi)

* Perlindungan informasi pribadi: Referensi yang digunakan untuk mengakses data pribadi harus dikelola dengan baik.

* Pembatasan perubahan data: Fungsi sebaiknya hanya melakukan perubahan terhadap informasi yang diperlukan.

* Kerahasiaan informasi: Data sensitif yang diproses melalui referensi tidak boleh ditampilkan atau disebarkan tanpa alasan yang tepat.

Kesimpulan:

Pass By Reference tidak secara langsung menimbulkan masalah keamanan atau privasi. Namun, karena metode ini memungkinkan perubahan terhadap variabel asli, pengelolaan dan pembatasan perubahan data menjadi hal yang penting dalam pengembangan program.

### Technical Summary

Pass By Reference merupakan metode pengiriman parameter dalam C++ yang memungkinkan fungsi bekerja menggunakan referensi terhadap variabel asli.

Ringkasan teknis:

| Komponen            | Penjelasan                                                            |
| ------------------- | --------------------------------------------------------------------- |
| Reference Operator  | Tanda & untuk mendeklarasikan parameter referensi.                    |
| Reference Parameter | Parameter yang mengacu pada variabel asli.                            |
| Original Variable   | Variabel yang diberikan ketika fungsi dipanggil.                      |
| Function Call       | Proses pemanggilan fungsi dengan memberikan variabel sebagai argumen. |
| Direct Modification | Perubahan parameter dapat memengaruhi variabel asli.                  |
| Multiple Parameters | Fungsi dapat menerima beberapa parameter referensi.                   |
| Data Types          | Dapat diterapkan pada tipe data seperti int dan string.               |

### Alur kerja Pass By Reference

* Fungsi didefinisikan dengan parameter yang menggunakan operator `&`.

* Variabel asli diberikan sebagai argumen ketika fungsi dipanggil.

* Parameter referensi mengacu pada variabel asli.

* Fungsi menjalankan instruksi menggunakan parameter tersebut.

* Jika nilai parameter diubah, perubahan tersebut juga terlihat pada variabel asli.

Contoh sederhana:

```cpp
#include <iostream>
using namespace std;

void ubah(int &x) {
    x = 100;
}

int main() {
    int angka = 10;

    ubah(angka);

    cout << angka;

    return 0;
}
```

Output:

```text
100
```

Hasil keluaran adalah `100` karena parameter `x` mengacu pada variabel asli `angka`.

### Specifications

Bagian ini menjelaskan spesifikasi teknis penggunaan Pass By Reference dalam bahasa C++.

| Spesifikasi              | Keterangan                                                                              |
| ------------------------ | --------------------------------------------------------------------------------------- |
| Reference Operator       | Menggunakan tanda ampersand (&).                                                        |
| Parameter Declaration    | Referensi dideklarasikan dengan menuliskan tanda & setelah tipe data.                   |
| Variable Argument        | Argumen diberikan menggunakan nama variabel yang akan dirujuk.                          |
| Data Type                | Tipe data referensi harus sesuai dengan tipe data variabel yang dirujuk.                |
| Original Data            | Fungsi dapat mengakses dan mengubah variabel asli.                                      |
| Multiple References      | Fungsi dapat memiliki beberapa parameter referensi.                                     |
| Reference Initialization | Referensi harus diinisialisasi ketika dideklarasikan.                                   |
| Const Reference          | Referensi dapat menggunakan const untuk membatasi perubahan melalui referensi tersebut. |

Contoh penggunaan const reference:

```cpp
#include <iostream>
using namespace std;

void tampilkan(const int &angka) {
    cout << angka << endl;
}

int main() {
    int nilai = 100;

    tampilkan(nilai);

    return 0;
}
```

Output:

```text
100
```

Penjelasan:

Pada contoh tersebut, parameter `angka` menggunakan `const int &`.

Penggunaan `const` membuat fungsi dapat membaca nilai variabel melalui referensi, tetapi tidak dapat mengubah nilai tersebut melalui parameter `angka`.

Spesifikasi ini merupakan penjelasan tambahan berdasarkan aturan bahasa C++, bukan fitur khusus yang dibahas secara terperinci pada halaman W3Schools.

### Compatibility

Pass By Reference dapat dikombinasikan dengan berbagai tipe data dan fitur dalam bahasa C++.

| Teknologi/Fitur                   | Kompatibilitas | Keterangan                                                                           |
| --------------------------------- | -------------- | ------------------------------------------------------------------------------------ |
| Integer (int)                     | Kompatibel     | Dapat digunakan untuk mengubah nilai bilangan bulat.                                 |
| Floating Point (float dan double) | Kompatibel     | Dapat digunakan untuk mengubah nilai bilangan desimal.                               |
| String                            | Kompatibel     | Dapat digunakan untuk mengubah isi teks.                                             |
| Function Parameters               | Kompatibel     | Dapat digunakan sebagai parameter fungsi.                                            |
| Multiple Parameters               | Kompatibel     | Beberapa parameter referensi dapat digunakan dalam satu fungsi.                      |
| Arrays                            | Kompatibel     | Referensi dapat digunakan untuk menerima array melalui bentuk deklarasi yang sesuai. |
| Classes and Objects               | Kompatibel     | Referensi dapat digunakan untuk mengakses atau mengubah objek.                       |
| Const                             | Kompatibel     | Dapat dikombinasikan dengan const untuk membatasi perubahan melalui referensi.       |

### Kesimpulan kompatibilitas

Pass By Reference merupakan salah satu fitur dasar C++ yang dapat digunakan bersama berbagai tipe data dan konsep pemrograman lainnya.

Penggunaan fitur ini memungkinkan program mengubah data tanpa harus membuat salinan nilai untuk parameter fungsi.

Kompatibilitas tersebut merupakan penjelasan hubungan antarf fitur C++, bukan daftar kompatibilitas resmi yang secara khusus diterbitkan oleh W3Schools.

### Reference

Referensi berikut digunakan sebagai sumber penyusunan dokumentasi.

1\. Sumber utama

* Nama website: W3Schools

* Judul materi: C++ Functions – Pass By Reference

* Kategori: C++ Functions

* URL: [W3Schools – C++ Pass By Reference](https://www.w3schools.com/cpp/cpp_function_reference.asp?utm_source=chatgpt.com)

2\. Referensi tambahan

* Nama website: W3Schools

* Judul materi: C++ References

* Kategori: C++ References

* URL: [W3Schools – C++ References](https://www.w3schools.com/cpp/cpp_references.asp?utm_source=chatgpt.com)

* Nama website: W3Schools

* Judul materi: C++ Interview Questions

* Kategori: C++ Programming

* URL: [W3Schools – C++ Interview Questions](https://www.w3schools.com/cpp/cpp_interview_questions.asp?utm_source=chatgpt.com)
