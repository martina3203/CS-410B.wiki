This is used to display a list of all items in a budget that have a given frequency.

Attributes:
* theDatabase - DatabaseAccessObject.  Used to access the database.
* currentBudget - Budget.  The budget whose expenses are being shown.
* expenseListView - ListView.  Contains the list of expenses.
* priceTextView - TextView.  Shows the total price of all expenses in the list.
* frequency - String.  The current frequency selected from the dropdown menu.
* frequencyDropdown - Spinner.  Used to select the desired frequency of items to show in the list. 
* adapter - customExpenseAdapter.  Used the customize the way expenses are shown in a listView.
* expenseList - ArrayList(Expense).  Holds list of expenses to be shown on the expenseListView.
* frequencyValues - String Array.  Contains various frequency values to be used in frequencyDropdown.

Functions:
* protected void onCreate(Bundle savedInstanceState) - Initializes the activity and sets the UI.
* protected void onPause() - Determines behavior when app is paused on this screen.
* protected void onResume() - Determines behavior when app is resumed onto this screen.
* private void findFrequencyChoice() - Gets the selected value from the frequencyDropdown menu and stores it in the frequency string.
* public void onOkayClick(View view) - Updates list using expenses of the selected frequency from the dropdown menu.  Also updates price textView by calling setPriceTextView.
* public void setPriceTextView() - Updates price textView using expenses of the selected frequency.
* public void onBackPressed() - Overrides back button to go to budgetOverviewActivity.
* public boolean onOptionsItemSelected(MenuItem item) - Overrides back button to go to budgetOverviewActivity.