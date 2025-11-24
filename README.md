💰 Budget App – Category Class & Spend Chart (Python)

This project implements a Budget Application with categories for managing deposits, withdrawals, transfers, and generating a spending chart.
It follows the specifications of the FreeCodeCamp Budget App challenge.


---

🚀 Features

✅ Category Class

Each Category represents a budget area such as Food, Clothing, Entertainment, etc.

Supports:

Deposits with optional descriptions

Withdrawals with balance checks

Transfers between categories

Ledger tracking of every transaction

Balance calculation

Human-readable printed format using __str__



---

✅ Spending Chart

The function:

create_spend_chart(categories)

Generates a text-based bar chart visualizing the percentage spent in each category.

Example:

Percentage spent by category
100|          
 90|          
 80| o        
 70| o        
 60| o        
 50| o        
 40| o  o     
 30| o  o     
 20| o  o  o  
 10| o  o  o  
  0| o  o  o  
    ----------
     Food Clothing Auto


---

📂 Files Included

budget.py – Contains the Category class and create_spend_chart() function.



---

🧠 Key Functions

Category(name)

Creates a new budget category with its own ledger.

deposit(amount, description="")

Adds income to the ledger.

withdraw(amount, description="")

Attempts to remove funds if available.

transfer(amount, category)

Moves money from one category to another.

get_balance()

Returns the category’s current total.

check_funds(amount)

Verifies if enough balance exists.

str()

Returns a formatted receipt-like string showing all transactions.

create_spend_chart(categories)

Builds a spending percentage bar chart for a list of categories.


---

🛠️ How to Use

1. Create categories:



food = Category("Food")
clothing = Category("Clothing")
auto = Category("Auto")

2. Add deposits/withdrawals:



food.deposit(1000, "Initial deposit")
food.withdraw(200, "Groceries")
clothing.withdraw(50, "Shirt")

3. Transfer funds:



food.transfer(100, clothing)

4. Print a category:



print(food)

5. Generate a spend chart:



print(create_spend_chart([food, clothing, auto]))


---

📜 Requirements

Python 3.6 or above



---

🤝 Contributing

Feel free to submit pull requests or open issues for improvements or fixes.


---

📄 License

This project is open-source and free to use.
