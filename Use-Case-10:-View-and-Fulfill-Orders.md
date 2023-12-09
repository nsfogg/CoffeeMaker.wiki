A list of all Beverage Orders are displayed and an order can be selected to fulfill

### Preconditions
A Staff member has logged into CoffeeMaker and there are current beverage orders in the system

### Main Flows
1. The User selects View Beverage Orders option from the menu
2. The User is directed to a page where all Beverage Orders are displayed
3. The User selects one or more Beverage Orders they wish to fulfill
4. The User fulfills the order(s) then selects Fulfill Orders [No Orders Selected]
5. The User is directed back to the Staff CoffeeMaker Menu

### Alternative Flows
- [No Orders Selected] If no orders are selected when Fulfill Orders is selected, a error message is displayed

### Data Formats
Beverage Order Username: ```String``` <br>
Recipe Name to be made: ```String``` <br>

### Acceptance Scenarios
- A Staff user wishes to view all of the Beverage Orders currently in the system to start work for the day, the user logs into the system, selects the View Beverage Orders option, no Beverage Orders are shown as no has submitted any for the day. <br>
- A Staff user wishes to view all of the Beverage Orders currently in the system to get an idea of which orders to prioritize, the user logs into the system, selects the View Beverage Orders option, and all the Beverage Orders are displayed to the User. <br>
- A Staff user wishes to view all of the Beverage Orders currently in the system to fulfill an order, the user logs into the system, selects the View Beverage Orders option, all the Beverage Orders are displayed to the User, and fulfills the order successfully. <br>
 