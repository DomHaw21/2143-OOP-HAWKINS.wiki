## Definition
A static variable in a class is shared among all objects of that class.
It is created only once and exists for the lifetime of the program.

A static method is a member function that does not operate on any instance of the class.
It can only access static variables and other static methods of the class.

## Example
```cpp
#include <iostream>
using namespace std;

class MathUtils {
public:
    static int square(int number) { // Static method
        return number * number;
    }
};

int main() {
    cout << "Square of 5: " << MathUtils::square(5) << endl; // No object needed
    return 0;
}
