## Abstract Classes
### Definition
An abstract class is a class that cannot be instantiated on its own and serves as a blueprint for other classes. It can have a mix of fully implemented methods and pure virtual functions (methods without implementations), which derived classes must override.

## Interfaces
### Definition
An interface is a type of abstract class that contains only pure virtual functions, with no data members or implemented functions. It defines a contract that classes must follow, ensuring they provide implementations for all interface functions.

### Example
Here’s an example of an abstract class `Animal` that provides a general structure for any animal. The pure virtual function `makeSound()` must be implemented by any derived class.

```cpp
#include <iostream>
using namespace std;

// Abstract class
class Animal {
public:
    // Pure virtual function
    virtual void makeSound() const = 0;

    // Regular function with implementation
    void eat() const {
        cout << "Eating..." << endl;
    }
};

// Derived class Dog
class Dog : public Animal {
public:
    void makeSound() const override {
        cout << "Woof!" << endl;
    }
};

// Derived class Cat
class Cat : public Animal {
public:
    void makeSound() const override {
        cout << "Meow!" << endl;
    }
};

int main() {
    Animal* dog = new Dog();
    Animal* cat = new Cat();

    dog->makeSound();  // Output: Woof!
    cat->makeSound();  // Output: Meow!
    dog->eat();        // Output: Eating...

    delete dog;
    delete cat;

    return 0;
}