This is where new budgets are made.  The user must input a budget name and amount in order to create the budget.

Attributes:
* newBudgetName - String.  This holds the budget name.
* budgetLimit - Double.  Holds the max value of the budget.
* addButton - Button.  Pressed when user wants to add a new budget.
* newBudgetNameTextEdit - EditText.  This is where the user specifies the budget name.
* newBudgetTotalTextEdit - EditText.  This is where the user specifies the budget amount.
* theDatabase - DatabaseAcdess.  Used to access the database.
* currencyFormat - NumberFormat.  
* builder - AlertDialog.Builder.  Used to build dialog boxes

Functions:
* public newBudgetActivity() - Constructor.
* public void onCreate(Bundle savedInstanceState) - Initializes activity and sets UI.
* public void onAddBudgetClick(View view) - Adds budget to database with user specified values.
* public boolean onOptionsItemSelected(MenuItem item)