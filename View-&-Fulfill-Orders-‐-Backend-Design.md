# Static Design

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/cf9f1188635264645c9d679e352abf8d6d2e184a/CoffeeMaker-Individual/images/StaticOrders.png)

Created by Charlie, Joseph, and Grant

ADD EXPLANATION

# Dynamic Design

Dynamic Design is the same for Customer Order Pickup and can be found here: https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/wiki/Customer-Order-Pickup-%E2%80%90-Backend-Design

# Endpoints:

**GET**

Name of Function: getOrders()

Relative URL: /api/v1/orders

Description: REST API method to gain access to all orders

JSON Data for a customer user:
```
ADD INFORMATION
```

Add status

**POST**

Name of Function: addOrder(money: int, recipe: Recipe)

Relative URL: /api/v1/orders

Description: REST API method to add an order to the database

JSON Input
```
 {
     "money": 5,
     "Customer":
     {
         "name": "John",
         "money: 10
     },
     "Recipe": 
     {
         "id": 1,
         "name": "Caramel Coffee",
         "price": 3,
         "ingredients": 
         [
             "Ingredient": 
             {
                 "id": 2,
                 "name": "Coffee",
                 "amount": 1
             },
             "Ingredient":
             {
                 "id": 3,
                 "name": "Caramel",
                 "amount": 2
             }
         ]   
     },
     "status": created
 }
```

JSON Output
```
 {
     "message": "Order successfully added"
 }
```

We would expect the API to return a 200/OK and the output above




