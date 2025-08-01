BankAccountBalanceCalculator

Overview
This C++ project models a simple banking system using object-oriented programming. It introduces a getBalances() method in the Bank class to calculate the total balance across all stored accounts.

Classes
- Bank : Stores a collection of accounts and includes getBalances()
- BankAccount : Base class representing an account with a balance
- SavingAccount :Inherits from BankAccount
- SuperSavings :  Main program entry

Features
- Demonstrates class inheritance and encapsulation
- Loops through accounts to calculate total balance
- Modular design with .h and .cpp files

How to Compile and Run
g++ -o bank_app SuperSavings.cpp Bank.cpp BankAccount.cpp SavingAccount.cpp
./bank_app

Sample Method
float Bank::getBalances() {
    float total = 0.0;
    for (auto account : accounts) {
        total += account.getBalance();
    }
    return total;
}
