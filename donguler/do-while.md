# C++ Do-While Döngüsü

## Nerede karşılaştım?
C++ dilinde döngüler konusunu çalışırken 1 ile 100 arasındaki çift sayıların toplamını hesaplayan bir program yazarken do-while döngüsüyle karşılaştım.

## Ne öğrendim?
Do-while döngüsünde önce işlemlerin yapıldığını, ardından koşulun kontrol edildiğini öğrendim. While döngüsünden farklı olarak koşul başlangıçta yanlış olsa bile döngü en az bir kez çalışır.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int i = 1;

    do {
        cout << i << " ";
        i++;
    } while (i <= 5);

    return 0;
}
```

Bu program 1'den 5'e kadar olan sayıları ekrana yazdırır.

## Kaynak
[W3Schools - C++ Do While Loop](https://www.w3schools.com/cpp/cpp_do_while_loop.asp)
