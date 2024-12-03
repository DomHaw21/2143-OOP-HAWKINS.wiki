## Definition
A member variable is a variable that is defined inside a class. It represents the data or state of the objects created from that class. Member variables can belong to the class as a whole (shared by all instances) or be unique to individual instances of the class.

## Example
```cpp
#include <iostream>
using namespace std;

class Person {
private:
    string name;          // Instance variable (non-static member)
    static int population; // Static member variable

public:
    // Constructor
    Person(string n) : name(n) {
        population++; // Increment population when an object is created
    }

    // Destructor
    ~Person() {
        population--; // Decrement population when an object is destroyed
    }

    // Getter for name
    string getName() {
        return name;
    }

    // Static method to get population
    static int getPopulation() {
        return population;
    }
};

// Initialize static member variable
int Person::population = 0;

int main() {
    Person p1("Alice");
    Person p2("Bob");

    cout << "Population: " << Person::getPopulation() << endl;

    {
        Person p3("Charlie");
        cout << "Population: " << Person::getPopulation() << endl;
    } // p3 is destroyed here

    cout << "Population after p3 is destroyed: " << Person::getPopulation() << endl;

    return 0;
}
