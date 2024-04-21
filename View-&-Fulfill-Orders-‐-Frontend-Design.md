# Task Flows

**Scenario One**: There are no orders to pick up. View orders page has no orders.

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|Staff user brings up the view/fulfill orders page |The Staff main menu needs to have a "View and Fulfill Orders" option |Group it in with the current options |
|Staff user is able to know that they are on the page to view and fulfill orders, even thought there are no orders on the screen | Optionally, there could be a label that says "There are no active orders" to directly let the user know this |This label is at the top of the page and the blank space is below | 
|Staff user returns to the main menu |View orders page needs a link back to the main menu |Label is out of the way and at the bottom of the page like the pages in the rest of the system |

**Scenario Two**: Staff Completes order.

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|Staff brings up the view orders page | | |
|Staff can see all of the orders and associated information with each order |Each order and the information associated, customer name and order details, with each order is displayed as a row of information. The order's beverage, status and any other necessary information (ID?), each has their own label. This is represented in a table-like structure with labels on the top to explain what each column is showing. Next to each table row entry is an option to "Complete" orders. There is also on option to delete orders. |This will make up the middle of the page and will be the main focus of the page|
|Staff clicks "Complete" on an existing customer order. |Button associated with each order that allows the staff to fulfill the order. When the button is pressed, the order updates to complete and awaits pickup by customer to be deleted from backend. |Text on the button says "Complete Order" |
|Staff user returns to the main menu | | |

**Scenario Three**: Staff tries to complete order with insufficient ingredients.

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|Staff user brings up the view orders page | | |
|Staff can see all of the orders and associated information with each order | | |
|Staff clicks tries to click complete on an order that has insufficient ingredients. |The button from scenario 2 covers this | |
|Staff is able to tell that they were unable to fulfill the order |Label that contains the error message "Insufficient Ingredients" |Label should be placed next to the button where the unsuccessful fulfillment happened |
| Staff returns to main menu. | | |

**Scenario Four**: Staff tries to complete order with insufficient ingredients, then deletes order.

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|Staff user brings up the view orders page | | |
|Staff can see all of the orders and associated information with each order | | |
|Staff clicks tries to click complete on an order that has insufficient ingredients. |The button from scenario 2 covers this | |
|Staff is able to tell that they were unable to fulfill the order |Label that contains the error message "Insufficient Ingredients" |Label should be placed next to the button where the unsuccessful fulfillment happened |
| Staff clicks the Delete button | This button is associated with each order and on click, it updates the order from the list as well as the customer's list with a status of "Canceled", the customer can not pick up this order. | A message confirming or denying the deletion displays in place of the order|

# Wireframes 
The view Orders page should be easily viewable with the other options for staff, on the view Orders page, in this case there are no orders and therefore no buttons. The user may return to their home screen by clicking the "Home" button.
![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/main/CoffeeMaker-Individual/images/TP-ViewWF5.png)

The user opens the view orders page and there are three recipes within the view orders list. They display their id, Recipe name, customer it belongs to and Status. Status is a string that each order has to display its current status to both staff and customer, READY means available to pick up but not picked up, NOT READY means not available to pick up, PICKUP means the order has been picked up and can be safely deleted, CANCELED means the order has been deleted from the staff side. Here, each order is displayed in a list with their fields showing, the staff have an option to complete or delete each order. The buttons to the side make it easy to see which object the button pertains to. The user clicks Complete and the complete button is disabled, only when successful. Then the status is updated to READY and persists in the list until deleted or picked up status is received. The customer should be notified when the staff updates status and vice versa.

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/main/CoffeeMaker-Individual/images/TP-ViewWF2.png)

The user tries to complete the order but the inventory has insufficient ingredients for the recipe requested, an error message displays under the list that says "Insufficient Ingredients", the complete button is still available but the error will display again. This is so the staff may add inventory and click it again successfully. The object persists in the database and no status is updated.

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/main/CoffeeMaker-Individual/images/TP-ViewWF3.png)
This time, after the user tries unsuccessfully to complete the order, they decide to delete it. This will remove the object from the staffs order list and update the status of the same object, which persists in the customer's order list and updates to CANCELED.

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/main/CoffeeMaker-Individual/images/TP-ViewWF4.png)


# Design Alterations
We ended up deleting the remove functionality from the staff options, only allowing a complete option. This was changed so that an endpoint requiring a customer to delete was not used in the staff functionality. The delete order route was already occupied by this endpoint so we would need a customer, since the functionality was not REQUIRED by the problem statement, the remove functionality was removed.

