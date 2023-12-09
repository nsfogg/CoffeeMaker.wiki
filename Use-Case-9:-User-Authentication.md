All user Roles must be logged in through an authenticated session

### Preconditions
Accounts already exist in the system

### Main Flows
1. User goes to the CoffeeMaker Website
2. User enters in their username and password into the system [Incorrect Username/Password] 
3. User is directed to the account specific CoffeeMaker menu
4. A authenticated session is terminated when the user logs out or closes the CoffeeMaker Website [Timeout Session]

### Alternative Flows
- [Incorrect Username/Password] If the username or password inputted is incorrect, an error message is printed and the form is reset.

### Data Formats
Username: ```String``` <br>
Password: ```String``` <br>

### Acceptance Scenarios 
- A User wishes to sign into their Customer account, the user enters their username and password in the CoffeeMaker and is directed to the Customer specific CoffeeMaker menu
- A User wishes to sign into their Staff account, the user enters their username and password in the CoffeeMaker and is directed to the Staff specific CoffeeMaker menu
- A User attempts to log into the CoffeeMaker menu, but entered an incorrect username or password, an error message is printed and the form is reset
