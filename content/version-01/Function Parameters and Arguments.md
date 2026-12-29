---
date: 2026-12-28
title: Function Parameters and Arguments
group: Function
sorts: 13
terms: programing 
owner: Nayla Nurhafizah 
description: untuk menggabungkan beberapa tipe data berbeda dalam satu kelompok 
---

## General
Informasi dapat diberikan kepada sebuah fungsi melalui parameter. Parameter ini bisa diibaratkan sebagai wadah kosong yang disiapkan untuk menerima data dari luar agar dapat diolah di dalam fungsi. Parameter berfungsi seperti variabel dan dituliskan setelah nama fungsi, tepatnya di dalam tanda kurung (). Jumlah parameter yang digunakan bisa loebih dari satu sesuai kebutuuhan, dengan setiap parameter dipisahkan menggunakan tanda koma. Misalnya, sebuah fungsi dapat menerima parameter berupa nama seseorang. Nama tersebut kemudian digunakan di dalam fungsi untuk menampilkan informasi tertentu.

## Attribute
Kode program:
        void myFunction(string fname) {
           cout << fname << " Refsnes\n";
        }

        int main() {
          myFunction("Liam");
          myFunction("Jenny");
          myFunction("Anja");
         return 0;
        }

        Output:
         Liam Refsnes
         Jenny Refsnes
         Anja Refsnes

Pada kode fname merupakan parameter yang digunakan untuk menerima nama yang diberikan saat fungsi dipanggil. Nama seperti Liam, Jenny, Anja menjadi argumen yang dikirimkan ke dalam fungsi. Sementara itu, kata Refsnes ditulis langsung ke dalam kode fungsi sebagai teks tambahan yang akan ditampilkan setelah nama. Ketika fungsi dipanggil dengan nama Liam hasil yang ditampilkan adalah Lia, Refsnes.

## Example
5 Contoh Program:
1. Nama
void void myFunction(string fname) {
    cout << hai << name <<"\n";
}
int main() {
    myFunction("Nanay");
    myFunction("Fiza");
    myFunction("Irfan");
    return 0;
}

    Output
    Hai Nanay
    Hai Fiza
    Hai Irfan

2. Nama kota dan Negara
void void myFunction(string city, string country) {
    cout << city << ", " << country <<"\n";
}
int main() {
    myFunction("Depok", "Indonesia");
    myFunction("Tokyo", "Japan");
    myFunction("Bangkok", "Thailand");
    return 0;

    Output
    Depok, Indonesia
    Tokyo, Japan
    Bangkok, Thailand

3. Nama buah
void void myFunction(string fruit) {
    cout << fruit << "\n";
}
int main() {
    myFunction("Semangka");
    myFunction("Rambutan");
    myFunction("Manggis");
    return 0;
}

    Output
    Semangka
    Rambutan
    Manggis

4. Nilai siswa
void void myFunction(string student, int score) {
    cout << student << "get" << score " points.\n";
}
int main() {
    myFunction("Nanay", 100);
    myFunction("Fiza", 90);
    myFunction("Irfan", 79);
    return 0;
}

    Output
    Nanay get 100 points
    Fiza get 90 points
    Irfan get 79 points

5. Nama hewan
void void myFunction(string animal) {
    cout << "I have a" << animal << "\n";
}
int main() {
    myFunction("Kelinci");
    myFunction("Panda");
    myFunction("Capybara");
    return 0;
}

    Output
    I have a Kelinci
    I have a Panda
    I have Capybara

## Security and Privacy
Parameter menerima data dari luar fungsi, seperti nama dan nilai siswa. Kirim argumen yang sesuai dengan parameter, dan tampilkan data pribadi hanya jika diperlukan.

## Technical Summary
Pembahasan ini menjelaskan parameter dan argumen untuk mengirim data ke dalam fungsi, baik satu maupun beberapa nilai.

## Specifications
Tipe data: `string`, `int`
Parameter: variabel pada definisi fungsi
Argumen: nilai saat fungsi dipanggil
Pemisah: koma

## Compability
Parameter fungsi dapat menggunakan berbagai tipe data, termasuk array, reference, pointer, dan struct. Bahasa C juga mendukung parameter.

## Reverances
W3Schools - C++ Functions Parameters and Arguments.(https://www.w3schools.com/cpp/cpp_function_param.asp)
