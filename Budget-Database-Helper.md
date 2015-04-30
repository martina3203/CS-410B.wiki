This class inherits from SQLiteOpenHelper and functions in the creation and upgrading of a database. Within the class, there are a number of public, final strings that designate:  
* Database File Name in the Android directory
* Database Creation SQL Statement used to create the initial database on first run.
* Column Names across the Budget and Expense tables

Class Methods:
Default Constructor
public void onCreate(SQLiteDatabase database) - executes the database creation statement on first run.
public void onUpgrade(SQLiteDatabase database,int oldVersion,int newVersion) - Upgrades the database. Currently not in use.

Class Attributes:

* public static final String BUDGET_TABLE_NAME:    
This is the name of the main budget table.
* public static final String EXPENSE_TABLE_NAME:  
This is the name of the main expense table.
* public static final String COLUMN_ID:    
This is the name of the ID Column for both budgets and expenses.
* public static final String COLUMN_BUDGET_NAME:    
This is the name of the Name Column for Budgets.
* public static final String COLUMN_BUDGET_LIMIT:    
This is the name of the Budget Limit Column for Budgets.
* private static final String DATABASE_NAME:    
This is the file name for the database.
* private static final int DATABASE_VERSION:    
This is the version number of the database.
* public static final String COLUMN_EXPENSE_NAME:    
This is the name of the Name Column for Expenses.
* public static final String COLUMN_EXPENSE_PRIORITY:    
This is the name of the Expense Priority column.
* public static final String COLUMN_EXPENSE_COST:    
This is the name of the Expense Cost column.
* public static final String COLUMN_EXPENSE_MAX_COST:    
This is the name of the Max Expense Cost column.
* public static final String COLUMN_EXPENSE_AISLE_NUMBER:    
This is the name of the Aisle Number column.
* public static final String COLUMN_EXPENSE_BUDGET_ID:  
This is the name of the Budget ID Column.
