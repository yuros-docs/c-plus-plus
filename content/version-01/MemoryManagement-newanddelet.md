---
date: 2026-12-28
title: New and Delete
group: Memory Mgmt
sorts: 10
terms: programing 
owner: Nayla Nurhafizah 
description: untuk mengalokasikan dan membebaskan memori secara dinamis.
---

## General
New dan delete digunakan untuk mengatur penggunaan memori secara manual. new berfungsi untuk menyediakan ruang memori baru ketika program berjalan, sedangkan delete untuk mengembalikan memori yang sudah tidak diperlukan.

**The new Keyword**
Digunakan untuk membuat ruang memori secara manual saat program berjalan. Hasilnya berupa alamat memori, yang disimpan di pointer.
Contoh:
    int* ptr = new int;     //ruang memori baru untuk satu bilangan integer, lalu menyimpan alamay memori ke dalam pointer.
    *ptr = 35;              //memasukkan nilai 35 ke dalam ruang memori ptr
    cout << *ptr;           //menampilkan nilai yang tersimpan dalam memori, 35

**The delete Keyword**
Ketika menggunakan new untuk membuat ruang memori, lalu perlu keyword delete untuk mengembalikannya setelah selesai digunakan. 
Contoh:
    delete ptr; 

Jika lupa menggunakan delete, program mungkin tetap berjalan, tetapi penggunaan memorinya bisa terus bertambah seiring waktu. Kondisi ini disebut memory leak, ketika memori yang sudah tidak digunakan tidak dikembalikan sehingga dapat membuat program menjadi lambat bahkan mengalami crash.

## Attribute
**Menggunakan new and delete dengan arrays**
Selain untuk satu variabel, new juga dapat digunakan untuk membuat array secara dinamis. Array dinamis berguna ketika jumlah elemen yang dibutuhkan belum diketahui sejak awal program dan baru ditentukan berdasarkan masukan dari pengguna.
Catatan: untuk satu variabel, gunakan new dan delete. Untuk array, gunakan new[] dan delete [].
Contoh program:
    #include <iostream>
    #include <string>
    using namespace std;

    int main() {
      int numGuests;                                                    //variabel menyimpan jumlah tamu
      cout << "How many guests? ";                                      //menampilkan permintaan jumlah tamu
      cin >> numGuests;                                                 //menerima jumlah tamu

     if (numGuests <= 0) {                                              //memeriksa jumlah tamu kurang dari atau sama dengan 0
      cout << "Number of guests must be at least 1.\n";                 //menampilkan pesan jika jumlah tamu tidak valid
      return 0;                                                         //menghentikan program program jika jumlah tamu tidak valid
     }

    string* guests = new string[numGuests];                             //membuat array dinamis menyimpan nama tamu sesuai jumlah yang dimasukkan pengguna

    cin.ignore();                                                       //mengabaikan karakter enter yang tersisa setelah pengguna memasukkan jumlah tamu

  
    for (int i = 0; i < numGuests; i++) {                               //melakukan perulangan untuk memasukkan nama setiap tamu
    cout << "Enter name for guest " << (i + 1) << ": ";                 //menampilkan permintaan nama tamu berdasarkan urutannya
    getline(cin, guests[i]); // Read the full name (including spaces)   //menerima nama tamu secara lengkap termasuk nama spasi
     }

  // Show all guests
    cout << "\nGuests checked in:\n";                                   //menampilkan judul daftar tamu yang sudah masuk
    for (int i = 0; i < numGuests; i++) {                               //melakukan perulangan untuk memasukkan nama setiap tamu
    cout << guests[i] << "\n";                                          //menampilkan nama setiap tamu
     }

    delete[] guests; // Clean up memory                                 //mengembalikan ruang memori yang digunakan oleh array dinamis
    return 0;                                                           //mengakhiri progrram
    }   

Output:
    How many guests? 3
    Enter name for guest 1: John Doe
    Enter name for guest 2: Liam Spurs
    Enter name for guest 3: Jenny Kasp
    Guests checked in:
    John Doe
    Liam Spurs
    Jenny Kasp

**Ketika menggunakan new**
Dalam kebanyakan kasus, kita tidak perlu menggunakan new karena C++ sudah mengatur memori secara otomatis untuk variabel biasa.
Contoh:
    int age = 35;
    string name = "John";
Variabel age digunakan untuk menyimpan angka 35, sedangkan variabel name digunakan untuk menyimpan John. Keduanya tidak membutuhkan new karena pengelolaan memorinya dilakukan secara otomatis oleh C++.

Namun, terkadang kita perlu mengatur memori sendiri, terutama ketika:
    Jumlah memori yang dibutuhkan belum diketahui sejak awal, seperti jumlah tamu atau nilai.
    Ingin membuat ruang memori ketika program sedang berjalan berdasarkan masukan pengguna.
    Perlu menyimpan data dalam jumlah besar atau dengan ukuran yang fleksibel.
    Membutuhkan kendali penuh terhadap penggunaan memori, misalnya pada program yang membutuhkan kinerja tinggi.
Dalam kondisi tersebut, new digunakan untuk menyediakan ruang memori, sedangkan delete digunakan untuk mengembalikannya setelah selesai digunakan.

## Example
5 Contoh program:
1. Menyimpan nama situs
#include <iostream>
#include <string>
using namespace std;

