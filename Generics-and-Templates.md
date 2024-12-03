## Definition
Generics refer to a programming feature that allows you to write code that can work with any data type. In C++, this is implemented using templates. Templates enable you to write type-independent classes and functions, making your code more reusable and flexible.

## Example
```cpp
#include <iostream>

template <typename T>
void swapValues(T& a, T& b) {
    T temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 10, y = 20;
    std::cout << "Before swap: x = " << x << ", y = " << y << "\n";

    swapValues(x, y);
    std::cout << "After swap: x = " << x << ", y = " << y << "\n";

    return 0;
}
