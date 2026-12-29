| Date |2026-12-27 22:04:00 +07:00|
| :--- | --- |
| Title | "C++ Templates"  |
| Group |"C++ Language"
| Sorts | 1
| terms | "Programming"
| 0wner | Widya Cahyaning Ababil
|Description | Dokumentasi C++ Templates fungsi dan kelas
---
## General  
Template memungkinkan programmer membuat fungsi atau kelas yang dapat digunakan untuk mengolah berbagai jenis tipe data dan penggunaan template dapat mengurangi penulisan kode yang berulang serta meningkatkan fleksibilitas program.
Penggunaan templat membantu programmer menghindari penulisan logika program yang sama untuk berbagai tipe data, sehingga kode menjadi lebih sederhana, mudah digunakan kembali, dan mendukung penerapan pemrograman generik.

## Attribute
kata kunci typename/class, tipe T, pemanggilan eksplisit/implisit, syarat operator +, header

## Example 

### code snipet 1 
Template fungsi C++

      template <typename T>
      T add(T a, T b) {
        return a + b;
      }

      int main() {
        cout << add<int>(5, 3) << "\n";
        cout << add<double>(2.5, 1.5) << "\n";
        return 0;
      }


### code snipet 2

      template <typename T>
        T add(T a, T b) {
          return a + b;
      }

        int main() {
          cout << add<int>(6, 4) << "\n";
          cout << add<double>(3, 2) << "\n";
          return 0;
      }
      
### code snipet 3
Templat Kelas C++

    template <typename T>
    class Box {
      public:
        T value;
        Box(T v) {
          value = v;
    }
    void show() {
      cout << "Value: " << value << "\n";
      }
    };

    int main() {
      Box<int> intBox(50);
      Box<string> strBox("Hello");

      intBox.show();
      strBox.show();
      return 0;
    }

### code snipet 4

    template <typename T>
    class Box {
      public:
        T value;
        Box(T v) {
          value = v;
    }
        void show() {
        cout << "Value: " << value << "\n";
      }
    };

    int main() {
      Box<int> intBox(60);
      Box<string> strBox("Belajar C++");

      intBox.show();
      strBox.show();
      return 0;
    }      
    

### code snipet 5 

    template <typename T1, typename T2>
    class Pair {
      public:
        T1 first;
        T2 second;

        Pair(T1 a, T2 b) {
          first = a;
          second = b;
        }

        void display() {
          cout << "First: " << first << ", Second: " << second << "\n";
        }
    };

    int main() {
      Pair<string, int> person("John", 30);
      Pair<int, double> score(51, 9.5);

      person.display();
      score.display();

      return 0;
    }
  
## Security and Privacy  


## Technical Summary  
Template merupakan fitur dalam pemrograman yang memudahkan programmer membuat fungsi atau kelas untuk berbagai jenis data. Penggunaan template dapat mengurangi pengulangan kode, membuat program lebih sederhana, serta meningkatkan fleksibilitas dan efisiensi dalam penulisan program.

## Spesifications  
standar bahasa/fitur spesifik halaman (C++98 hingga C++20 Concepts).

## Compability  
Kompatibilitas kompiler (GCC, Clang, MSVC), STL, dan batas interoperabilitas dengan C murni (extern "C").

## Reference
W3Schools. (n.d.). C++ tutorial. https://www.w3schools.com/cpp/default.asp 
