## Definition
An instance variable is a non-static data member of a class. It is unique to each instance (or object) of the class, meaning that every object has its own copy of the instance variables. It is defined inside the class but outside any method or function.
It exists for as long as the object exists. When the object is destroyed, its instance variables are also destroyed.


## Example
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string brand;  // Instance variable
    int speed;     // Instance variable

public:
    // Constructor to initialize instance variables
    Car(string b, int s) : brand(b), speed(s) {}

    // Getter for brand
    string getBrand() {
        return brand;
    }

    // Getter for speed
    int getSpeed() {
        return speed;
    }

    // Setter for speed
    void setSpeed(int s) {
        speed = s;
    }
};

int main() {
    Car car1("Toyota", 120);
    Car car2("Honda", 100);

    // Each object has its own copy of instance variables
    cout << "Car 1: " << car1.getBrand() << ", Speed: " << car1.getSpeed() << " km/h\n";
    cout << "Car 2: " << car2.getBrand() << ", Speed: " << car2.getSpeed() << " km/h\n";

    // Updating car2's speed does not affect car1
    car2.setSpeed(150);
    cout << "Updated Car 2 Speed: " << car2.getSpeed() << " km/h\n";

    return 0;
}
