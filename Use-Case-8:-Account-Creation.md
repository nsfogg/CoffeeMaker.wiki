Manager authenticated accounts can only create Manager and Staff accounts. Customer Accounts can be created by anyone.

### Preconditions
A Manager account already exists in the system

### Main Flows
1. User goes to the CoffeeMaker Website
2. User decides which account type they'd like to create [Create Customer Account] [Create Staff Account] [Create Manager account]
4. User is able to login to their account specific CoffeeMaker Menu

### Subflows
- [Create Customer Account] The customer selects the Create Account button from the login page, Customer username and password are inputted. Once the account is successfully created, a success message will pop up and the customer account is created [No Username] [No Password].
- [Create Staff Account] Manager logins into CoffeeMaker, selects the Manage Account option, and then decides to create a Staff account, Staff username and password are inputted, is directed back to the Manager CoffeeMaker menu, Staff account is created [No Username] [No Password] [Incorrect Username/Password]. <br>
- [Create Manager Account] Manager logins into to CoffeeMaker, selects the Manage Account option, then decides to create a Manager account, Manager username and password is inputted, is directed back to the Manager CoffeeMaker menu, Manager account is created [No Username] [No Password] [Incorrect Username/Password]. <br>

### Alternative Flows
- [No Username] If no username has been inputted by the user, an error message is printed and the form is reset. <br>
- [No Password] If no password has been inputted by the user, an error message is printed and the form is reset. <br>
- [Incorrect Username/Password] If the username or password inputted is incorrect, an error message is printed and the form is reset. <br>

### Data Formats
Username: ```String``` <br>
Password: ```String``` <br>

### Acceptance Scenarios
- A user wishes to create a Customer account, Customer inputs their desired username and password and their account is created, user is now able to successfully login into the Customer CoffeeMaker Menu.
- A Manager wishes to create a Staff account, Manager logins into the Manager CoffeeMaker Menu, selects the Manage Account button, and creates a Staff account with an inputted username and password. Staff account is now able to successfully login into the Staff CoffeeMaker Menu.
- A Manager wishes to create a Manager account, existing Manager logins into the Manager CoffeeMaker Menu, selects the Manage Account option, and creates a Manager account with an inputted username and password. Manager account is now able to successfully login into the Staff CoffeeMaker Menu.