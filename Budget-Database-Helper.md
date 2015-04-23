This class inherits from SQLiteOpenHelper and functions in the creation and upgrading of a database. Within the class, there are a number of public, final strings that designate:  
* Database File Name in the Android directory
* Database Creation SQL Statement used to create the initial database on first run.
* Column Names across the Budget and Expense tables
* * Yes

Class Methods:
Default Constructor
public void onCreate(SQLiteDatabase database) - executes the database creation statement on first run
public void onUpgrade(SQLiteDatabase database,int oldVersion,int newVersion) - Upgrades the database. Currently not in use.
