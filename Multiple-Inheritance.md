## Definition
Multiple inheritance has the same concepts as regular inheritance, except that it pertains to when a class inherits from another derived class.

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
