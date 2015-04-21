This is where the user can add a new expense to a budget.

Attributes:
* newItemName - String.  Holds name for new expense.
* currentCost - Float.  Holds current cost of new expense.
* itemLimit - Float.  Holds max cost of new expense.
* priority - Integer.  Holds priority of new expense
* aisle - Integer.  Holds aisle number for new expense.
* newItemNameTextEdit - EditText.  Field where user inputs item name.
* newItemCategoryName - TextView.  Shows the name of the budget the expense will be inserted into.
* newAisleTextEdit - EditText.  Field where user inputs aisle.
* newItemCurrentCostTextEdit - EditText.  Field where user inputs current cost.
* newItemMaxCostTextEdit - EditText.  Field where user inputs max cost.
* addItemButton - Button.  Pressed when user wants to add the new expense.
* currentBudget - Budget.  The budget that the new expense will be added to.
* theDatabase - DatabaseAccess.  Used to access the database.
* dropdown - Spinner.  Dropdown menu to choose priority.
* selectedSpinner - String.  Holds selected value from dropdown menu.
* values - String Array.  Holds values to display in the dropdown priority menu.
* builder - AlertDialog.Builder.  Used to set up dialog boxes.

Functions: