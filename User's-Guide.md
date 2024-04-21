# Logging in

All users will be redirected to a login page upon opening the site.

![Login page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/51c7e653c1df2afda664db01739036f7ed2c70f7/CoffeeMaker-Individual/images/UG-Login.png)

For users, enter your specified username and password. If you are not a registered user, or if your information was removed from the system for any reason, you will need to contact a system administrator.
For staff members, enter your specified username and password. Login information is deleted upon contract termination.

# Customer Options

Customers will see a page like this:

![CustomerIndex](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/6b4fc56e1106ac01492ef9bffe0edae102b2859c/CoffeeMaker-Individual/images/UG-CustomerIndex.png)

As you can see, customers are able to make an order and view the order status.

## Making an order

![MakeOrder](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/6b4fc56e1106ac01492ef9bffe0edae102b2859c/CoffeeMaker-Individual/images/UG-MakeOrder.png)

First, select the type of beverage you wish to make. These correspond to recipes that are available to be made by the staff. Then, enter the amount you wish to pay for the beverage. If you do not have enough money for the transaction, then we kindly suggest you return with the required amount. If you do, your order will be placed and you will be redirected to the order status page.

## Checking your order

![Customer pickup.](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/51c7e653c1df2afda664db01739036f7ed2c70f7/CoffeeMaker-Individual/images/UG-CustomerPickup.png)

Once an order has been placed, navigate to the order pickup page. You will be able to view the status of your order.
<br>
Key: <br>
Incomplete- Your order has been placed and will be ready shortly <br>
Completed - Your order has been completed and is ready for pickup <br>

Click on the button in order to pick up your order, where you can then place another order if you wish. Picking up an incomplete order will fail. Wait until a staff member has marked it as complete.

# Staff Options

Staff members have a variety of choices, as seen in the following image:

![StaffIndex](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/6b4fc56e1106ac01492ef9bffe0edae102b2859c/CoffeeMaker-Individual/images/UG-StaffIndex.png)

To put it simply, staff members can handle customer orders, manage the inventory, or manage the recipes in the system.

## Update Inventory

To update the inventory, there must first be ingredients in the system. If there are none, you will see this page:

![Empty Inventory](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/51c7e653c1df2afda664db01739036f7ed2c70f7/CoffeeMaker-Individual/images/UG-EmptyInventory.png)

To add an ingredient, click the "Add Ingredient" button. Once you have one ingredient or more, you can enter or alter their names and values in the inventory. Remember that entering negative values for an ingredient is not allowed. When you are done making the changes you want, click "Submit" to save your changes. There is NO AUTOSAVE. When you're done, click the home button to go back.

![Filled Inventory](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/51c7e653c1df2afda664db01739036f7ed2c70f7/CoffeeMaker-Individual/images/UG-FilledInventory.png)

## Add Recipe

To add a new recipe, navigate to the "Add Recipe" page using the staff home page. You'll see a screen that looks like the following:

![Add Recipe Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/51c7e653c1df2afda664db01739036f7ed2c70f7/CoffeeMaker-Individual/images/UG-AddRecipe.png)

To add a new recipe, enter the desired name and price, then add ingredients. A recipe cannot have no ingredients, so add at least one, as well as their amounts. Enter the name and price of the ingredient. To ensure this works with the inventory, make sure to enter the name EXACTLY (case sensitive) as is written in the inventory page. Alternatively, add the desired ingredient here and then add the ingredient to the inventory afterwards. Make sure the price is a positive value. Our corporation does not tolerate free recipes.

## Edit Recipe

To edit an existing recipe, navigate to the edit recipe page from the staff index menu. Once you've done that, you'll see a list of the current recipes in the system. 

![Edit Recipe Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/51c7e653c1df2afda664db01739036f7ed2c70f7/CoffeeMaker-Individual/images/UG-EditRecipe.png)

Click on the recipe you want to edit. The screen should now show the details of the recipe. Edit each field exactly as you did when creating the recipe in order to change it to what you desire it to be. Then, make sure to press the submit button when you're done. If you do not press submit, your changes will not be saved.

## Delete Recipe

To delete an existing recipe, navigate to the delete recipe page from the staff index menu. Once you've done that, you'll see a list of the current recipes in the system.

![Delete Recipe Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/51c7e653c1df2afda664db01739036f7ed2c70f7/CoffeeMaker-Individual/images/UG-DeleteRecipe.png)

To delete a single recipe, click on the recipe you wish to delete, then press the "Delete" button. To delete all recipes, make sure the check box labeled "Delete all recipes?" is marked before you press the delete button. 

## Fulfill orders

To fulfill an order that the customer has placed, navigate to the "View orders" screen. It should look this the following:

![ViewOrders](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/6b4fc56e1106ac01492ef9bffe0edae102b2859c/CoffeeMaker-Individual/images/UG-ViewOrders.png)

Once you've done that, simply click the "Complete" button. It will be marked complete and disappear, but on the user's screen it will appear green and say complete, and they can pick it up.

# Logging out.

When you wish to log out, you must return to the index page if you are not already there. To reach the index page, click the "Home" button in the bottom left. Be warned, this will not save any changes you made to the page you are currently on. Then, when at the index page, you should see a "Sign out" button in the same position as where the home button was, the bottom left. Click the sign out button to return to the log-in page. Make sure to log out when you are using a public computer, or when others may access your workstation.

![SignOut](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/6b4fc56e1106ac01492ef9bffe0edae102b2859c/CoffeeMaker-Individual/images/UG-SignOut.png)