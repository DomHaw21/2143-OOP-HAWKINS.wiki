## Definition
It is the process of hiding or abstracting away complex details of a system or software component to make it easier to use and understand. One common form is data abstraction, which involves creating abstract data types that encapsulate data and related operations, and hiding the implementation details from the user.

### Example:
```cpp
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
