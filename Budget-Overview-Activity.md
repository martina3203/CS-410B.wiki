This page displays various information about a selected budget.  The user can see a list of expenses in the budget as well as how much money they can still use.  The options to add a new expense or view an existing one are here, too.

Attributes:
* addNewExpenseButton - Button.  This button is used to add a new expense.
* titleTextView - TextView.  Displays budget name.
* currentCostAmountTextView - TextView.  Displays how much money is in use.
* moneyAvailableAmountTextView - TextView.  Displays how much money is not in use.
* theDatabase - DatabaseAccessObject.  Used to access the database.
* expenseListView - ListView.  Displays expenses in the budget.
* progressBar - ProgressBar.  Shows how much money is left in the budget compared to the total budget amount.
* selectedItemInListPosition - Integer.  The position of a selected item in the listView.
* previousListPosition - Integer.  The position of the previously selected item in the listView.
* expenseList - ArrayList.  Holds a list of expenses in the budget.
* theAdapter - ArrayAdapter. Used to display list contents onto ListView.
* currentBudget - Budget.  The budget whose contents are displayed on the screen.

Functions: 
* protected void onCreate(Bundle savedInstanceState) - Initializes the activity and sets the UI.
* protected void onResume() - Defines performance upon resuming the activity.
* protected void onPause() -  Defines performance when pausing the activity.
* public void onNewExpenseClick(View view) - Sends user to newItemActivity.
* public void onViewExpenseClick(View view) - Sends user to to itemOverviewActivity, given they have selected an expense in the ListView.
* public void onEditClick(View view) - Sends user to editBudgetActivity.
* public void onSummaryClick(View view) - Sends user to summaryActivity.
* private void registerClick() - Registers what item in the list is clicked on. Also handles highlighting of the items.
* protected void onActivityResult(int requestCode,int resultCode, Intent returnedIntent)
* private void setUpProgressBar() - Sets up the progress bar as well as the TextViews showing how much money is used and how much is left.
* public boolean onOptionsItemSelected(MenuItem item) - Overrides back button.
* public void onBackPressed() - Overrides back button to go to the budget list