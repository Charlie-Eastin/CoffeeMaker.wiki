# Task Flows

**Scenario One**: There are no orders to pick up. View orders page has no orders.

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|User brings up the view orders page |The Customer main menu needs to have a "View Orders" option |Group it in with the current "Make Order" option |
|User is able to know that they are on the page to view orders, even thought there are no orders on the screen |Label on the view orders page, "Active Orders:" with a blank space below. Optionally, there could be a label that says "There are no active orders" to directly let the user know this |This label is at the top of the page and the blank space is below | 
|User returns to the main menu |View orders page needs a link back to the main menu |Label is out of the way and at the bottom of the page like the pages in the rest of the system |

**Scenario Two**: Customer picks up an order that has been completed

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|User brings up the view orders page | | |
|User can see all of the orders and associated information with each order |Each order and the information associated with each order is displayed as a row of information. The order's beverage, status and any other necessary information (ID?) each has their own label. This is represented in a table-like structure with labels on the top to explain what each column is showing. |This will make up the middle of the page and will be the main focus of the page|
|User picks up an order that's complete |Button associated with each order that allows the user to pick up the order. When the button is pressed, the order is deleted both in the page view and on the backend |Text on the button says "Pick-Up" |
|User returns to the main menu | | |

**Scenario Three**: Customer tries to pick up an order that has not been completed yet

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|User brings up the view orders page | | |
|User can see all of the orders and associated information with each order | | |
|User clicks tries to pick up an order that's incomplete |The button from scenario 2 covers this | |
|User is able to tell that they were unable to pick up the order |Label that contains the error message |Label should be placed next to the button where the unsuccessful pickup happened |

# Wireframes

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/main/CoffeeMaker-Individual/images/Customer%20Order%20-%20No%20Orders.png?raw=true)
The user enters the page when they haven't made any orders. 

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/main/CoffeeMaker-Individual/images/Customer%20Order%20-%20Completed%20Order.png?raw=true)
The user enters the page when orders have been made. They click the Pick-Up button and remove the completed Latte order.

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/main/CoffeeMaker-Individual/images/Customer%20Order%20-%20Incomplete%20Order.png?raw=true)
The user enters the page when orders have been made. They click the Pick-Up button for the incomplete Mocha and trigger the error message.

# Changes 

The main customer menu page looks exactly like it is on the wireframe. No changes were made there. The only design change that was made to the View Orders page is the addition of colored rows when an order is complete. This helps to draw a user's attention to updates that are made on the page, and the pop of green color used indicates a readiness/completion in addition to the "Complete" text. This design did not include the Make Order page because it was thought that no visual changes would be necessary, but changes were in fact made. It is a very similar design to the original CoffeeMaker design, with the only change being that the user no longer puts in an amount for the money, but rather, an order subtracts an amount from the user's money and the amount of money left is shown to the user. 