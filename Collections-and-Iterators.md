## Definition
- **Collections** are containers that hold multiple elements, typically of the same type, in an organized manner. C++ provides various collection classes in the Standard Template Library (STL), such as `vector`, `list`, `set`, `map`, and more.
- **Iterators** are objects that provide a way to access elements within a collection sequentially. They work similarly to pointers, allowing you to traverse a collection without exposing its underlying structure.

## Example
```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    // Collection: vector of integers
    vector<int> numbers = {1, 2, 3, 4, 5};

    // Adding elements to the collection
    numbers.push_back(6);
    numbers.push_back(7);

    cout << "Elements in the vector:" << endl;

    // Using an iterator to traverse the collection
    for (vector<int>::iterator it = numbers.begin(); it != numbers.end(); ++it) {
        cout << *it << " ";  // Dereference iterator to access element
    }
    cout << endl;

    // Modifying elements using an iterator
    for (vector<int>::iterator it = numbers.begin(); it != numbers.end(); ++it) {
        *it *= 2;  // Double each element in the collection
    }

    cout << "Modified elements in the vector:" << endl;
    for (auto it = numbers.begin(); it != numbers.end(); ++it) {
        cout << *it << " ";
    }
    cout << endl;

    return 0;
}