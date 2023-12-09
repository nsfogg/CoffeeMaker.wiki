A customer’s display is updated when their order is fulfilled. They can then pickup their order.

### Preconditions
A customer has logged in and ordered a beverage or completed an anonymous order without logging in

### Main Flows
1. The User selects the Order Status option from the menu [No Orders]
2. The User is directed to a page where their ordered beverages are displayed
3. A Staff member fulfills the user’s order
4. The User’s order status for that beverage is updated and a ‘Pickup Order’ option now available
5. The User selects ‘Pickup Order’ and is directed back to the Customer CoffeeMaker Menu

### Alternative Flows
[No Orders] If a user has not ordered a beverage before selecting order status, the page displays that no order has been placed

### Sub Flows
[Timeout Session] The authenticated session is automatically terminated after 10 minutes of inactivity

### Data Formats
Beverage Order Name: ```String```

Beverage Order Status: ```String```

### Acceptance Scenarios
 - A user wishes to check up on the status of their coffee order after placing it, the user selects the Order Status option, and their coffee is shown with a status of ‘In progress’ as the order has not been fulfilled by the staff yet.
 - A user wishes to check up on the status of their bottled water order after placing it, the user selects the Order Status option, and their bottled water is shown with a status of ‘Ready for Pickup’ and a button is available to pick up the order. The user selects the button and picks up their order.
 - A user wishes to see the Order Status of their orders, but has yet to order anything. They select the Order Status option, and are shown an empty page stating no orders have been placed.
 - A user wishes to check up on the status of their coffee order after placing it, the user selects the Order Status option, and their coffee is shown with a status of ‘Ready for Pickup’ and the user selects the Pickup button. The user then selects the Order Status option again and the coffee order is no longer listed as it has been successfully picked up.