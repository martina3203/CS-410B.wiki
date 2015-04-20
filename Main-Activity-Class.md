This class displays the list of budgets that the user has made (or none if there are not any) and is the first screen that is shown upon booting up the app.  It also has buttons that allow the user to edit or delete a selected budget and a button that deletes the selected budget in the list.

Attributes:
* budgetAddButton = Button.  Use to register when user wants to add new item
* budgetListView = ListView.  Shows the list of budgets.
* theDatabase = databaseAccess.  Allows access to the database.
* BACKGROUND_COLOR = String.  Holds the color code for the background color.
* listItems = Arraylist. Contains all budgets that are in the database.
* theAdapter = Array Adapter. Used to display listItems contents onto budgetListView.
* selectedItemInListPosition = Integer.  The position of a selected item in the listView.

Functions:
* protected void onCreate(Bundle savedInstanceState) - Initializes the activity and sets the UI.
* protected void onResume() - Defines performance upon resuming the activity.
* protected void onPause() - Defines performance when pausing the activity.
* public void onAddBudgetClick(View view) - Called when add new budget button is clicked.  Sends user to newBudgetActivity.
* public void onEditClick(View view) - Called when edit budget is clicked.  Sends user to budgetOverviewActivity.
* public void onDeleteClick(View view) - Deletes selected budget in the list and updates listView and database.
* protected void onActivityResult() - Does nothing at the moment.
* private void registerClick() - Registers what item in the list is clicked on.  Also handles highlighting of the items .
* public boolean onCreateOptionsMenu(Menu menu)
* public boolean onOptionsItemSelected(MenuItem item)
