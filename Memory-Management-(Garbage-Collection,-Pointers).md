## Definition
Unlike languages with automatic garbage collection (like Java or Python), C++ gives the programmer explicit control over memory allocation and deallocation. This control comes with the responsibility to prevent issues like memory leaks or dangling pointers. A pointer is a variable that stores the memory address of another variable. Pointers are fundamental for dynamic memory management and low-level programming.

There is static memory allocation:
- allocated at compile-time
- automatically managed by the compiler

And there is dynamic memory allocation:
- allocated at runtime using operators like new and delete
- gives flexibility for creating objects whose size or lifetime is not known in advance
