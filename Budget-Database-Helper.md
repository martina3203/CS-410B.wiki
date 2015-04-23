This class inherits from SQLiteOpenHelper and functions in the creation and upgrading of a database. Within the class, there are a number of public, final strings that designate:  
* Database File Name in the Android directory
* Database Creation SQL Statement used to create the initial database on first run.
* Column Names across the Budget and Expense tables

Class Methods:
Default Constructor
public void onCreate(SQLiteDatabase database) - executes the database creation statement on first run
public void onUpgrade(SQLiteDatabase database,int oldVersion,int newVersion) - Upgrades the database. Currently not in use.

Class Attributes:
* public static final String BUDGET_TABLE_NAME
* public static final String COLUMN_ID
* public static final String COLUMN_BUDGET_NAME
* public static final String COLUMN_BUDGET_LIMIT
* private static final String DATABASE_NAME
* private static final int DATABASE_VERSION
* public static final String COLUMN_EXPENSE_NAME
* public static final String COLUMN_EXPENSE_PRIORITY
* public static final String COLUMN_EXPENSE_COST
* public static final String COLUMN_EXPENSE_MAX_COST
* public static final String COLUMN_EXPENSE_AISLE_NUMBER
