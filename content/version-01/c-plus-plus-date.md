| Date | 2026-12-27   |
| :--- | --- |
| Title |C++ Date|
| Group |C++ Language
| Sorts |3
| Terms |Programing
| Owner | Widya Cahyaning Ababil
|Description | Dokumentasi penggunaan Pustaka ctime pada C++ untuk mengelola tanggal dan waktu
---
## General  
Pustaka ctime pada C++ digunakan untuk mengelola informasi tanggal dan waktu. Pustaka ini menyediakan berbagai fungsi untuk mendapatkan, mengukur, dan menampilkan waktu saat ini. Salah satu fungsi yang digunakan adalah time() untuk mendapatkan timestamp dan ctime() untuk mengubah timestamp menjadi tampilan tanggal dan waktu yang mudah dibaca.  

## Attribute
Dokumentasi ini menggunakan bahasa pemrograman C++ dengan library `<ctime>`. Header yang digunakan adalah `<ctime>`, dengan tipe data `time_t` serta fungsi `time()` dan `ctime()` untuk mengambil dan menampilkan informasi tanggal dan waktu.

## Example 
### code snipet 1  
Tampilkan tanggal dan waktu saat ini

      // Get the timestamp for the current date and time
      time_t timestamp;
      time(&timestamp);

      // Display the date and time represented by the timestamp
      cout << ctime(&timestamp);

### code snipet 2
Membuat Stempel Waktu  
Untuk membaca dari sebuah file, gunakan kelas `read` atau ifstream` fstream read`, dan nama file tersebut.  
Perhatikan bahwa kita juga menggunakan whileperulangan bersama dengan getline()fungsi (yang termasuk dalam ifstreamkelas tersebut) untuk membaca file baris demi baris, dan untuk mencetak isi file:

      struct tm datetime;
      time_t timestamp;

      datetime.tm_year = 2023 - 1900; // Number of years since 1900
      datetime.tm_mon = 12 - 1; // Number of months since January
      datetime.tm_mday = 17;
      datetime.tm_hour = 12;
      datetime.tm_min = 30;
      datetime.tm_sec = 1;
      // Daylight Savings must be specified
      // -1 uses the computer's timezone setting
      datetime.tm_isdst = -1;

      timestamp = mktime(&datetime);

      cout << ctime(&timestamp);

### code snipet 3  
Membuat Struktur Tanggal dan Waktu  

  
      // Create the datetime structure and use mktime to fill in the missing members
      struct tm datetime;
      datetime.tm_year = 2023 - 1900; // Number of years since 1900
      datetime.tm_mon = 12 - 1; // Number of months since January
      datetime.tm_mday = 17;
      datetime.tm_hour = 0; datetime.tm_min = 0; datetime.tm_sec = 0;
      datetime.tm_isdst = -1;
      mktime(&datetime);

      string weekdays[] = {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"};

      cout << "The date is on a " << weekdays[datetime.tm_wday];    

      
### code snipet 4
Tampilkan Tanggal

      time_t timestamp = time(NULL);
      struct tm datetime = *localtime(&timestamp);

      cout << asctime(&datetime);

### code snipet 5  
Mengukur Waktu  

      time_t now;
      time_t nextyear;
      struct tm datetime;

      now = time(NULL);
      datetime = *localtime(&now);
      datetime.tm_year = datetime.tm_year + 1;
      datetime.tm_mon = 0;
      datetime.tm_mday = 1;
      datetime.tm_hour = 0; datetime.tm_min = 0; datetime.tm_sec = 0;
      datetime.tm_isdst = -1;
      nextyear = mktime(&datetime);

      int diff = difftime(nextyear, now);

      cout << diff << " seconds until next year";


## Security and Privacy  
Penggunaan <ctime> perlu memperhatikan pengelolaan informasi waktu, terutama jika digunakan untuk mencatat aktivitas atau data pengguna yang bersifat pribadi.

## Technical Summary  
Pustaka <ctime> menyediakan fungsi untuk mengambil, mengolah, dan menampilkan informasi tanggal serta waktu dalam program C++.

## Spesifications  
Spesifikasi teknis meliputi bahasa C++, header <ctime>, tipe data time_t, serta fungsi time() dan ctime().

## Compability  
Library <ctime> kompatibel dengan berbagai compiler C++, seperti GCC, Clang, dan Microsoft Visual C++, serta dapat digunakan pada berbagai IDE yang mendukung C++.

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
