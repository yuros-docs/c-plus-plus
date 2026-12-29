| | |
|---|---|
| Date | 2026-12-28 |
| Title |  C++ Function Parameters – Multiple Parameters |
| Group | C++ |
| Sorts | 1 |
| Terms | Programming, C++, Function, Parameters, Arguments |
| Owner | Nauval Putra Din Cavel |
| Description | Documentation on using multiple parameters in C++ functions to accept and process more than one value when the function is called. |

## General
### Parameter Fungsi – Beberapa Parameter (Multiple Parameters)

Dalam bahasa pemrograman C++, kita dapat menambahkan sebanyak mungkin parameter ke dalam sebuah fungsi sesuai dengan kebutuhan program.

Parameter merupakan variabel yang digunakan di dalam fungsi untuk menerima informasi atau nilai yang dikirimkan ketika fungsi tersebut dipanggil.
Jika sebuah fungsi membutuhkan lebih dari satu informasi, kita dapat menggunakan beberapa parameter sekaligus. 

Setiap parameter 
dituliskan setelah nama fungsi, di dalam tanda kurung (), dan dipisahkan menggunakan tanda koma (,).

Sebagai contoh, sebuah fungsi dapat menerima dua parameter, yaitu nama (string) dan umur (int). 

Kedua parameter tersebut memungkinkan fungsi untuk menerima informasi nama dan umur seseorang, kemudian menampilkan informasi tersebut.

Contoh penulisan sintaks :
```
 void functionName(parameter1, parameter2, parameter3) {
    // kode yang akan dijalankan
}
```

Keterangan:

void merupakan tipe pengembalian yang menunjukkan bahwa fungsi tidak mengembalikan nilai.

functionName merupakan nama fungsi yang dibuat.

parameter1, parameter2, dan parameter3 merupakan parameter yang digunakan untuk menerima nilai.

Tanda koma (,) digunakan untuk memisahkan setiap parameter.

Bagian di dalam kurung kurawal {} merupakan isi atau badan fungsi yang berisi instruksi program.

Contoh penggunaan beberapa parameter

Berikut merupakan contoh fungsi yang memiliki dua parameter, yaitu fname bertipe data string dan age bertipe data int :
```
void myFunction(string fname, int age) {
    cout << fname << " Wonoseno. " << age
         << " years old. \n";
}

int main() {
    myFunction("Liam", 3);
    myFunction("Jenny", 14);
    myFunction("Anja", 30);
    return 0;
}
```

### Hasil Keluaran (Output) :

Liam Refsnes. 3 years old.
Jenny Refsnes. 14 years old.
Anja Refsnes. 30 years old.

Penjelasan:

Pada contoh tersebut, fungsi myFunction() memiliki dua parameter:

**fname,** digunakan untuk menerima nama seseorang dengan tipe data string.

**age,** digunakan untuk menerima umur seseorang dengan tipe data int.

Ketika fungsi dipanggil, program mengirimkan dua nilai sebagai argumen. Misalnya, pemanggilan myFunction("Liam", 3) mengirimkan nilai "Liam" ke parameter fname dan nilai 3 ke parameter age.

Fungsi tersebut kemudian menampilkan nama dan umur sesuai dengan nilai yang diterima.

## Attribute

Bagian ini berisi atribut atau karakteristik yang berkaitan dengan penggunaan beberapa parameter dalam fungsi C++.

| Atribut           | Keterangan                                                                         |
| ----------------- | ---------------------------------------------------------------------------------- |
| Jumlah Parameter  | Fungsi dapat memiliki lebih dari satu parameter sesuai kebutuhan.                  |
| Pemisah Parameter | Setiap parameter dipisahkan menggunakan tanda koma (,).                            |
| Tipe Data         | Setiap parameter dapat menggunakan tipe data yang sesuai, misalnya string dan int. |
| Posisi Parameter  | Parameter dituliskan di dalam tanda kurung setelah nama fungsi.                    |
| Argumen           | Nilai yang dikirimkan ketika fungsi dipanggil.                                     |
| Kesesuaian Jumlah | Jumlah argumen harus sama dengan jumlah parameter.                                 |
| Urutan Argumen    | Argumen harus diberikan sesuai urutan parameter.                                   |
## Example

Bagian ini berisi lima contoh potongan kode yang menjelaskan penggunaan beberapa parameter dalam fungsi C++.

Catatan: Halaman asli W3Schools menampilkan satu contoh utama penggunaan dua parameter. Lima contoh berikut terdiri atas contoh yang bersumber dari W3Schools dan empat variasi tambahan yang disusun untuk memperjelas penerapannya. Multiple Parameters

### code snipet 1 – Fungsi dengan Dua Parameter

```
#include <iostream>
using namespace std;

void myFunction(string fname, int age) {
    cout << fname << " berumur " << age << " tahun.\n";
}

int main() {
    myFunction("Liam", 3);
    myFunction("Jenny", 14);
    myFunction("Anja", 30);

    return 0;
}
```

Output:

```
Liam berumur 3 tahun.
Jenny berumur 14 tahun.
Anja berumur 30 tahun.
```

Penjelasan:

Fungsi myFunction() menerima dua parameter, yaitu nama dan umur. Ketika fungsi dipanggil, kedua nilai tersebut dikirimkan sebagai argumen untuk kemudian ditampilkan.

### code snipet 2 – Fungsi dengan Parameter Bilangan Bulat

```
#include <iostream>
using namespace std;

void hitung(int a, int b) {
    cout << "Hasil penjumlahan: " << a + b << endl;
}

int main() {
    hitung(10, 5);
    hitung(20, 15);

    return 0;
}
```

Output:

