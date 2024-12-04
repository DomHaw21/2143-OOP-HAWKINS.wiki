## Definition
Operator Overloading allows developers/programmers to redefine the functionality of standard operators (e.g., +, -, *, ==, etc.) for user-defined types, such as classes or structs. This makes code more intuitive and enables custom objects to interact naturally using familiar operators.

There are some rules that must be followed:
- You can only overload existing ones
- You cannot change the precedence or associativity of operators
- Overloading Must Respect Operand Count

## Example
```cpp
#include <iostream>
class Point {
private:
    int x, y;

public:
    Point(int xVal, int yVal) : x(xVal), y(yVal) {}

    Point operator+(const Point& other) const {
        return Point(x + other.x, y + other.y);
    }

    void display() const {
        std::cout << "(" << x << ", " << y << ")" << std::endl;
    }
};

int main() {
    Point p1(1, 2), p2(3, 4);
    Point p3 = p1 + p2;

    p3.display();  // Output: (4, 6)

    return 0;
}
