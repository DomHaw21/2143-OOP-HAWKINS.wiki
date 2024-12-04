## Definition
The virtual keyword is used to enable runtime polymorphism by allowing derived classes to override base class methods dynamically. It ensures that the most derived version of a method is called when accessed via a pointer or reference to the base class.


## Example
```cpp
class Base {
public:
    virtual void display() {
        std::cout << "Base class display" << std::endl;
    }
};

class Derived : public Base {
public:
    void display() override { // Override the base class method
        std::cout << "Derived class display" << std::endl;
    }
};
