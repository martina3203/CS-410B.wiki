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
* protected void onCreate(Bundle savedInstanceState) - Initializes the activity and sets the UI.
* public void onAddItemClick(View view) - Calls addExpense() if all fields are filled.
* public void onPriceClick(View view) - Searches Amazon for the item specified in newItemNameTextEdit.  Fails if newItemNameTextEdit is empty.
* private void findPriorityChoice() - Gets the selected value from the dropdown menu.
* public void addExpense() - Adds new expense to database using values specified in edit texts.
* public void overbudgetAlert() - Displays dialog box telling the user they are going overbudget if the new item will cause them to go overbudget.
* public boolean onCreateOptionsMenu(Menu menu)
* public boolean onOptionsItemSelected(MenuItem item)