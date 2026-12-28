---
date: 2026-12-28
title: Default parameters
group: Functions
sorts: 14
terms: programing 
owner: Nayla Nurhafizah 
description: untuk memberikan nilai bawaan pada parameter fungsi jika tidak ada argumen yang diberikan.
---

## General
Fungsi dapat menggunakan parameter yang sudah memiliki nilai awal atau disebut Default Parameter. Nilai tersebut ditentukan ketika fungsi dibuat dengan menggunakan tanda sama dengan (=) setelah nama parameter. Funngsi dipanggil tanpa memberikan argumen, program akan secara otomatis menggunakan nilai default yang suda ditentukan sebelumnya. 

## Attribute
Kode program:
void myFunction(string country = "Norway") {
    cout << country << "\n";
}

int main() {
    myFunction("Sweden");
    myFunction("India");
    myFunction();
    myFunction("USA");
    return 0;
}

Output
Sweden
India
Norway
USA

Pada fungsi myFunction() memiliki parameter bernama country dengan nilai default "Norway". Ktika fungsi dipanggil dengan argumen "Sweden", "India", dan "USA", program akan menampilkan nilai yang diberikan. Namun, ketika fungsi dipanggil tanpa argumen seperti myFunction() secara otomatis menggunakan nilai default, yaitu, "Norway".

## Example
5 Contoh Program
1. Nama jurusan 
void myFunction(string subject = "Library Science") {
    cout << subject << "\n";
}

int main() {
    myFunction("Museum");
    myFunction("Archive");
    myFunction();
    myFunction("English");
    return 0;
}

    Output:
    Museum
    Archive
    Library Science
    English

2. Nama warna
void myFunction(string color = "Hijau Tosca") {
    cout << color << "\n";
}

int main() {
    myFunction("Putih");
    myFunction("Biru Tua");
    myFunction();
    myFunction("Merah Muda");
    return 0;
}

    Output:
    Putih
    Biru Tua
    Hijau Tosca
    Merah muda

3. Nama minuman
void myFunction(string drink= "Matcha") {
    cout << drink << "\n";
}

int main() {
    myFunction("Kopi");
    myFunction("Teh Susu");
    myFunction();
    myFunction("Jus Buah");
    return 0;
}

    Output:
    Kopi
    Teh Susu
    Matcha
    Jus Buah

4. Nama kendaraan 
void myFunction(string vehicle = "Bus") {
    cout << vehicle << "\n";
}

int main() {
    myFunction("Motor");
    myFunction("Mobil");
    myFunction();
    myFunction("Sepeda");
    return 0;
}

    Output:
    Motor
    Mobil
    Bus
    Sepeda

5. Nama makanan 
void myFunction(string food = "Mie Ayam") {
    cout << food << "\n";
}

int main() {
    myFunction("Nasi Goreng");
    myFunction("Bakso");
    myFunction();
    myFunction("Ketoprak");
    return 0;
}

    Output:
    Nasi Goreng
    Bakso
    Mie Ayam
    Ketoprak

## Security and Privacy
Nilai default dipakai otomatis ketika fungsi dipanggil tanpa argumen. Pastikan nilai default yang ditentukan memang sesuai agar hasil yang ditampilkan tidak keliru.

## Technical Summary
Pembahasan ini menjelaskan default parameter, yaitu nilai bawaan yang digunakan ketika fungsi dipanggil tanpa argumen.

## Spesifications
Tipe data: `string`
Deklarasi: `tipe parameter = nilai`
Pemanggilan: dengan atau tanpa argumen

## Compability
Default parameter didukung compiler C++ seperti GCC, Clang, dan MSVC serta dapat digunakan pada fungsi dan class. 

## Reverances
W3Schools - C++ Function-Default Parameters. https://www.w3schools.com/cpp/cpp_function_default.asp 
