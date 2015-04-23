The Database Access Object is used to access the database within the application. This class contains a [Database Helper] (https://github.com/martina3203/CS-410B/wiki/Budget-Database-Helper) which holds the connection to the Database. The Database Access Object contains the methods that allow for insertions, removals, and queries within the SQLite Database. Each database is stored locally on the device.  

Within the database, there is one central table that holds all of our budgets. Whenever a budget is added to the database, a expense table of the same name is added to the Database. When expenses are added to a corresponding budget, they are added to the corresponding expense table. If the expense name has invalid characters, the function convertoSQLTableName is called and returns a valid string that will serve as the table name.

Class Methods:  
* Standard Constructor(Context):    
Initializes the Database Helper  
  
* public void open():  
Grabs a writable database from the Helper.  

* public void closeDatabase():  
Closes the database connection if it's still open.  
  
* public long insertBudget(Budget theBudget):  
Inserts a new budget into the budget table. Returns a long value which is the ID within the table.  
  
* public void updateBudget(Budget updatedBudget):
Based on the budget's ID number, updates the value with the contents of the updatedBudget.
  
* public void removeBudget(long ID):
Removes a budget from the budget table based on it's ID number.
  
* public Budget findBudget(long ID):  
Returns a budget object containing information from the table based on ID parameter.
  
* public ArrayList<Budget> findAllBudgets():  
Returns an ArrayList of all of the Budget entries within the Budget Table.  
  
* public long insertExpense(Expense theExpense, String budgetName):
Based on the budgetName, insert an eexpense in the corresponding expense table. If the budgetName is of an invalid syntax for SQL, convertToSQLTableName will return a valid name. Returns a long value which is the ID within the table.
  
* public void updateExpense(Expense theExpense, String budgetName):
Based on the budgetName, update an existing expense in the corresponding expense table. If the budgetName is of an invalid syntax for SQL, convertToSQLTableName will return a valid name.  
  
* public void addExpenseTable(String newTableName):
Adds an expense table that should correspond to a budget name. If the newTableName is of an invalid syntax for SQL, convertToSQLTableName will return a valid name.  
  
* public void removeExpenseTable(String budgetName)
Upon the deletion of a budget, this is called to remove the corresponding table. If the budgetName is of an invalid syntax for SQL, convertToSQLTableName will return a valid name.
  
* public Expense findExpense(long ID, String budgetName)
Based on the Expense ID and budgetName, returns an expense object.

* public ArrayList<Expense> findAllExpenses(String theExpenseTable)
Based on the expense table name, returns all Expenses as an expense objects within an ArrayList.
  
* public float findTotalCost(String theExpenseTable)
Based on the expense table name, returns a float value that is calculated using the Expense Cost value in all the entries.  
  
* public String convertToSQLTableName(String input)
Based on the input, converts the string to a valid SQL name. If the name is of valid type, it only returns the input.  
  
Class Attributes:  
* budgetDatabaseHelper theHelper:  
A Database helper that contains the connection to the database we read and write to.  

* SQLiteDatabase theDatabase:  
The actual database we read and write from.  

