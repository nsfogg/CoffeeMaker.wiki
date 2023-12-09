To run the tests: 
1. Right click of CoffeeMakerApplication class in the Package Explorer under the CoffeeMaker package 
2. Select Run As > Java Application

The tests files will be located in the test/ folder and the contents of the files used in testing are below: 

<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestCreateCustomerAccount
   </td>
   <td>Hunter Blake (hwblake)
   </td>
   <td>Preconditions: <li> A Manager account exists in the system

<p>

1. Run CoffeeMaker
<p>

2. Select **Create Customer Account** 
<p>

3. Enter in a desired "usr" for Username and "pswd" for Password
<p>

4. Select **Confirm** button
<p>
   </td>
   <td>
<ul>

<li>User is returned to the Main Display Menu

<li>The Customer account has been created

<li>The User can sign into the Customer account and be display their Customer CoffeeMaker Menu

</li>
</ul>
   </td>
   <td>
<ul>

<li>User is returned to the Main Display Menu

<li>The Customer account has been created

<li>The User can sign into the Customer account and be display their Customer CoffeeMaker Menu

</li>
</ul>
   </td>
  </tr>
</table>


<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestCreateStaffAccount
   </td>
   <td>Hunter Blake (hwblake)
   </td>
   <td>Preconditions: <li> A Manager account exists in the system

<p>

1. Run CoffeeMaker

<p>

2. Login using Manager username and password
<p>

3. Select **Manage Accounts**
<p>

4. Select **Create Staff Account**
<p>

5. Enter in new Staff Username and Password. "usr" for username and "pswd" for password.
<p>

6. Select **Confirm**
<p>
   </td>
   <td>
<ul>

<li>User is returned to the Main Display Menu

<li>The Staff account has been created

<li>The User can sign into the Staff account and be display their Barista CoffeeMaker Menu

</li>
</ul>
   </td>
   <td>
<ul>

<li>User is returned to the Main Display Menu

<li>The Staff account has been created

<li>The User can sign into the Staff account and be display their Barista CoffeeMaker Menu

</li>
</ul>
   </td>
  </tr>
</table>



<hr>


<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestCreateManagerAccount
   </td>
   <td>Hunter Blake (hwblake)
   </td>
   <td>Preconditions: <li> A Manager account exists in the system

<p>

1. Run CoffeeMaker

<p>

2. Login using Manager username and password
<p>

3. Select **Manage Accounts**
<p>

4. Select **Create Manager Account**
<p>

5. Enter in new Manager Username and Password. "usr" for username and "pswd" for password.
<p>

6. Select **Confirm**
<p>
   </td>
   <td>
<ul>

<li>User is returned to the Manager CoffeeMaker Menu

<li>The new Manager account has been created

<li>The new Staff user can sign into the Staff account and be displayed their Manager CoffeeMaker Menu

</li>
</ul>
   </td>
   <td>
<ul>

<li>User is returned to the Manager CoffeeMaker Menu

<li>The new Manager account has been created

<li>The new Staff user can sign into the Staff account and be displayed their Manager CoffeeMaker Menu

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestViewBeverageOrders
   </td>
   <td> Maggie Lin (mclin)
   </td>
   <td>Preconditions: 
<li> A Baristas account exists in the system
<li> At least one customer has submitted an order with id 0.

<p>

1. Run CoffeeMaker

<p>

2. Select **Login Barista Account**
<p>

3. Enter in a valid Username and Password
<p>

4. Select **Submit**
<p>

5. Click the **View Beverage Orders** option from the menu
<p>

6. Click on the beverage order with id 0.
<p>
   </td>
   <td>
<ul>

<li>The user is directed to a page where all customer beverage orders are displayed

<li>The user can select an order to fulfill

<li>When clicking on a particular beverage order, information about the beverage shows up, and a button called "Fulfill Order" is displayed 

</li>
</ul>
   </td>
   <td>
<ul>

<li>The user is directed to a page where all customer beverage orders are displayed

<li>The user can select an order to fulfill

<li>When clicking on a particular beverage order, information about the beverage shows up, and a button called "Fulfill Order" is displayed 

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestFulfillBeverageOrders
   </td>
   <td> Maggie Lin (mclin)
   </td>
   <td>Preconditions: 
<li> A Baristas account exists in the system
<li> At least one customer has submitted an order with id 0

<p>

1. Run CoffeeMaker

<p>

2. Select **Login Barista Account**
<p>

3. Enter in a valid Username and Password
<p>

4. Select **Submit**
<p>

5. Click the **View Beverage Orders** option from the menu
<p>

6. Click on the beverage order with id 0
<p>

7. Click on the “Fulfill Order” button
<p>
   </td>
   <td>
<ul>

<li>The user will be redirected to the updated view of the beverage orders

<li>The beverage order that has been completed will disappear from the list

<li>The customer will be notified that their order is ready for pickup

<li>The ingredients used to fulfill the order will be subtracted from the inventory

</li>
</ul>
   </td>
   <td>
<ul>

<li>The user will be redirected to the updated view of the beverage orders

<li>The beverage order that has been completed will disappear from the list

<li>The customer will be notified that their order is ready for pickup

<li>The ingredients used to fulfill the order will be subtracted from the inventory

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestViewCustomerOrder
   </td>
   <td> Maggie Lin (mclin)
   </td>
   <td>Preconditions: 
<li> A Baristas account exists in the system
<li> A customer account exists in the system
<li> The customer has submitted an order

