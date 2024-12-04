## Definition
Overloading refers to the ability to define multiple functions, constructors, or operators with the same name but with different parameters or implementations. It allows programmers to create versatile and intuitive interfaces for objects and functions.

Different types of overloading consist of:
- Function
- Operator
- Constructor

## Example
```cpp
#include <iostream>
using namespace std;

class Rectangle {
private:
    int width, height;
public:
    // Constructor with no parameters
    Rectangle() : width(0), height(0) {}

    // Constructor with two parameters
    Rectangle(int w, int h) : width(w), height(h) {}

    int area() {
        return width * height;
    }
};

int main() {
    Rectangle r1;           // Calls default constructor
    Rectangle r2(10, 20);   // Calls parameterized constructor

    cout << "Area of r1: " << r1.area() << endl;  // Output: Area of r1: 0
    cout << "Area of r2: " << r2.area() << endl;  // Output: Area of r2: 200
    return 0;
}
