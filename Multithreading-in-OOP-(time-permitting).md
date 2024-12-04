## Definition
Multithreading in OOP refers to the ability of a program to execute multiple threads concurrently within the same application. Each thread runs independently but shares the same process resources, such as memory and file handles. In OOP, multithreading can be implemented to perform parallel tasks efficiently, often improving the performance of applications, especially on multi-core processors. C++ provides threading support through the <thread> library.

## Example
```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mtx; // Mutex for synchronization

class Printer {
public:
    void printNumbers(const std::string& threadName, int count) {
        for (int i = 1; i <= count; ++i) {
            std::lock_guard<std::mutex> lock(mtx); // Synchronization
            std::cout << threadName << " prints: " << i << std::endl;
        }
    }
};

int main() {
    Printer printer;

    // Create threads to execute methods
    std::thread t1(&Printer::printNumbers, &printer, "Thread 1", 5);
    std::thread t2(&Printer::printNumbers, &printer, "Thread 2", 5);

    // Wait for threads to finish
    t1.join();
    t2.join();

    return 0;
}