<p>

1. Run CoffeeMaker

<p>

2. Select **Login Customer Account**
<p>

3. Enter in a valid Username and Password
<p>

4. Select **Submit**
<p>

5. Click the **Order Status** option from the menu
<p>

   </td>
   <td>
<ul>

<li>The user will be able to see the status of their order

<li>If the order has been completed by a barista, the order will be displayed as ready for pickup with a button that says “Pickup Order”

</li>
</ul>
   </td>
   <td>
<ul>

<li>The user will be able to see the status of their order

<li>If the order has been completed by a barista, the order will be displayed as ready for pickup with a button that says “Pickup Order”

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestCustomerOrderPickup
   </td>
   <td> Maggie Lin (mclin)
   </td>
   <td>Preconditions: 
<li> A Baristas account exists in the system
<li> A Barista has completed the customer's order
<li> A customer account exists in the system
<li> The customer has submitted an order

<p>

1. Run CoffeeMaker

<p>

2. Select **Login Customer Account**
<p>

3. Enter in a valid Username and Password
<p>

4. Select **Submit**
<p>

5. Click the **Order Status** option from the menu
<p>

6. Click the button that appears beside the order named “Pickup Order”
<p>

   </td>
   <td>
<ul>

<li>The order will disappear from the Order Status window

</li>
</ul>
   </td>
   <td>
<ul>

<li>The order will disappear from the Order Status window

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestOrderAnonymously
   </td>
   <td> Alexandar Lewis(aalewis3)
   </td>
   <td>Preconditions: 
<li> None
<p>

1. Run CoffeeMaker

<p>

2. Select **Login Anonymously**
<p>

3. The user clicks “Order Beverage” from the menu
<p>

4. The user selects a beverage on the menu (Coffee)
<p>

5. The user enters a valid amount for payment ($5)
<p>

6. Click the button that says “Confirm Order”
<p>

   </td>
   <td>
<ul>

<li>The user will be directed to the Order Status window

</li>
</ul>
   </td>
   <td>
<ul>

<li>The user will be directed to the Order Status window

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestOrderWithAccount
   </td>
   <td> Alexandar Lewis(aalewis3)
   </td>
   <td>Preconditions: 
<li> A user account exists
<p>

1. Run CoffeeMaker

<p>

2. Select **Login Customer Account**
<p>

3. Enter in a valid Username and Password (Username: StudentsRule  Password: TheBestStudent1)
<p>

4. Select **Submit**
<p>

5. The user clicks “Order Beverage” from the menu
<p>

6. The user selects a beverage on the menu (Coffee)
<p>

7. The user enters a valid amount for payment ($5)
<p>

8. Click the button that says “Confirm Order”
<p>

   </td>
   <td>
<ul>

<li>The user will be directed to the Order Status window

</li>
</ul>
   </td>
   <td>
<ul>

<li>The user will be directed to the Order Status window

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestLogout
   </td>
   <td> Alexandar Lewis(aalewis3)
   </td>
   <td>Preconditions: 
<li> A user account exists
<p>

1. Run CoffeeMaker

<p>

2. Select **Login Customer Account**
<p>

3. Enter in a valid Username and Password (Username: StudentsRule  Password: TheBestStudent1)
<p>

4. Select **Submit**
<p>

5. The user clicks “Logout” 
<p>

6. The user reloads the page
<p>

   </td>
   <td>
<ul>

<li>The user is still logged out after the page refresh, the user will be on the login screen

</li>
</ul>
   </td>
   <td>
<ul>

<li>The user is still logged out after the page refresh, the user will be on the login screen

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestTimeout
   </td>
   <td> Alexandar Lewis(aalewis3)
   </td>
   <td>Preconditions: 
<li> A user account exists
<p>

1. Run CoffeeMaker

<p>

2. Select **Login Customer Account**
<p>

3. Enter in a valid Username and Password (Username: StudentsRule  Password: TheBestStudent1)
<p>

4. Select **Submit**
<p>

5. The user waits ten minutes
<p>

6. The user reloads the page
<p>

   </td>
   <td>
<ul>

<li>The page should refresh to the login screen with the user logged out

</li>
</ul>
   </td>
   <td>
<ul>

<li>The page should refresh to the login screen with the user logged out

</li>
</ul>
   </td>
  </tr>
</table>



<hr>



<table>
  <tr>
   <td>Test ID
   </td>
   <td>Author
   </td>
   <td>Description
   </td>
   <td>Expected Results
   </td>
   <td>Actual Results
   </td>
  </tr>
  <tr>
   <td> TestViewHistory
   </td>
   <td> Alexandar Lewis(aalewis3)
   </td>
   <td>Preconditions: 
<li> A manager account exists
<p>

1. Run CoffeeMaker

<p>

2. Select **Login Manager Account**
<p>

3. Enter in a valid Username and Password (Username: StudentsRule  Password: TheBestStudent1)
<p>

4. Select **Submit**
<p>

5. The user clicks "Order History" from the menu options
<p>

   </td>
   <td>
<ul>

<li>A list of the 3 most recent orders shows up (Ice Coffee, Pumpkin Latte, Macchiato)
<li>The total revenue is displayed ($3456.43)

</li>
</ul>
   </td>
   <td>
<ul>

<li>A list of the 3 most recent orders shows up (Ice Coffee, Pumpkin Latte, Macchiato)
<li>The total revenue is displayed ($3456.43)

</li>
</ul>
   </td>
  </tr>
</table>