This activity allows the user to edit an already existing budget.

Attributes:
* budgetName - String.  Holds the name of the budget.
* budgetLimit - Double.  Holds the max value of the budget.
* editButton - Button.  Pressed to finish editing the budget.
* budgetNameTextEdit - EditText.  Field for user to enter new budget name.
* budgetTotalTextEdit EditText.  Field for user to enter new budget value.
* theDatabase - DatabaseAccessObject.  Used to access the database.
* builder - AlertDialog.Builder.  Used to display dialog boxes.
* currentBudget - Budget.  The budget being accessed.

Methods:
protected void onCreate(Bundle savedInstanceState) - Initializes the activity and sets the UI.
public void onFinishClick(View view) - Updates the budget being accessed with the new values from edit texts.