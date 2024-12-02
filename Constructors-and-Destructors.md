## Definition
A constructor is a special method that is automatically called when an object is created.
It initializes the object, often assigning values to its member variables.
It has the same name as the class and no return type (not even void).
A destructor cleans up resources (e.g., deallocating memory, closing file handles) used by the object.

## Example
```cpp
class Person {
private:
    std::string name;
public:
    Person(std::string name) : name(name) {
        std::cout << "Constructor called for " << name << std::endl;
    }

    ~Person() {
        std::cout << "Destructor called for " << name << std::endl;
    }
};

int main() {
    Person p("Alice");  // Constructor called here
    return 0;           // Destructor called when `p` goes out of scope
}