```
Hasil penjumlahan: 15
Hasil penjumlahan: 35
```

Penjelasan:

Fungsi hitung() memiliki dua parameter bertipe int, yaitu a dan b. Kedua parameter digunakan untuk menerima bilangan yang kemudian dijumlahkan.

### code snipet 3 – Fungsi dengan Tiga Parameter

```
#include <iostream>
using namespace std;

void tampilkanData(string nama, int umur, string kota) {
    cout << "Nama: " << nama << endl;
    cout << "Umur: " << umur << endl;
    cout << "Kota: " << kota << endl;
}

int main() {
    tampilkanData("Andi", 20, "Jakarta");

    return 0;
}
```

Output:

```
Nama: Andi
Umur: 20
Kota: Jakarta
```

Penjelasan:

Contoh ini menunjukkan bahwa sebuah fungsi dapat menerima tiga parameter dengan tipe data yang berbeda. Setiap parameter memiliki tugas masing-masing untuk menyimpan informasi nama, umur, dan kota.

### code snipet 4 – Penggunaan Parameter dengan Urutan yang Sesuai

```
#include <iostream>
using namespace std;

void tampilkan(string nama, int nilai) {
    cout << nama << " mendapatkan nilai " << nilai << endl;
}

int main() {
    tampilkan("Budi", 90);
    tampilkan("Sinta", 85);

    return 0;
}
```

Output:

```
Budi mendapatkan nilai 90
Sinta mendapatkan nilai 85
```

Penjelasan:

Pada contoh ini, argumen pertama dikirimkan ke parameter `nama`, sedangkan argumen kedua dikirimkan ke parameter `nilai`. Urutan tersebut harus dipertahankan agar informasi diterima oleh parameter yang tepat.

### code snipet 5 – Fungsi untuk Menghitung Luas Persegi Panjang

```
#include <iostream>
using namespace std;

void hitungLuas(int panjang, int lebar) {
    int luas = panjang * lebar;
    cout << "Luas persegi panjang: " << luas << endl;
}

int main() {
    hitungLuas(10, 5);
    hitungLuas(8, 4);

    return 0;
}
```

Output:

```
Luas persegi panjang: 50
Luas persegi panjang: 32
```

Penjelasan:

Fungsi hitungLuas() menggunakan dua parameter, yaitu `
panjang dan lebar. Kedua parameter digunakan untuk menghitung luas persegi panjang dengan rumus panjang dikalikan lebar.


## Security and Privacy

Penggunaan beberapa parameter dalam fungsi C++ pada dasarnya tidak menimbulkan risiko keamanan dan privasi secara langsung. Namun, terdapat beberapa hal yang perlu diperhatikan dalam penerapannya:

* Validasi data: Nilai yang diterima melalui parameter perlu diperiksa agar sesuai dengan kebutuhan program.

* Ketepatan tipe data: Penggunaan tipe data yang tidak sesuai dapat menyebabkan kesalahan dalam pemrosesan informasi.

* Keamanan informasi: Apabila parameter digunakan untuk menerima informasi pribadi, program harus menghindari penampilan atau penyebaran data tanpa izin.

* Pencegahan kesalahan input: Program sebaiknya memastikan nilai yang diterima tidak menyebabkan kesalahan dalam proses pengolahan data.


## Technical Summary
Penggunaan beberapa parameter memungkinkan fungsi C++ menerima lebih dari satu nilai dalam satu kali pemanggilan.

Ringkasan teknis:

* Parameter ditentukan di dalam tanda kurung setelah nama fungsi.

* Setiap parameter memiliki nama dan tipe data.

* Parameter dipisahkan menggunakan tanda koma.

* Argumen dikirimkan ketika fungsi dipanggil.

* Jumlah dan urutan argumen harus sesuai dengan parameter yang telah ditentukan.

* Fungsi dapat digunakan berulang kali dengan argumen yang berbeda.


## Spesifications

Bagian ini tidak memiliki spesifikasi teknis khusus yang ditetapkan secara terpisah dalam halaman W3Schools. Ketentuan penggunaan beberapa parameter mengikuti aturan sintaks dan pemanggilan fungsi dalam bahasa C++.


## Compability

Penggunaan beberapa parameter dalam fungsi C++ dapat dikombinasikan dengan berbagai fitur pemrograman lainnya, antara lain:

| Teknologi/Fitur | Kompatibilitas                                                                         |
| --------------- | -------------------------------------------------------------------------------------- |
| Tipe Data C++   | Parameter dapat menggunakan tipe data seperti int, float, double, dan string.          |
| Fungsi C++      | Beberapa parameter dapat digunakan dalam fungsi yang dibuat sendiri.                   |
| Percabangan     | Parameter dapat digunakan sebagai dasar pengambilan keputusan menggunakan if dan else. |
| Perulangan      | Parameter dapat digunakan dalam fungsi yang memiliki proses perulangan.                |
| Array           | Fungsi dapat menerima parameter berupa array.                                          |
| Object          | Fungsi dapat menerima objek sebagai parameter sesuai tipe kelasnya.                    |

Kompatibilitas tersebut merupakan penerapan konsep fungsi dalam bahasa C++ dan bukan daftar kompatibilitas khusus yang dicantumkan pada halaman sumber.

## Reference

Sumber utama dokumentasi:

- 1\. W3Schools – C++ Multiple Parameters

[https://www.w3schools.com/cpp/cpp_function_multiple.asp](https://www.w3schools.com/cpp/cpp_function_multiple.asp?utm)

- 2\. W3Schools – C++ Function Parameters

[https://www.w3schools.com/CPP/cpp_function_param.asp](https://www.w3schools.com/CPP/cpp_function_param.asp?utm)

