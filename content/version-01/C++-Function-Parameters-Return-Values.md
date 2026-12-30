---
date: 2026-12-30T14:24:00+07:00
title: "c++ function parameters - return values"
group: "c++"
sorts: 2
terms: "programming"
owner: nauval putra din cavel
description: "explanation and examples of returning values from functions using the return keyword in c++."
---

## General
Nilai Kembalian (Return Values)
Dalam bahasa pemrograman C++, fungsi dapat mengembalikan suatu nilai setelah menyelesaikan proses atau perintah yang dijalankan. Nilai yang dikembalikan oleh fungsi disebut return value.
Pada materi sebelumnya, fungsi menggunakan kata kunci void untuk menunjukkan bahwa fungsi tidak mengembalikan nilai apa pun. Namun, apabila sebuah fungsi perlu menghasilkan dan mengembalikan nilai, kita dapat menggunakan tipe data seperti int, float, double, atau string sebagai pengganti void.
Untuk mengembalikan nilai dari sebuah fungsi, C++ menggunakan kata kunci return.
Contoh dasar:
int myFunction(int x) {
    return 5 + x;
}

int main() {
    cout << myFunction(3);
    return 0;
}
Output:
8
Pada contoh tersebut:
•	int menunjukkan bahwa fungsi akan mengembalikan nilai bertipe integer.
•	myFunction(int x) merupakan fungsi yang menerima satu parameter bernama x.
•	return 5 + x mengembalikan hasil penjumlahan 5 dengan nilai x.
•	myFunction(3) memanggil fungsi dengan nilai parameter 3 sehingga menghasilkan 8.
Mengembalikan Hasil dari Dua Parameter
Fungsi juga dapat menerima dua parameter atau lebih, kemudian mengembalikan hasil pengolahan parameter tersebut.
Contohnya, fungsi dapat digunakan untuk menjumlahkan dua bilangan. Nilai dari kedua parameter dijumlahkan, kemudian hasilnya dikembalikan menggunakan return.
int myFunction(int x, int y) {
    return x + y;
}
Apabila fungsi dipanggil dengan myFunction(5, 3), hasil yang dikembalikan adalah 8.
Menyimpan Nilai Kembalian ke dalam Variabel
Nilai yang dikembalikan oleh fungsi tidak harus langsung ditampilkan menggunakan cout. Nilai tersebut juga dapat disimpan ke dalam sebuah variabel untuk digunakan kembali dalam proses berikutnya.
Contohnya:
int myFunction(int x, int y) {
    return x + y;
}

int main() {
    int z = myFunction(5, 3);
    cout << z;
    return 0;
}
Pada contoh tersebut, hasil pemanggilan fungsi disimpan ke dalam variabel z, kemudian ditampilkan menggunakan cout.
Contoh Praktis: Menghitung Beberapa Hasil
Penggunaan return membuat program lebih fleksibel karena hasil fungsi dapat disimpan dalam beberapa variabel yang berbeda.
Misalnya, fungsi calculateSum() digunakan untuk menghitung penjumlahan beberapa pasangan bilangan. Setiap hasil pemanggilan fungsi dapat disimpan dalam variabel tersendiri.
Apabila terdapat banyak variabel hasil, hasil tersebut juga dapat disimpan dalam sebuah array agar lebih mudah dikelola.
Contoh Praktis: Menggandakan Angka
Fungsi dengan nilai kembalian juga dapat digunakan untuk membuat program sederhana yang menggandakan suatu angka.
Sebagai contoh, fungsi doubleGame() menerima satu bilangan, kemudian mengembalikan hasil perkalian bilangan tersebut dengan 2. Fungsi dapat dipanggil berulang kali menggunakan perulangan for.
Hal ini menunjukkan bahwa nilai kembalian fungsi dapat digunakan dalam berbagai operasi program.
Kesimpulan General:
Return values memungkinkan fungsi C++ menghasilkan nilai yang dapat digunakan kembali oleh bagian program lainnya. Dengan menggunakan tipe data yang sesuai dan kata kunci return, program dapat dibuat lebih fleksibel, terstruktur, dan mudah digunakan kembali.
Sumber utama bagian ini: W3Schools – C++ Function Return Values.

## Attribute
Bagian ini berisi informasi pelengkap mengenai komponen dan aturan penggunaan nilai kembalian dalam fungsi C++.
Atribut	Keterangan
Return Type	Tipe data yang menentukan jenis nilai yang dikembalikan oleh fungsi.
return	Kata kunci untuk mengembalikan nilai sekaligus mengakhiri eksekusi fungsi.
Function Name	Nama fungsi yang digunakan untuk memanggil fungsi tersebut.
Parameter	Variabel yang menerima nilai masukan dari pemanggilan fungsi.
Argument	Nilai yang diberikan ketika fungsi dipanggil.
Return Value	Hasil yang dikembalikan oleh fungsi.
Variable	Dapat digunakan untuk menyimpan hasil nilai kembalian fungsi.
void	Menunjukkan bahwa fungsi tidak mengembalikan nilai.
Ketentuan penggunaan:
1.	Fungsi harus memiliki tipe pengembalian yang sesuai dengan nilai yang dikembalikan.
2.	Kata kunci return digunakan untuk mengirimkan hasil dari fungsi kepada pemanggilnya.
3.	Nilai kembalian dapat langsung ditampilkan atau disimpan ke dalam variabel.
4.	Fungsi dapat dipanggil berulang kali dengan nilai parameter yang berbeda.
5.	Fungsi dengan tipe void tidak digunakan untuk mengembalikan nilai seperti fungsi bertipe int atau float.

