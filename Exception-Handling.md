## Definition
Exception handling in C++ provides a way to detect and respond to runtime errors or exceptional conditions in a program. It enables developers to separate error-handling code from the main logic, making the program more robust and easier to maintain. The three main commands are: try, throw, and catch.

## Example
```cpp
#include <iostream>
#include <stdexcept>  // For standard exception types

double divide(double numerator, double denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("Division by zero is not allowed.");
    }
    return numerator / denominator;
}

int main() {
    double a, b;
    std::cout << "Enter numerator: ";
    std::cin >> a;
    std::cout << "Enter denominator: ";
    std::cin >> b;

    try {
        double result = divide(a, b);
        std::cout << "Result: " << result << "\n";
    } catch (const std::invalid_argument& e) {
        std::cerr << "Error: " << e.what() << "\n";
    } catch (...) {
        std::cerr << "An unknown error occurred.\n";
    }

    return 0;
}
