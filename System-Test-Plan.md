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
|testStaffUser <br> |Preconditions: CoffeeMaker is running. <br> 1. Open CoffeeMaker <br> 2. Enter "staff" for username and "s3cUrePa$$" for password. <br> 3. Click Log in. | The user is taken to the home screen with all of the staff's options. <br> | (FILL) |
|testStaffCompleteOrder <br> | Preconditions: testStaffUser and some user has placed an order with sufficient inventory to complete <br> 1. Staff is at home screen for staff. <br> 2. Click "View orders" <br> 3. Staff selects an order and completes it. <br> | User can see this updated and so can staff, order is saved to order history list. <br> | (FILL) |
|testStaffNon-CompleteOrder <br> | Preconditions: testStaffUser and some user has placed an order with insufficient inventory to s complete. <br> 1. Staff is at home screen for staff. <br> 2. Click "View orders" <br> 3. Staff selects an order to attempt to complete it. <br> | Error message with message "Error completing order" is displayed. <br> | (FILL) |
|testStaffAddRecipe <br> | Preconditions: testStaffUser and water and lemon ingredients exist <br> 1. Staff is at home screen for staff <br> 2. Click "View Recipes" <br> 3. Staff clicks "New Recipe" <br> 4. Staff enters "Drink" for name, adds ingredients "water" and "lemon" the clicks "Submit" | Recipe is now available to Users and Staff can view or delete it from View Recipes page | (FILL) |
|testStaffDeleteRecipe <br> | Preconditions: testStaffUser and at least one recipe exists in the recipe list. <br> 1. Staff is at home screen for staff <br> 2. Click "View Recipes" <br> 3. Staff clicks "Delete Recipe" beside one of the recipes in the list. <br> | Users can no longer order this recipe, it no longer exists in the staff list and all orders using this recipe are canceled. | (FILL) |
|testStaffAddInventory <br> | Preconditions: testStaffuser and ingredients exist in inventory <br> 1. Staff is at staff home screen <br> 2. Staff clicks "View Inventory" <br> 3. Staff views current inventory and enters 9 as a new number for the ingredient "water" <br> | Staff inventory updates water ingredient with value 9 and user orders requiring this amount can now be completed. <br> | (FILL) |  

