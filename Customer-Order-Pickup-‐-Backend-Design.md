
Static UML design is the same for View/Fulfill Orders and can be found here: https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/wiki/View-&-Fulfill-Orders-%E2%80%90-Backend-Design

The Order model was created to map what a customer is ordering and the stage in preparation of the order. An order has an id, status, and name to help uniquely identify it.
The APIOrderController was added to facilitate the addOrder function by the customer using the existing makeCoffee method to verify there are enough ingredients. 
OrderService works with the OrderRepository to get/save orders from customers and 

## Dynamic Design
![Untitled](https://media.github.ncsu.edu/user/22805/files/6f996402-dc6c-4fd2-8413-07732076bab7)

This design assumes that the user has already logged in like depicted in the user roles sequence diagram and that there exists recipe that the inventory has enough ingredients for. For a order to be picked up it first needs to be requested by a user via addOrder, which is then verified for ingredient amounts in inventory via the makecoffee method. Once the order is verified to be viable, the user and status of the newly placed order as saved to the order repository. A user then makes the order and updates the status to indicate that the order is now ready to be placed up before a user picks the order up. A user will only be able to pick up their own orders because customers keep track of outstanding orders. Once the order has been picked up by the user that placed it then the order status will be updated one final time to indicate the entirety of the order process is complete and it will delete that order to avoid accumulating nonessential information.


# Endpoints:

**GET**

Name of Function: getOrder()

Relative URL: /api/v1/order/{id}

Description: REST API method to gain access to a specific order.

JSON Data for a order:
```
[
     {
         "name": "test",
         "id": 7,
         "status": "requested"
     {
]
```