## Definition
Composition is an object-oriented programming concept where one class is made up of one or more objects of other classes. It represents a "has-a" relationship, meaning one class contains instances of other classes as member variables.

## Example
```cpp
class Engine {
public:
    void start() {
        std::cout << "Engine started." << std::endl;
    }
};

class Car {
private:
    Engine engine; // Car has an Engine
public:
    void startCar() {
        engine.start();
        std::cout << "Car is ready to go!" << std::endl;
    }
};

int main() {
    Car myCar;
    myCar.startCar();
    return 0;
}