int main() {
  int numSites;
  cout << "How many historical sites? ";
  cin >> numSites;

  if (numSites <= 0) {
    cout << "Number of sites must be at least 1.\n";
    return 0;
  }

  string* sites = new string[numSites];

  cin.ignore();

  for (int i = 0; i < numSites; i++) {
    cout << "Enter site " << (i + 1) << ": ";
    getline(cin, sites[i]);
  }

  cout << "\nHistorical Site List:\n";
  for (int i = 0; i < numSites; i++) {
    cout << sites[i] << "\n";
  }

  delete[] sites;
  return 0;
}

    Output:
    How many historical sites? 3
    Enter site 1: Borobudur Temple
    Enter site 2: Prambanan Temple
    Enter site 3: Kota Tua Jakarta

    Historical site list:
    Borobudur Temple
    Prambanan Temple
    Kota Tua Jakarta

2. Menyimpan nama kapal
#include <iostream>
#include <string>
using namespace std;

int main() {
  int numShips;
  cout << "How many ships? ";
  cin >> numShips;

  if (numShips <= 0) {
    cout << "Number of ships must be at least 1.\n";
    return 0;
  }

  string* ships = new string[numShips];

  cin.ignore();

  for (int i = 0; i < numShips; i++) {
    cout << "Enter ship " << (i + 1) << ": ";
    getline(cin, ships[i]);
  }

  
  cout << "\nShip List:\n";
  for (int i = 0; i < numShips; i++) {
    cout << ships[i] << "\n";
  }

  delete[] ships;
  return 0;
}

    Output:
    Output:
    How many ships? 3
    Enter ship 1: Titanic
    Enter ship 2: Queen Mary
    Enter ship 3: Black Pearl

    Ship list:
    Titanic
    Queen Mary
    Black Pearl

3. Menyimpan nama kain 
#include <iostream>
#include <string>
using namespace std;

int main() {
  int numFabrics;
  cout << "How many fabrics? ";
  cin >> numFabrics;

  if (numFabrics <= 0) {
    cout << "Number of fabrics must be at least 1.\n";
    return 0;
  }

  string* fabrics = new string[numFabrics];

  cin.ignore();

  for (int i = 0; i < numFabrics; i++) {
    cout << "Enter fabric " << (i + 1) << ": ";
    getline(cin, fabrics[i]);
  }

  cout << "\nTraditional fabrics:\n";
  for (int i = 0; i < numFabrics; i++) {
    cout << fabrics[i] << "\n";
  }

  delete[] fabrics;
  return 0;
}

    Output: 
    How many fabrics? 3
    Enter fabrics 1: Batik
    Enter fabrics 2: Songket
    Enter fabrics 3: Ulos

    Tradisional fabrics:
    Batik
    Songket
    Ulos

4. Menyimpan nama Teh
#include <iostream>
#include <string>
using namespace std;

int main() {
  int numTeas;
  cout << "How many teas? ";
  cin >> numTeas;

  if (numTeas <= 0) {
    cout << "Number of teas must be at least 1.\n";
    return 0;
  }

  string* teas = new string[numTeas];

  cin.ignore();

  for (int i = 0; i < numTeas; i++) {
    cout << "Enter tea " << (i + 1) << ": ";
    getline(cin, teas[i]);
  }

  cout << "\nTea varieties:\n";
  for (int i = 0; i < numTeas; i++) {
    cout << teas[i] << "\n";
  }

  delete[] teas;
  return 0;
}

    Output:
    Output: 
    How many teas? 3
    Enter tea 1: Green Tea
    Enter tea 2: Black Tea
    Enter tea 3: White Tea

    Tea varieties:
    Green Tea
    Black Tea
    White Tea

5. Menyimpan nama museum
#include <iostream>
#include <string>
using namespace std;

int main() {
  int numMuseums;
  cout << "How many museums? ";
  cin >> numMuseums;


  if (numMuseums <= 0) {
    cout << "Number of museums must be at least 1.\n";
    return 0;
  }

  string* museums = new string[numMuseums];

  cin.ignore();

  for (int i = 0; i < numMuseums; i++) {
    cout << "Enter museum " << (i + 1) << ": ";
    getline(cin, museums[i]);
  }

  cout << "\nMuseum List:\n";
  for (int i = 0; i < numMuseums; i++) {
    cout << museums[i] << "\n";
  }

  delete[] museums;
  return 0;
}

    Output:
    How many museums? 3
    Enter museum 1: Museum Wayang
    Enter museum 2: Museum Nasional
    Enter museum 3: Museum Tekstil

    Museum List:
    Museum Wayang
    Museum Nasional
    Museum Tekstil


## Security and Privacy
Memori yang dibuat dengan `new` harus dikembalikan dengan `delete` atau `delete[]` agar tidak terjadi memory leak yang membuat program lambat atau crash. Data masukan pengguna, seperti nama tamu, sebaiknya dipakai seperlunya.

## Technical Summary
Pembahasan ini menjelaskan `new` dan `delete` untuk mengalokasikan dan membebaskan memori dinamis, termasuk pada *array*, serta risiko memory leak.

## Spesifications
Alokasi: `new`, `new[]`
Pembebasan: `delete`, `delete[]`
Tipe data: `int`, `string`
Perulangan: `for`

## Compability
`new` dan `delete` digunakan bersama pointer, array, dan perulangan. 

## Reverances
W3Schools - C++ Memory Mgmt - new and delete. https://www.w3schools.com/cpp/cpp_memory_management_new.asp
