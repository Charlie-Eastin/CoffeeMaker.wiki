
Static UML design is the same for View/Fulfill Orders and can be found here: https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/wiki/View-&-Fulfill-Orders-%E2%80%90-Backend-Design


## Dynamic Design
![Untitled](https://media.github.ncsu.edu/user/22805/files/6f996402-dc6c-4fd2-8413-07732076bab7)

This design assumes that the user has already logged in like depicted in the user roles sequence diagram and that there exists recipe that the inventory has enough ingredients for. For a order to be picked up it first needs to be requested by a user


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