## Definition
Polymorphism refers to the ability of a function, object, or method to take on multiple forms. It allows objects of different classes to be treated as objects of a common base class, enabling flexibility and reusability in code.

It is primarily achieved through inheritance and comes in two main types: compile-time (static) and runtime (dynamic) polymorphism

## Example
```cpp
#include <iostream>
using namespace std;

class Math {
public:
    // Function overloading
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
};

int main() {
    Math math;
    cout << "Integer addition: " << math.add(5, 10) << endl;  // Calls add(int, int)
    cout << "Double addition: " << math.add(2.5, 3.7) << endl; // Calls add(double, double)
    return 0;
}
