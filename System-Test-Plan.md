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

|Test ID|Test Description|Expected Results|Actual Results|Passes?|
|-------|----------------|----------------|--------------|-------|
|testAuthenticateUser <br>|Preconditions: CoffeeMaker is running. <br> 1. Open CoffeeMaker <br> 2. Enter "customer" for username and "password" for password. <br> 3. Click Log in.|The user should be taken to the home screen with all of the user's options.| User is taken to home screen. Options are avalible | Yes |
|testOrderBeverage|Preconditions: testAuthenticateUser has passed, testStaffUser has passed.<br>1. Click "Order beverage" <br> 2. Click on Mocha<br> 3. Click "Order"|The staff page should show Mocha as an order along with the timestamp of the order. The user should see the status of their order as in progress.| Ordering beverage simply deducts the inventory immediately, without any staff page being used. | No |
|testUpdateOrderFailedStatus| Preconditions: testOrderBeverage has passed.<br> 1. Check status after staff have confirmed order. 2. User clicks "pick up"| Status should be "Not Ready", user does not pick up order| Failed precondition: testOrderBeverage does not pass| No |
|testUpdateOrderStatus | Preconditions: testOrderBeverage has passed, someone logged in as a staff member has successfully completed an order.<br> 1. Check status after staff have confirmed order. 2. User clicks "pick up"| Status should be "Ready", user picks up order| Failed precondition: testOrderBeverage does not pass| No |
|testStaffUser <br> |Preconditions: CoffeeMaker is running. <br> 1. Open CoffeeMaker <br> 2. Enter "administrator" for username and "adminpassword" for password. <br> 3. Click Log in. | The user is taken to the home screen with all of the staff's options. <br> | The user is taken to staff home screen. All staff options are available | Yes |
|testStaffInvalidLogin <br> | Preconditions: Coffeemaker is running. <br> 1. Open CoffeeMaker <br> 2. Enter "administrator" for username and "invalidpassword" for password. <br> 3. Click login. <br> | An error message displays "Unrecognized username/ password" | An error message is displayed: "Invalid Username and Password" | Yes |
|testStaffCompleteOrder <br> | Preconditions: testStaffUser and some user has placed an order with sufficient inventory to complete <br> 1. Staff is at home screen for staff. <br> 2. Click "View orders" <br> 3. Staff selects an order and completes it. <br> | User can see this updated and so can staff, order is saved to order history list. <br> | Fail at preconditions. No order queue system | No |
|testStaffNon-CompleteOrder <br> | Preconditions: testStaffUser and some user has placed an order with insufficient inventory to s complete. <br> 1. Staff is at home screen for staff. <br> 2. Click "View orders" <br> 3. Staff selects an order to attempt to complete it. <br> | Error message with message "Error completing order" is displayed. <br> | Precondition failed, no beverage order system is present. | No |
|testStaffAddRecipe <br> | Preconditions: testStaffUser <br> 1. Staff is at home screen for staff <br> 2. Click "View Recipes" <br> 3. Staff clicks "New Recipe" <br> 4. Staff enters "Drink" for name, adds ingredients "beans" and "spice" the clicks "Submit" | Recipe is now available to Users and Staff can view or delete it from View Recipes page | Recipe is avalible to Users and Staff can view or delete it from Recipes page | Yes |
|testStaffDeleteRecipe <br> | Preconditions: testStaffUser and at least one recipe exists in the recipe list <br> 1. Staff is at home screen for staff <br> 2. Click "View Recipes" <br> 3. Staff clicks "Delete Recipe" beside one of the recipes in the list. <br> | Users can no longer order this recipe, it no longer exists in the staff list and all orders using this recipe are canceled. | Users can no longer see or select this recipe, it no longer exists in the staff list, but since there is no ordering system no orders are cenceled | No |
|testStaffAddInventory <br> | Preconditions: testStaffuser <br> 1. Staff is at staff home screen <br> 2. Staff clicks "View Inventory" <br> 3. Staff views current inventory and enters 9 as a new number for the ingredient "beans" <br> | Staff inventory updates beans ingredient with value 9 and user orders requiring this amount can now be completed. <br> | Staff inventory updates correctly users can select and order beverages with this ingredient | Yes |  
|testStaffIngredientError <br> | Preconditions: testStaffUser <br> 1. Staff is at staff home screen <br> 2. Staff clicks "View Inventory" <br> 3. Staff views current inventory and enters -4 as a new number for the ingredient "beans" <br> | Webpage does not allow staff to submit and error message "Invalid input" displays | Webpage does not allow staff to submit and error message "Please select a value that is no less than 0" | Yes |
|testStaffRecipeError <br> | Preconditions: testStaffUser <br> 1. Staff is at staff home screen <br> 2. Staff clicks "View Recipes" <br> 3. Staff tries to add new Recipe with name "Drink" and does not add an ingredient. <br> | Staff cannot add recipe and error message "Cannot add recipe with zero ingredients" | Staff cannot add recipe and error message "Error while adding recipe" | Yes |
|testStaffRecipeNumberError <br> | Preconditions: testStaffUser <br> 1. Staff is at staff home screen <br> 2. Staff clicks "View Recipes" <br> 3. Staff tries to add new Recipe with name "Drink" and ingredient "beans" with value 0 | Staff cannot add recipe and error message "Cannot add recipe with zero ingredients" | Staff cannot add recipe, but there is no error message | No |

