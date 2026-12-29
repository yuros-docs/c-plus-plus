---
date: 2026-12-29T06:38:00+07:00
title: "c++ data types - real-life example"
group: "c++"
sorts: 133
terms: "programing"
owner: ahmad baihaqi
description: "the application of various c++ data types (int, double, float, char, bool, string) in modeling real-world scenarios such as transactions, product catalogs, and statistical data.
---

## General
Dalam pengembangan perangkat lunak, pemilihan tipe data yang tepat sangat penting untuk merepresentasikan informasi dunia nyata secara akurat dan efisien. Materi **Real-Life Example** pada tipe data C++ menunjukkan bagaimana berbagai tipe data dasar seperti `int`, `float`, `double`, `char`, `bool`, dan `string` dikombinasikan dalam satu program utuh untuk menyelesaikan masalah praktis—seperti menghitung total biaya pembelian, mencatat inventaris, atau memantau kondisi operasional.

Dengan menggunakan tipe data yang sesuai untuk masing-masing atribut nyata, program dapat meminimalkan pemborosan memori sekaligus mencegah kesalahan logika seperti hilangnya angka desimal pada perhitungan harga atau persentase.

## Attribute
- **Multi-Type Integration**: Menggabungkan beberapa tipe data sekaligus (`int`, `double`, `char`, `bool`, `string`) untuk mendeskripsikan satu objek atau transaksi dunia nyata secara lengkap.
- **Data Accuracy**: Memakai `double` atau `float` untuk nilai pecahan (harga, berat, rata-rata) dan `int` untuk jumlah diskrit (kuantitas barang, nomor antrean).
- **Symbolic Encoding**: Memanfaatkan `char` untuk kode tunggal yang menghemat memori (seperti kode mata uang, grade, atau kategori rak).
- **Status Flagging**: Menggunakan `bool` untuk merepresentasikan kondisi biner seperti status pembayaran lunas, ketersediaan stok, atau keanggotaan aktif.
- **Human-Readable Output**: Menggabungkan variabel bertipe data berbeda dengan teks keterangan menggunakan `cout` agar hasilnya mudah dipahami pengguna akhir.

## Example

### code snipet 1
Menghitung total biaya peminjaman dan denda keterlambatan buku dengan mengombinasikan `int`, `double`, `char`, dan `bool`.
```cpp
#include <iostream>
using namespace std;

int main() {
  int jumlahBuku = 3;
  double dendaPerHari = 2500.0;
  int hariTelat = 2;
  char simbolMataUang = 'R';
  bool sudahBayar = false;

  double totalDenda = jumlahBuku * dendaPerHari * hariTelat;

  cout << "Jumlah buku : " << jumlahBuku << "\n";
  cout << "Total denda : " << simbolMataUang << "p" << totalDenda << "\n";
  cout << "Status lunas (1=Ya, 0=Tidak): " << sudahBayar << "\n";
  return 0;
}
```

### code snipet 2
Mencatat ringkasan berat dan estimasi biaya pengiriman paket logistik.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string kotaTujuan = "Bandung";
  int jumlahKoli = 2;
  float beratPerKoliKg = 3.5f;
  double tarifPerKg = 12000.0;

  double totalBerat = jumlahKoli * beratPerKoliKg;
  double biayaKirim = totalBerat * tarifPerKg;

  cout << "Tujuan      : " << kotaTujuan << "\n";
  cout << "Total berat : " << totalBerat << " kg\n";
  cout << "Biaya kirim : Rp" << biayaKirim << "\n";
  return 0;
}
```

### code snipet 3
Menghitung kapasitas pemakaian ruang penyimpanan server dalam bentuk persentase.
```cpp
#include <iostream>
using namespace std;

