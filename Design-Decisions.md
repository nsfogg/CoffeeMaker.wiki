### Design Decisions

#### Frontend Decisions
We decided to add a central login page that will allow Customer, Barista, Manager, and Guest accounts to login to their respective menus. Due to User Authentication, we must now be able to create accounts in the system, the system will always have a manager account, symbolizing an owner. This account can create new Baristas and Managers. Customers can create new Accounts within the central login page. Ordering Beverage pages will not be changed, however, this page will only be made available to Customer and Guest Accounts. For Adding Ingredient, Managing Inventory, Add Recipe, Edit Recipe, Delete Recipe, the pages will remain the same as their functionality will not change, however, only Manager accounts will have access to these pages. The pages that used to be call Make Coffee will be renamed to Fulfill Orders, this page will have to be largely edited due to the new feature where Barista can see and fulfill customer orders. A new addition to our system is Create Order, which customers may submit their own order for the beverage they would like to purchase. We will also need a new page where customers can see and review the order they have made as well as being able to pickup available orders. While some of these pages will be re-used, their access will be limited due to the different type of user accounts.

### Backend Decisions 
We decided to keep the existing structure of the backend code. We built off this to add functionality for added users and orders functionality. This involved following the model/controller/service/repository flow, so we added the an appropriate user and order classes and methods under each of those packages. 

Our User class will handle determining what type a user is by level of permissions (i.e Customer = 0, Barista = 1, and Manager = 2). It also contains boolean return methods to check if the user is a manager, barista, or customer. This is important for the added functionality of editing previously implemented methods (such as addRecipe and the like) to include a user parameter. This is used to check, before completing the method operations, that the user is permitted to be using this method. This is added as an extra layer of authentication and security.

Our Order class consists of a recipe object as well as a customerId linking it to the responsible customer and a boolean check for its complete and pickup status. These work in flow with the User object and its OrderAPIController to make use of the same API calls to have different outcomes depending on the status of the user making the call. For example, if Orders GET request is called by a customer all of the orders made by that customer are returned. If the user had staff level access all Orders in the system would be returned. These features add helpful functionality with clunkiness and redundancies in the code.

We have decided to implement a series of DTO (Data Transfer Objects) as only one object is allowed to be contained within the request body. As such we have included different "objects" created such as a user with an ingredient object, a user that has paid for their order, a user with a recipe object, and so on. With this design, we hope to achieve a backend implementation that will allow each API endpoint on the frontend to be able to connect to one to many versions of what each user and their functionalities are within the backend.

Additionally, we have modified our logic, particularly with getting a user's list of orders. We have simplified all information to be present within the getOrders method to allow for the front end to properly connect and obtain the specific information they need about a user's information and order. This change caused our API logic to be modified to call a PUT request rather than a GET request to bypass the request body parameter and access the user's information manually. 

### Frontend Design Elements
[[https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/032fcd2b0dec376030b7186110d00ace4e803f0b/CoffeeMakerTeam/images/frontend_designs/UC1_9FEDesign.png]]
[[https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/032fcd2b0dec376030b7186110d00ace4e803f0b/CoffeeMakerTeam/images/frontend_designs/UC8FEDesign.png]]
[[https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/032fcd2b0dec376030b7186110d00ace4e803f0b/CoffeeMakerTeam/images/frontend_designs/UC10FEDesign.png]]
[[https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/032fcd2b0dec376030b7186110d00ace4e803f0b/CoffeeMakerTeam/images/frontend_designs/UC11FEDesign.png]]
[[https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/032fcd2b0dec376030b7186110d00ace4e803f0b/CoffeeMakerTeam/images/frontend_designs/UC12FEDesign.png]]
[[https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/032fcd2b0dec376030b7186110d00ace4e803f0b/CoffeeMakerTeam/images/frontend_designs/UC13FEDesign.png]]
### Backend Design Elements 

__Static Design UML__

[[https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/main/CoffeeMakerTeam/images/CoffeeMakerV3.0.png]]

__Dynamic Design For Make Coffee Use Case__

[[https://github.com/CoffeeMaker/blob/main/CoffeeMakerTeam/images/dynamicDesignMakeCoffee.png]]

__Dynamic Design For Create User Use Case__

[[https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/subteam_backend/CoffeeMakerTeam/images/DynamicDesign_CreatAccount.png]]

__Dynamic Design For Log In Use Case__
![Dynamic Design for log in](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/blob/717ae434526ba2fca092e3679daaca3afc086b8e/CoffeeMakerTeam/images/Log-in-Dynamic%20DesignV1.1.png)