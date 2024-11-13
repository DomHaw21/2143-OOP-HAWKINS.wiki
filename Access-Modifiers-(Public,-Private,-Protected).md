## Definition
Access modifiers control the visibility and accessibility of class members (attributes and methods) from outside the class. They are used to encapsulate data and protect object integrity. The three main access modifiers in C++ are:

- **public**: Members are accessible from any part of the program.
- **protected**: Members are accessible within the class itself, in derived (child) classes, but not from outside these classes.
- **private**: Members are accessible only within the class itself and are hidden from outside code, including derived classes.

## Example:
```cpp
#include <iostream>
using namespace std;

class BankAccount {
private:
    // Private members - accessible only within this class
    double balance;

protected:
    // Protected members - accessible within this class and derived classes
    string accountHolder;

public:
    // Public constructor - accessible from anywhere
    BankAccount(string name, double initialBalance) {
        accountHolder = name;
        balance = initialBalance;
    }

    // Public method - accessible from anywhere
    void deposit(double amount) {
        balance += amount;
        cout << "Deposited $" << amount << ". New balance: $" << balance << endl;
    }

    // Public method - accessible from anywhere
    void withdraw(double amount) {
        if (amount > balance) {
            cout << "Insufficient funds!" << endl;
        } else {
            balance -= amount;
            cout << "Withdrew $" << amount << ". New balance: $" << balance << endl;
        }
    }

    // Public method to access private member balance
    double getBalance() const {
        return balance;
    }
};

// Derived class to demonstrate protected access
class SavingsAccount : public BankAccount {
public:
    SavingsAccount(string name, double initialBalance) : BankAccount(name, initialBalance) {}

    // Public method to show access to protected member
    void displayAccountHolder() const {
        cout << "Account holder: " << accountHolder << endl;
    }
};

int main() {
    BankAccount account("Alice", 500);
    account.deposit(200);      // Accessible - public method
    account.withdraw(150);     // Accessible - public method
    cout << "Balance: $" << account.getBalance() << endl;

    SavingsAccount savings("Bob", 1000);
    savings.displayAccountHolder();  // Accessible - public method in derived class

    return 0;
}
