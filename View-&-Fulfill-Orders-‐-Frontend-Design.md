# Task Flows

**Scenario One**: There are no orders to pick up. View orders page has no orders.

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|Staff user brings up the view/fulfill orders page |The Staff main menu needs to have a "View and Fulfill Orders" option |Group it in with the current options |
|Staff user is able to know that they are on the page to view and fulfill orders, even thought there are no orders on the screen |Label on the view orders page, "Active Orders:" with a blank space below. Optionally, there could be a label that says "There are no active orders" to directly let the user know this |This label is at the top of the page and the blank space is below | 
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

**Scenario Three**: Staff tries to complete order with insufficient ingredients, then deletes order.

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|Staff user brings up the view orders page | | |
|Staff can see all of the orders and associated information with each order | | |
|Staff clicks tries to click complete on an order that has insufficient ingredients. |The button from scenario 2 covers this | |
|Staff is able to tell that they were unable to fulfill the order |Label that contains the error message "Insufficient Ingredients" |Label should be placed next to the button where the unsuccessful fulfillment happened |
| Staff clicks the Delete button | This button is associated with each order and on click, it updates the order from the list as well as the customer's list with a status of "Canceled", the customer can not pick up this order. | A message confirming or denying the deletion displays in place of the order|