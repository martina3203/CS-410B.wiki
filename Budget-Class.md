The Budget class contains the information of a specific budget profile created by the user. The class is used as a container and may be loaded in or saved in the SQL Database. Upon creation of a new Budget, a sub-table is created in the SQLDatabase that will hold the actual expenses in relation to the budget.  

The Budget class has these attributes:
* name = String. The name of the budget.
* maxValue = Double. The maximum amount allowed in the Budget.
* IDNumber = Long. Unique identifier used when accessing the Database.

This class features normal setters and getters.