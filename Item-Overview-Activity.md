This activity displays information about an item that the user selected in budgetOverviewActivity.

Attributes:
* nameBox - TextView.  Displays name of the expense.
* priorityBox - TextView.  Displays priority of the expense.
* aisleBox - TextView.  Displays aisle number of the expense.
* currentCostBox - TextView.  Displays current cost of the expense.
* maxCostBox - TextView.  Displays max cost of the expense. 
* frequemcyBox - TextView.  Displays how often the expense needs to be paid.
* theDatabase - DatabaseAccessObject.  Allows access to the database.
* builder - AlertDialog.Builder.  Used to display dialog boxes.

Functions:
* protected void onCreate(Bundle savedInstanceState) - Initializes the activity and sets the UI.
* protected void onResume() - Defines performance upon resuming the activity.
* public void onDoneClick(View view) - Sends user back to budgetOverviewActivity.
* public void onEditItemClick(View view) - Sends user to editItemActivity.
* public void onDeleteClick(View view) - Calls delete expense after displaying a dialog box to ask if the user is sure about the decision.
* public void deleteExpense() - Deletes expense from database.
* public void onBackPressed() - Overrides back button to go back to budgetOverview.
* public boolean onOptionsItemSelected(MenuItem item) - Overrides back button to go back to budgetOverview.
