## Definition
Method overloading is a feature that allows multiple methods in the same class to have the same name but with different parameter lists. It enables the same method name to perform different tasks based on the number or type of arguments provided.

Methods must have the same name but need to be different in:
- The number of parameters.
- The types of parameters.
- The order of parameters.

## Example
```cpp
void display(int x);
void display(double y);
void display(int x, int y);
