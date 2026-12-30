
---
date: 2026-12-27T22:04:00+07:00
title: "c++ projecst"
group: "c++ language"
sorts: 129
terms: "programming"
owner: widya cahyaning ababil
description: "dokumentasi proyek memberikan panduan dalam membangun aplikasi mini menggunakan C++ sebagai sarana untuk melatih keterampilan pemrograman melalui proyek sederhana."
---

## General  
Membangun proyek merupakan bagian penting dalam mempelajari C++ karena dapat membantu memahami struktur program yang sebenarnya, melatih kemampuan menggabungkan berbagai konsep pemrograman seperti fungsi, perulangan, dan penanganan file, serta meningkatkan keterampilan dalam melakukan debugging dan menyelesaikan masalah. Selain itu, pengalaman membangun proyek juga dapat menjadi bekal untuk menghadapi wawancara kerja dan berbagai latihan pemrograman. Semakin banyak proyek yang dibuat, semakin baik pula pemahaman dan kemampuan dalam menggunakan C++.  

## Attribute
Materi ini mencakup penggunaan fungsi, variabel, percabangan, perulangan, dan operasi aritmetika yang diterapkan dalam berbagai proyek sederhana, seperti kalkulator, buku alamat, daftar tugas, dan program menghitung rata-rata nilai siswa.

## Example 

### code snipet 1 
Menghitung rata rata siswa

   ```
      // This function returns a letter grade based on the average of a student
      char gradeFunction(double avg) {
         if (avg >= 90) return 'A';
        else if (avg >= 80) return 'B';
        else if (avg >= 70) return 'C';
        else if (avg >= 60) return 'D';
        else return 'F';
      }
      
      int main() {
        int count; // Number of grades the user wants to enter
        double sum = 0, grade; // Sum stores total grades, grade holds each input

        // Ask the user to enter total grades between 1 to 5
        cout << "How many grades (1 to 5)? ";
        cin >> count;

        // Validate that count is between 1 and 5
        if (count < 1 || count > 5) {
           cout << "Invalid number. You must enter between 1 and 5 grades.\n";
          return 1;  // Exit
       }

       // Loop to collect each grade
        for (int i = 1; i <= count; i++) {
          cout << "Enter grade " << i << ": ";
          cin >> grade;
          sum += grade;
      }

        // Calculate the average score
        double avg = sum / count;
    
        // Display numeric average
        cout << "Average: " << avg << "\n";

        // Display letter grade
        cout << "Letter grade: " << gradeFunction(avg) << "\n";
        return 0
       } 
   ```   

### code snipet 2
Kalkulator sederhana 

   ```
      #include <iostream>
      using namespace std;

    int main() {
      double a, b;
      char op;

      cout << "Enter first number: ";
      cin >> a;

      cout << "Enter operator (+, -, *, /): ";
      cin >> op;

      cout << "Enter second number: ";
      cin >> b;

      switch (op) {
        case '+':
            cout << "Result: " << a + b;
            break;
        case '-':
            cout << "Result: " << a - b;
            break;
        case '*':
            cout << "Result: " << a * b;
            break;
        case '/':
            if (b != 0)
                cout << "Result: " << a / b;
            else
                cout << "Cannot divide by zero!";
            break;
        default:
            cout << "Invalid operator!";
    }

    return 0;
    }
    
   ```   

### code snipet 3  
Buku alamat 

   ```
      #include <iostream>
      using namespace std;

    int main() {
      string names[3];
      string phones[3];

    for (int i = 0; i < 3; i++) {
        cout << "Enter name: ";
        cin >> names[i];

        cout << "Enter phone number: ";
        cin >> phones[i];
    }

    cout << "\n--- Address Book ---\n";

    for (int i = 0; i < 3; i++) {
        cout << "Name: " << names[i] << endl;
        cout << "Phone: " << phones[i] << endl;
    }

      return 0;
   }
```   
  
### code snipet 4
Daftar tugas (to do list) 

   ```
      #include <iostream>
      using namespace std;

      int main() {
          string tasks[5];
          int count;

    cout << "How many tasks (1-5)? ";
    cin >> count;

    if (count < 1 || count > 5) {
        cout << "Invalid number of tasks!";
        return 1;
    }

    for (int i = 0; i < count; i++) {
        cout << "Enter task " << i + 1 << ": ";
        cin >> tasks[i];
    }

    cout << "\n--- My To-Do List ---\n";

    for (int i = 0; i < count; i++) {
        cout << i + 1 << ". " << tasks[i] << endl;
    }

      return 0;
    }
 ```
  
### code snipet 5
Permainan tebak angka  

   ```
      #include <iostream>
      using namespace std;

      int main() {
        int secretNumber = 7;
        int guess;

          cout << "=== Number Guessing Game ===\n";

      do {
          cout << "Guess the number (1-10): ";
          cin >> guess;

        if (guess > secretNumber) {
            cout << "Too high! Try again.\n";
        } 
        else if (guess < secretNumber) {
            cout << "Too low! Try again.\n";
        } 
        else {
            cout << "Congratulations! You guessed it!\n";
        }

    } while (guess != secretNumber);

    return 0;
    }
  ```  

## Security and Privacy  
Program menerapkan validasi input untuk memastikan jumlah nilai yang dimasukkan. Pemeriksaan ini membantu mencegah kesalahan data dan memastikan proses perhitungan berjalan sesuai ketentuan.

## Technical Summary  
Materi menjelaskan proses pembuatan aplikasi sederhana menggunakan C++ dengan menggabungkan beberapa konsep pemrograman, seperti fungsi, percabangan if-else, perulangan for, dan perhitungan rata-rata untuk menghasilkan nilai angka dan nilai huruf siswa.

## Spesifications  
menggunakan tipe data int, double, dan char. Fungsi gradeFunction() digunakan untuk menentukan nilai huruf berdasarkan hasil rata-rata, mulai dari A hingga F, kemudian menampilkan hasil perhitungan kepada pengguna.

## Compability  

| No. | Aspek              | Keterangan                   |
| --- | ------------------ | ---------------------------- |
| 1   | Bahasa Pemrograman | C++                          |
| 2   | Compiler           | Mendukung standar bahasa C++ |
| 3   | Visual Studio Code | Kompatibel                   |
| 4   | Code::Blocks       | Kompatibel                   |
| 5   | Dev-C++            | Kompatibel                   |
| 6   | Windows            | Didukung                     |
| 7   | Linux              | Didukung                     |
| 8   | macOS              | Didukung                     |

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp
