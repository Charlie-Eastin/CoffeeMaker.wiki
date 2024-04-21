# Static Design

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/cf9f1188635264645c9d679e352abf8d6d2e184a/CoffeeMaker-Individual/images/StaticOrders.png)

Created by Charlie, Joseph, and Grant

The Order model was created to map what a customer is ordering and the stage in preparation of the order. An order has an id, status, recipe to be made, and name to help uniquely identify it. Currently each order has a 1:1 relationship with a recipe but that can be changed if needed. The user roles of customer and staff were also modified to facilitate the modification and creation of orders. The customer now has a list of orders and the ability to make a new order via addOrder and pick it up via pickupOrder(); The staff can get and prepare orders via getOrder and fulfillOrder. The APIOrderController was added to facilitate the addOrder function by the customer using the existing makeCoffee method to verify there are enough ingredients. The new OrderService works with the new OrderRepository to get/save orders from customers with the intention of staff getting them to prepare.

## Design Changes
We ended up deviating from this design quite a bit. There were changes in this design that were talked about in the previous design changes UML diagram that I won't cover. That being said we did change pickupOrder() to take in an orderId. We also changed the order class itself to not be associated with a User because it wasn't very necessary. We also ended up putting most of the API endpoints within the Customer and Staff class.

# Dynamic Design

Dynamic Design is the same for Customer Order Pickup and can be found here: https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/wiki/Customer-Order-Pickup-%E2%80%90-Backend-Design

# Endpoints:

**GET**

Name of Function: getOrders()

Relative URL: /api/v1/orders

Description: REST API method to gain access to all orders


JSON Data for a order:
```
[
     {
         "id": 7,
         "user": "test",
         "recipe": "coffee",
         "status": "requested"
     {
]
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

## Add Order Design Changes
We ended up making the url /api/v1/{name}/orders for easier organization.

**PUT**

Name of Function: fufillOrder(order:Order)

Relative URL: /api/v1/orders/orderId

Description: REST API method to edit order status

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
     "status": fufilled
 }
```

JSON Output
```
 {
     "message": "Order status changed"
 }
```

We would expect the API to return a 200/OK and the output above





