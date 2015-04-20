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
* protected void onCreate(Bundle savedInstanceState)
fhdvbsdfgdbs
* protected void onResume()
fgbsdabgdb
* protected void onPause()
* public void onAddBudgetClick(View view)
* public void onEditClick(View view)
* public void onDeleteClick(View view)
* protected void onActivityResult
* private void registerClick()
* public boolean onCreateOptionsMenu(Menu menu)
* public boolean onOptionsItemSelected(MenuItem item)
