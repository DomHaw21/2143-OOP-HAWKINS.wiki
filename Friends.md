## Definition
The friend keyword allows a function or another class to access the private and protected members of a class. This is useful for granting special access to specific functions or classes while maintaining encapsulation for all other code.


## Example
```cpp
#include <iostream>

class Box {
private:
    double width;

public:
    // Constructor
    Box(double w) : width(w) {}

    // Declare a friend function
    friend double getWidth(const Box& b);  // Non-member function
};

// Definition of the friend function
double getWidth(const Box& b) {
    return b.width;  // Access private member
}

int main() {
    Box box(10.5);

    // Using the friend function
    std::cout << "Width of the box: " << getWidth(box) << "\n";

    return 0;
}