int main() {
  double kapasitasTotalGB = 500.0;
  double ruangTerpakaiGB = 327.5;
  double sisaRuangGB = kapasitasTotalGB - ruangTerpakaiGB;
  double persenTerpakai = (ruangTerpakaiGB / kapasitasTotalGB) * 100.0;

  cout << "Sisa ruang   : " << sisaRuangGB << " GB\n";
  cout << "Terpakai     : " << persenTerpakai << "%\n";
  return 0;
}
```

### code snipet 4
Menampilkan profil singkat pengunjung dan status kelayakan tarif pelajar di sebuah museum.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
  string namaPengunjung = "Raka";
  int usia = 19;
  char kategoriTiket = 'P'; // P = Pelajar
  bool aktif = true;
  double hargaTiket = 10000.0;

  cout << "Pengunjung : " << namaPengunjung << " (" << usia << " thn)\n";
  cout << "Kategori   : " << kategoriTiket << "\n";
  cout << "Kartu Aktif: " << aktif << "\n";
  cout << "Tarif      : Rp" << hargaTiket << "\n";
  return 0;
}
```

### code snipet 5
Mencatat dan menghitung rata-rata penjualan harian kopi dalam satu akhir pekan.
```cpp
#include <iostream>
using namespace std;

int main() {
  int cupJumat = 120;
  int cupSabtu = 185;
  int cupMinggu = 160;
  double rataRata = (cupJumat + cupSabtu + cupMinggu) / 3.0;

  cout << "Total terjual : " << (cupJumat + cupSabtu + cupMinggu) << " cup\n";
  cout << "Rata-rata/hari: " << rataRata << " cup\n";
  return 0;
}
```

## Security and Privacy
- **Preventing Precision Errors in Finance**: Pada aplikasi nyata berskala besar, hindari menggunakan `float`/`double` untuk transaksi keuangan kritis karena pembulatan biner; gunakan bilangan bulat (*integer*) dalam satuan terkecil (misalnya rupiah atau sen).
- **Avoid Data Exposure**: Saat memodelkan data nyata seperti identitas pelanggan atau akun, pastikan informasi pribadi sensitif tidak dicetak langsung ke log publik maupun disimpan secara *hardcoded*.
- **Range & Overflow Safety**: Pilih tipe data yang cukup besar (misal `long long` untuk nomor identitas atau total transaksi miliaran) agar tidak terjadi *integer overflow* yang merusak akurasi laporan.

## Technical Summary
- **Memory Allocation Footprint**: Setiap tipe data menempati ukuran tetap sesuai arsitektur (`int` umumnya 4 byte, `double` 8 byte, `float` 4 byte, `char` 1 byte, `bool` 1 byte).
- **Implicit Type Promotion**: Ketika `int` dioperasikan bersama `double` atau `float` (seperti `jumlahBuku * dendaPerHari`), C++ secara otomatis mempromosikan `int` ke tipe *floating-point* agar hasil perhitungan tidak kehilangan angka di belakang koma.
- **Formatting Control**: Untuk tampilan harga atau persentase yang lebih rapi di dunia nyata, keluaran `cout` sering dikombinasikan dengan `fixed` dan `setprecision(n)` dari `<iomanip>`.

## Spesifications
- **Language**: C++ (standar C++98 hingga C++23).
- **Data Types Applied**: `int`, `float`, `double`, `char`, `bool`, dan `std::string`.
- **Standard Headers**: `<iostream>` untuk operasi I/O serta `<string>` untuk teks.
- **Arithmetic Operators**: Menggunakan `+`, `-`, `*`, `/` untuk kalkulasi langsung antar variabel.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **C++98 / C++03** | Didukung Penuh | Seluruh kombinasi tipe data dasar dan `std::string` didukung penuh. |
| **C++11 / C++14 / C++17 / C++20 / C++23** | Didukung Penuh | Kompatibel penuh serta mendukung inisialisasi kurung kurawal `{}` dan `auto`. |
| **C (C89/C99/C11/C23)** | Didukung Sebagian | Tipe numerik dan `char` sama, tetapi `std::string` dan `std::cout` tidak tersedia di C. |
| **GCC (g++) / Clang / MSVC** | Didukung Penuh | Seluruh *compiler* utama C++ mengeksekusi contoh ini secara seragam. |
| **Python / Java / JavaScript** | Konsep Serupa | Konsep pemodelan data nyata dengan tipe data sesuai kebutuhan berlaku di semua bahasa modern. |

## Reference
- W3Schools. (n.d.). *C++ data types examples*. https://www.w3schools.com/cpp/cpp_data_types_reallife.asp
- ISO/IEC. (2020). *Programming languages — C++* (ISO/IEC Standard No. 14882:2020). International Organization for Standardization. https://www.iso.org/standard/79358.html
