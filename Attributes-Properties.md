
## Definition
Attributes (also called properties or member variables) represent the state or characteristics of an object in a class. In C++, they are usually private or protected to enforce encapsulation and prevent direct modification from outside the class. Access to attributes is managed through **getter** (accessor) and **setter** (mutator) methods, which control how attributes are retrieved or modified.

## Example
```cpp
#include <iostream>
#include <string>
using namespace std;

class Person {
private:
    // Attributes are private to enforce encapsulation
    string name;
    int age;

public:
    // Constructor to initialize attributes
    Person(string personName, int personAge) : name(personName), age(personAge) {}

    // Getter for name attribute
    string getName() const {
        return name;
    }

    // Setter for name attribute
    void setName(const string& newName) {
        name = newName;
    }

    // Getter for age attribute
    int getAge() const {
        return age;
    }

    // Setter for age attribute with validation
    void setAge(int newAge) {
        if (newAge >= 0) {
            age = newAge;
        } else {
            cout << "Age cannot be negative." << endl;
        }
    }

    // Method to display person details
    void display() const {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

int main() {
    // Create a Person object with initial attributes
    Person person("Alice", 30);
    person.display();

    // Modify attributes using setter methods
    person.setName("Bob");
    person.setAge(25);
    person.display();

    // Attempt to set an invalid age
    person.setAge(-5);  // Output: Age cannot be negative.
    person.display();

    return 0;
}
