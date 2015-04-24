This activity allows the user to edit an already existing expense.

Attributes:
* itemName - String.  Holds the expenses name.
* currentCost - Float.  Holds the current cost of the expense.
* itemLimit - Float.  Holds the max cost of the expense.
* priority - Integer.  Holds the priority value of the expense.
* aisle - Integer.  Holds the aisle number of the expense.
* itemNameTextEdit - EditText.  Field for expense's name.
* itemCategoryName - TextView.  Shows the name of the budget that contains the expense being edited.  
* aisleTextEdit - EditText.  Field for expense's aisle.
* itemCurrentCostTextEdit - EditText.  Field for expense's current cost.
* itemMaxCostTextEdit - EditText.  Field for expense's max cost.
* editItemButton - Button.  Pressed to finalize the editing of an item.
* currentBudget - Budget.  Budget that the current expense is in.
* currentExpense - Expense.  Expense that is being edited.
* theDatabase - DatabaseAccessObject.  Allows access to the database.
* dropdown - Spinner.  Dropdown list to choose priority value.
* selectedSpinner - String.  Holds selected value from dropdown list.
* builder - AlertDialog.Builder.  Used to build dialog boxes.
* values - String Array. Holds values to display in the dropdown priority menu.

Functions:
* public editItemActivity() - Constructor.
* protected void onCreate(Bundle savedInstanceState) - Initializes the activity and sets the UI.
* private void findPriorityChoice() - Gets the selected priority value from the dropdown menu.
* public void onFinishClick(View view) - Updates current expense with new values entered by the user.