## Example
Bagian ini berisi lima contoh penerapan Return Values dalam bahasa C++.

### code snipet 1 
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
Output:
8
Penjelasan:
Fungsi myFunction() menerima parameter x, kemudian menjumlahkannya dengan angka 5. Hasil penjumlahan dikembalikan menggunakan return dan ditampilkan melalui cout.
```
### code snipet 2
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
Output:
8
Penjelasan:
Fungsi menerima dua parameter, yaitu x dan y. Kedua nilai tersebut dijumlahkan dan hasilnya dikembalikan menggunakan return.
```
### code snipet 3
```cpp
#include <iostream>
using namespace std;

int myFunction(int x, int y) {
    return x + y;
}

int main() {
    int result = myFunction(5, 3);

    cout << result;
    return 0;
}
Output:
8
Penjelasan:
Hasil pemanggilan fungsi disimpan ke dalam variabel result. Selanjutnya, variabel tersebut digunakan untuk menampilkan hasil penjumlahan.
```
### code snipet 4
```cpp
#include <iostream>
using namespace std;

int calculateSum(int x, int y) {
    return x + y;
}

int main() {
    int result1 = calculateSum(5, 3);
    int result2 = calculateSum(8, 2);
    int result3 = calculateSum(15, 15);

    cout << result1 << endl;
    cout << result2 << endl;
    cout << result3 << endl;

    return 0;
}
Output:
8
10
30
Penjelasan:
Fungsi calculateSum() digunakan untuk menghitung penjumlahan beberapa pasangan bilangan. Setiap hasil pemanggilan fungsi disimpan dalam variabel berbeda sehingga hasilnya dapat digunakan secara terpisah.
```
### code snipet 5
```cpp
#include <iostream>
using namespace std;

int doubleGame(int x) {
    return x * 2;
}

int main() {
    for (int i = 1; i <= 5; i++) {
        cout << "Double of " << i
             << " is " << doubleGame(i) << endl;
    }

    return 0;
}
Output:
Double of 1 is 2
Double of 2 is 4
Double of 3 is 6
Double of 4 is 8
Double of 5 is 10
Penjelasan:
Fungsi doubleGame() menerima sebuah angka dan mengembalikan hasil perkaliannya dengan 2. Perulangan for digunakan untuk memanggil fungsi sebanyak lima kali dengan nilai yang berbeda.
```
## Security and Privacy
 Penggunaan return values pada fungsi C++ tidak secara langsung menimbulkan risiko keamanan atau privasi. Namun, terdapat beberapa hal yang perlu diperhatikan ketika mengimplementasikannya dalam program.
1.	Validasi data: Pastikan nilai masukan yang diterima fungsi sesuai dengan kebutuhan program.
2.	Ketepatan tipe data: Gunakan tipe data yang sesuai untuk menghindari kesalahan konversi atau kehilangan informasi.
3.	Pembagian dengan nol: Apabila fungsi melakukan operasi pembagian, pastikan nilai pembagi tidak bernilai nol.
4.	Pengelolaan data sensitif: Hindari mengembalikan atau menampilkan informasi pribadi yang tidak seharusnya diakses oleh pengguna.
Dengan memperhatikan hal tersebut, penggunaan fungsi dengan nilai kembalian dapat membantu menghasilkan program yang lebih aman dan terkontrol.

## Technical Summary
Komponen	Keterangan
Bahasa pemrograman	C++
Konsep utama	Function Return Values
Kata kunci	return
Tipe data	int, float, double, string, dan lainnya
Fungsi	Mengembalikan hasil dari suatu proses
Penggunaan	Perhitungan, pengolahan data, dan penyimpanan hasil
Output	Nilai yang dikembalikan oleh fungsi

## Spesifications
 * Standar Bahasa: Kompatibel dengan semua standar C++ (C++98 hingga C++23).
 * Header Wajib: <iostream> (dan <string> untuk contoh berbasis string).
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
## Reference
W3Schools. (n.d.). C++ function return values. https://www.w3schools.com/cpp/cpp_function_return.asp
W3Schools. (n.d.). C++ functions. https://www.w3schools.com/cpp/cpp_functions.asp
W3Schools. (n.d.). C++ return keyword. https://www.w3schools.com/cpp/cpp_return.asp
