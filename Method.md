## Definition
A method is a function that is defined inside a class in C++. It operates on the data members (attributes) of that class and provides the behavior or functionality of the objects of the class.

## Example
```cpp
#include <iostream>
using namespace std;

class Rectangle {
private:
    int width, height; // Data members

public:
    // Constructor (a special method)
    Rectangle(int w, int h) : width(w), height(h) {}

    // Method to calculate area
    int calculateArea() {
        return width * height;
    }

    // Method to display dimensions
    void display() {
        cout << "Width: " << width << ", Height: " << height << endl;
    }
};

int main() {
    Rectangle rect(5, 10);

    rect.display(); // Call the display method
    cout << "Area: " << rect.calculateArea() << endl; // Call the calculateArea method

    return 0;
}
