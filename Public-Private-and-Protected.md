## Definition
Public, private, and protected are access specifiers that control how members (data members and member functions) of a class can be accessed. These specifiers are important for implementing encapsulation, a fundamental principle of OOP.

## Example
```cpp
#include <iostream>
using namespace std;

class Animal {
protected:
    string species; // Protected data member
public:
    void setSpecies(const string& s) {
        species = s;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Woof! I am a " << species << endl; // Accessing protected member
    }
};

int main() {
    Dog d;
    d.setSpecies("Dog");
    d.bark(); // Allowed
    // d.species = "Cat"; // Error: species is protected
    return 0;
}
