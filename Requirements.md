### Introduction 
***
Because most computer scientists love their morning (and afternoon…and maybe late night) cup of coffee or tea, we’re going to design and implement an online beverage ordering system similar to GrubHub. After discussing the CoffeeMaker project with others, we had several feature requests from both the customer and staff! 

Staff desired an authentication system in which users must authenticate into the system to access their functionality, this is to prevent customers from gaining unauthorized access to staff features and making changes to pricing or the menu.

Managers ask for the ability to add ingredients and recipes that are not in the system to improve and switch the menu during different holidays and seasons. Additionally, they hope that existing recipes can be edited or deleted so that the menu is manageable and up to date. To ensure smooth operations, managers want to be able to restock the inventory so baristas do not run out of ingredients to fulfill orders. Furthermore, they wish to access the order history for analyzing menu popularity and profit calculations.

The baristas simply expect the ability to view a list of beverage orders and select an order to fulfill.

Customers desire to not only be able to order items on the menu but also see when their order is fulfilled and can be picked up. Some customers also express their wish to make anonymous orders so that they do not have to log in and make an account if it is their first time ordering and they are not sure if they will become regulars.

The requirements for the CoffeeMaker program are described below as use cases.

### Glossary
***
There are currently three roles in the CoffeeMaker system that will require authentication. The role and accessibility of a user will determine their viewing and editing options.

* Customer: Can select and order a beverage, and will receive an alert once their order is fulfilled. 
  * Anonymous (Non-Logged In): Will perform the same functionality as a customer but will not be required to authenticate with their login details.
* Staff: Can see the list of current beverage orders and select an order to fulfill.
* Manager: Can create, edit and delete recipes. Can create ingredients and maintain inventory of the CoffeeMaker system. They are allowed to pull logs of the history of completed orders.

### Functional Requirements
***

User Roles 
* Modified Display Menu 
  * [Use Case 1: Display Menu](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-1:-Display-Menu)
* View/Fulfill Bev Orders 
  * [Use Case 8: Account Creation](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-8:-Account-Creation)
  * [Use Case 9: User Authentication](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-9:-User-Authentication)
  * [Use Case 10: View and Fulfill Beverage Orders](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-10:-View-and-Fulfill-Beverage-Orders)
* Customer order pick up
  * [Use Case 12: Customer Order Pickup](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-12:-Customer-Order-Pickup)
* Order History
  * [Use Case 11: Order History](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-11:-Order-History)

Extra Credit
* Additional User Role (Manager Role)
  * [Use Case 8: Account Creation](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-8:-Account-Creation)
  * [Use Case 9: User Authentication](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-9:-User-Authentication)
* Anonymous Orders
  * [Use Case 13: Anonymous Orders](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Use-Case-13:-Anonymous-Orders) 

### Non-Functional Requirements
***
The persistence code will be in Java. The frontend will be a combination of HTML, Javascript, and Angular. 

#### UI enhancements 
Create a logo for our CoffeeMaker system which can be seen on the page. We also wish to adapt all the CoffeeMaker pages to fit a cohesive theme. This means redesigning the pages that still adhere to the UI design of the old CoffeeMaker system to match the UI of our new system which includes updating buttons, headings, and data alignments.

* [Developers' Guide](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Developers'-Guide)
* [Users' Guide](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/Users'-Guide)

### Constraints
***
The Implementation of CoffeeMaker must be Java. The database must be MySQL. The frontend must be AngularJS. The frontend and backend must interact using SpringBoot and Hibernate. Unit tests must be written in JUnit. 

### Planned Extra Credit
***
* Add Checkstyle Badge
* Additional User Role
* Anonymous Orders
* Order History
* Privacy Policy