Function: ```order(String recipeName, PaidUserDTO body)```

Route: ```POST /orders/{recipeName}``

Description: This will put an order in the system for a barista to fulfill. It requires the recipe to be made along with the user object for authentication

Data Details: There is no expected data for this API call

An expected input would be

```
{
  'paid': '572'
  'authUser':
  {
    'userName': 'jsmith'
    'permission': 0
    'password': 109823701273
  }
}

```
This would add an order to the list of orders.

---

Function: ```getOrders(User user)```

Route: ```GET /order/status```

Description: This will return the orders in the system for a customer. It requires the user along with the user object for authentication

Data Details: It is expected that there is an order in the system.

An expected input would be

```
{
    'userName': 'jsmith'
    'password': 109823701273
}

```
This would return the status of order 1.

---

Function: ```completeOrder(IdUserDTO body)```

Route: ```POST /order/order```

Description: This will update the status of an order to completed. It requires the orderId along with the user object for authentication

Data Details: It is expected that there is an order in the system.

An expected input would be

```
{
  'id': 1,
  'authUser':
  {
    'userName': 'bsmith'
    'permission': 1
    'password': 109243701273
  }
}

```
This would update the order to complete and return nothing.

---

Function: ```pickUpOrder(IdUserDTO body)```

Route: ```POST /order/pickup```

Description: This will pickup an order so the system updates the database. It requires the orderId along with the user object for authentication

Data Details: It is expected that there is a completed order in the system.

An expected input would be

```
{
  'id': 1,
  'authUser':
  {
    'userName': 'jsmith'
    'permission': 0
    'password': 109823701273
  }
}

```
This will complete the order, but return nothing

---


Function: ```makeUser(String userName, String password, int permission, User user)```

Route: ```POST /users```

Description: This will create a new user in the system. It requires the new userName, the password, the permission level, and an authentication parameter -user- so that higher-level users can not be made by nonmanagers.

Data Details: It is only expected that there is a manager in the system

An expected input would be

```
{
  'userName': 'jdoe',
  'password': 'correcthorsebatterystaple',
  'permission': 0,
  'user':
  {
    'userName': 'jsmith'
    'permission': 1
    'password': 109823701273
  }
}

```
This would create and return a new user

---


Function: ```login(String userName, String password)```

Route: ```GET /user/{userName}```

Description: This will return a saved user in the system. It requires the userName and the password of the desired user.

Data Details: It is only expected that there is a user in the system

An expected input would be

```
{
  'userName': 'jdoe',
  'password': 'correcthorsebatterystaple'
}

```
This would return a user

---


Function: ```getOrders(userName, password)```

Route: ```GET /user/orders```

Description: This will get a user's orders. It requires the user.

Data Details: It is only expected that there is a user in the system

An expected input would be

```
{
  'userName': 'jsmith'
  'password': 109823701273
}

```
This would return the user's orders

---


Function: ```deleteUser(String userName, User user)```

Route: ```DELETE /user/{name}```

Description: This will delete a user from the system. It requires the userName to delete along with an authentication parameter -user- so that only higher-level users can delete users.

Data Details: It is only expected that there is a manager in the system to do the deletions

An expected input would be

```
{
  'userName': 'jdoe',
  'user':
  {
    'userName': 'jsmith'
    'permission': 2
    'password': 109823701273
  }
}

```
This would delete the user and return nothing

---