# Track B — Day 6 Worksheet — Bank Management System project

**Name:** Kavya Srivastava  **GitHub handle:** https://github.com/kavyasrivastava769-bot
**Track:** Track B (Advanced Python)  **Day:** 6  **Date:** Saturday 17 Oct 2026

> Fill in the gaps. Run every program and paste the **real** output.

---

## Question 1 — Design first

Before coding, list the classes and the methods each needs for a Bank Management System (accounts,
deposit, withdraw, view balance, menu).

| Class | Attributes                     | Methods |
|Account|acount_no,name, balance,history |deposite(), withdraw(),view_balanace(), view_statement|
| bank  | account                        | create_account(), find_account(), menu()|

**Why plan this on paper before writing code?**
Planning helps us understand the structure of the program before coding. It identifies the required classes, attributes and methods, reduces errors, avoids confusion and makes the program easier to develop and maintain.


---

## Question 2 — Implement the core

Write `bank.py` with an `Account` class (account number, name, balance) and a menu loop that supports
**create, deposit, withdraw, view balance**. Validate withdrawals so the balance never goes negative.

**Your code:**

```python
# write your program here
class Account:

    def __init__(self, account_no, name, balance):
        self.account_no = account_no
        self.name = name
        self.balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print("Amount deposited successfully!")
        else:
            print("Invalid amount!")

    def withdraw(self, amount):
        if amount <= 0:
            print("Invalid amount!")
        elif amount <= self.balance:
            self.balance -= amount
            print("Withdrawal successful!")
        else:
            print("Insufficient balance!")

    def view_balance(self):
        print("Account Holder:", self.name)
        print("Account Number:", self.account_no)
        print("Balance:", self.balance)

accounts = {}

while True:

    print("\n----- BANK MANAGEMENT SYSTEM -----")
    print("1. Create Account")
    print("2. Deposit")
    print("3. Withdraw")
    print("4. View Balance")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        acc_no = input("Enter account number: ")
        name = input("Enter name: ")
        balance = float(input("Enter initial balance: "))

        if acc_no in accounts:
            print("Account already exists!")
        elif balance < 0:
            print("Invalid initial balance!")
        else:
            accounts[acc_no] = Account(acc_no, name, balance)
            print("Account created successfully!")

    elif choice in ["2", "3", "4"]:
        acc_no = input("Enter account number: ")

        if acc_no not in accounts:
            print("Account not found!")

        else:
            account = accounts[acc_no]

            if choice == "2":
                amount = float(input("Enter deposit amount: "))
                account.deposit(amount)

            elif choice == "3":
                amount = float(input("Enter withdrawal amount: "))
                account.withdraw(amount)

            elif choice == "4":
                account.view_balance()

    elif choice == "5":
        print("Thank you for using our bank!")
        break

    else:
        print("Invalid choice!")

```

**Sample run:**

```
----- BANK MANAGEMENT SYSTEM -----
1. Create Account
2. Deposit
3. Withdraw
4. View Balance
5. Exit

Enter your choice: 1
Enter account number: 101
Enter name: Kavya
Enter initial balance: 5000

Account created successfully!

Enter your choice: 2
Enter account number: 101
Enter deposit amount: 1000

Amount deposited successfully!

Enter your choice: 3
Enter account number: 101
Enter withdrawal amount: 500

Withdrawal successful!

Enter your choice: 4
Enter account number: 101

Account Holder: Kavya
Account Number: 101
Balance: 5500
```

---

## Question 3 — Case study: add a transaction history

Extend the project with your **own** feature. Recommended: keep a `history` list of the deposits and
withdrawals and print it when the user asks for a statement.

**Your code (the part you added):**

```python
# write your program here
class Account:

    def __init__(self, account_no, name, balance):
        self.account_no = account_no
        self.name = name
        self.balance = balance
        self.history = []

    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            self.history.append("Deposited: Rs." + str(amount))
            print("Deposit successful!")
        else:
            print("Invalid amount!")

    def withdraw(self, amount):
        if amount > 0 and amount <= self.balance:
            self.balance -= amount
            self.history.append("Withdrawn: Rs." + str(amount))
            print("Withdrawal successful!")
        else:
            print("Invalid amount or insufficient balance!")

    def view_balance(self):
        print("Current Balance:", self.balance)

    def view_statement(self):
        print("\n----- TRANSACTION HISTORY -----")

        if not self.history:
            print("No transactions found.")

        else:
            for transaction in self.history:
                print(transaction)

account = Account("101", "Kavya", 5000)

while True:

    print("\n1. Deposit")
    print("2. Withdraw")
    print("3. View Balance")
    print("4. View Statement")
    print("5. Exit")

    choice = input("Enter choice: ")

    if choice == "1":
        amount = float(input("Enter amount: "))
        account.deposit(amount)

    elif choice == "2":
        amount = float(input("Enter amount: "))
        account.withdraw(amount)

    elif choice == "3":
        account.view_balance()

    elif choice == "4":
        account.view_statement()

    elif choice == "5":
        print("Thank you!")
        break

    else:
        print("Invalid choice!")

```

**How did you store the history, and why that choice?**
I stored the transection history using a Python list (history) inside the Account class.
Whenever a deposit or withdrawal happens, the transaction is added to the list using the append() method.
A list can store multiple transactions in order. It is easy to add new transactions, access them and display the complete transaction history whenever required.
