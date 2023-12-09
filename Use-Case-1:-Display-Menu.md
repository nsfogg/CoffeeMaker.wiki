**A user must now log in and authenticate their account depending on the role they select for the application.** Once the user is logged in, it will display a menu of options for working with the CoffeeMaker systems depending on the user type. 

### Main Flows
1. A user goes to the CoffeeMaker website and is automatically directed to the Login page [[Login](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-9:-User-Authentication) ].
2. A user selects one of the following dropdown options 
   * Manager
   * Barista
   * Customer
   * Guest

3. The following menu options appear for different types of user
   #### Manager 
   * Add Recipe
   * Edit Recipe
   * Delete Recipe
   * Add Ingredient
   * Add Inventory
   * Order History
   #### Barista
   * Fulfill Orders
   #### Customer & Guest
   * Order Beverage
   * Order Status

### Subflows
 * [[Account Creation](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-8:-Account-Creation) ] A user is directed to the Login page but requires a new account, hence they click on the button at the bottom of the screen that is labeled as "Create Account". 
 * [[Anonymous Orders](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-13:-Anonymous-Orders) ] A user signing up and opting to order anonymously can log in as a guest. The username and password will be disabled and they will automatically be given an ID, only the submit button is available. Their menu should show the same options as a customer.

### Data Formats 
Username: ```String``` <br>
Password: ```String``` <br>

### Acceptance Scenarios 
* A user navigates to the CoffeeMaker website and is directed to the "Login" page. Once they select their user type and login with valid authentication information, they will be given their menu specifically for the type of user they logged in as.

