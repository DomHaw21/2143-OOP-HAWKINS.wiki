## Definition
Inheritance allows a class (called the derived class) to inherit properties and behaviors (data members and member functions) from another class (called the base class). This promotes code reuse and establishes a relationship between the base and derived classes.
There are multiple types of inheritance including:
- Single Inheritance: A derived class inherits from one base class.
- Multiple Inheritance: A derived class inherits from more than one base class.
- Multilevel Inheritance: A class inherits from another derived class.
- Hierarchical Inheritance: Multiple derived classes inherit from a single base class.
- Hybrid Inheritance: A combination of two or more types of inheritance.

## Example
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void eat() {
        cout << "This animal eats food.\n";
    }
};

class Pet {
public:
    void beFriendly() {
        cout << "This pet is friendly.\n";
    }
};

class Dog : public Animal, public Pet {
public:
    void bark() {
        cout << "The dog barks.\n";
    }
};

int main() {
    Dog myDog;
    myDog.eat();        // From Animal
    myDog.beFriendly(); // From Pet
    myDog.bark();       // From Dog
    return 0;
}
