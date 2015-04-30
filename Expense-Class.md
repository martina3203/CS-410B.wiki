The Expense class is used to hold the information involving various expenses. Expenses are used within the budget.
These expenses are stored in a SQL database in the Expense Table with a unique identifier to the budget.

The Expense class has these attributes:
* name = String. This is the name of the expense.
* currentValue = Float. This is the current value in the expense.
* maxValue = Float. This is the maximum value in the expense.
* IDNumber = Long. This is the unique identifier used in the SQL Database.
* priority = Integer. This is the priority of the item, as designated by the user.
* aisle = Integer. This is an optional feature that allows the user to designate what aisle the expense may be in a grocery store setting.
* budgetID = Long. This is the unique identifier used in the SQL Database to find the corresponding budget.

This class is made up of setters and getters.