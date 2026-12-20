# C++ Vector
## Nerede karşılaştım?
C++ dersinde eleman sayısı önceden belli olmayan verileri tutmam gereken bir alıştırmada karşılaştım.
## Ne öğrendim?
Vector, boyutu çalışırken değişebilen dizi benzeri bir yapıdır. push_back() ile sona eleman eklenir, size() ile eleman sayısı bulunur ve elemanlara indeksle erişilir.
## Örnek
```
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> sayilar = {10, 20};
    sayilar.push_back(30);
    cout << sayilar[2] << endl;
    cout << sayilar.size() << endl;
    return 0;
}
```
## Kaynak
[cppreference std::vector](https://en.cppreference.com/w/cpp/container/vector)
