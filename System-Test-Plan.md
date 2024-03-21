***Test Overview: <br>***
Setup:
For full reset, go to MySQL and drop schema of CoffeeMaker.
Right click on CoffeeMaker project -> run as -> java application.
Open a web browser, enter localhost:8080.

***Test User records:<br>***
User One: <br>
Username: user <br>
password: password <br>
User Two: <br>
username: administrator <br>
password adminPassword

***Test Database Information:<br>***
**Inventory:<br>**
Chocolate, 23<br>
Sugar, 25<br>
Spice: 2<br>
Beans: 5<br>
**Recipes:<br>**
Mocha:<br>
Chocolate, 5<br>
Sugar, 3<br>
Beans: 1<br>

|Test ID|Test Description|Expected Results|Actual Results|
|-------|----------------|----------------|--------------|
|testAuthenticateUser <br>|Preconditions: CoffeeMaker is running. <br> 1. Open CoffeeMaker <br> 2. Enter "user" for username and "password" for password. <br> 3. Click Log in.|The user should be taken to the home screen with all of the user's options.| (FILL) |
|testOrderBeverage|Preconditions: testAuthenticateUser has passed.<br>1. Click "Order beverage" <br> 2. Click on Mocha<br> 3. Click "Order"|The staff page should show Mocha as an order along with the timestamp of the order. The user should see the status of their order as in progress.| (FILL) |
|testUpdateOrderStatus|Preconditions: testOrderBeverage has passed.<br>1. Check status after staff have confirmed order.|Status should be "Ready"| (FILL)|
|
