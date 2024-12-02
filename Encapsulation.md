## Definition
Encapsulation is one of the core principles of Object-Oriented Programming (OOP). It is the practice of bundling data (variables) and the methods (functions) that operate on the data into a single unit, called a class, while restricting direct access to some of the object's components. Encapsulation is achieved by controlling access to class members through access modifiers like private, protected, and public.

## Example
```cpp
#include <iostream>
#include <string>

class BankAccount {
private:
    std::string accountHolder;
    double balance;  // Encapsulated data: private access

public:
    // Constructor
    BankAccount(const std::string& holder, double initialBalance)
        : accountHolder(holder), balance(initialBalance) {}

    // Getter for account holder
    std::string getAccountHolder() const {
        return accountHolder;
    }

    // Getter for balance (read-only access)
    double getBalance() const {
        return balance;
    }

    // Method to deposit money
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            std::cout << "Deposited $" << amount << ". New balance: $" << balance << "\n";
        } else {
            std::cout << "Deposit amount must be positive.\n";
        }
    }

    // Method to withdraw money
    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            std::cout << "Withdrew $" << amount << ". New balance: $" << balance << "\n";
        } else {
            std::cout << "Invalid withdrawal amount.\n";
        }
    }
};

int main() {
    BankAccount account("Alice", 1000.0);

    // Accessing data through controlled methods
    std::cout << "Account holder: " << account.getAccountHolder() << "\n";
    std::cout << "Current balance: $" << account.getBalance() << "\n";

    // Depositing and withdrawing money
    account.deposit(500);
    account.withdraw(200);

    // Attempting invalid operations
    account.deposit(-100);  // Invalid deposit
    account.withdraw(2000); // Invalid withdrawal
    return 0;
}
