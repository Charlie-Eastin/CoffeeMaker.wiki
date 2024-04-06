## Introduction:
CoffeeMaker is being extended to include customer and staff roles. The customer will be able to order coffee available in the coffeemaker (the recipe exists and there are enough ingredients) and then see their order when the order is ready; The order functionality will be updated to indicate order status to facilitate this customer use. Staff will be the ones stocking and using the inventory for recipes to supply (and notify when ready) items to customers.

## Glossary: 
Users must authenticate into the system to access their functionality.

Customer: can order a beverage. 
Staff: Staff can create recipes, ingredients, and maintain inventory. 

## Functional Requirements: 
(Model your functional requirements as user stories (each enhancement should map to one or more user stories). Each user story should adhere to the correct template (as a… I want to …. so I can….) and include at least one acceptance test in the correct format (given… when…. then…). There must also be user stories for non-functional requirements, including logging)

User Story: as a user I want to log into coffee maker staff by authenticating so I can access the system

- Acceptance Test: given a user provides correct authentication then an they will be logged into coffeemaker

User Story: as a customer I want to place a beverage order so I can get the coffee maker to display an order for staff to make

- Acceptance Test: given a customer tries to place a beverage order when coffeemaker is running then an order will be input into the system

User Story: as a customer I want to see when my order is ready so I can know when to pick up the coffee

- Acceptance Test: given a customer placed an order when that order is read then the customer display will update to represent their ready order

User Story: as a staff member I want to see the list of customer orders so I can select an order to fulfill

- Acceptance Test: given some customers have created a list of orders to be made and a staff member is logged in, then the list of customer orders is listed in the staff view and it is possible for the staff member to select an order, marking it as fulfilled

User Story: as a staff member I want to create recipes in coffeemaker so I can receive customer orders of recipes in coffeemaker

- Acceptance Test: given that a staff member has logged in and selected the 'create recipe' option, there is a display for creating recipes

User Story: as a staff member I want to create ingredients in coffeemaker in order to store information for the inventory

- Acceptance Test: given that a staff member has logged in and selected the 'edit inventory' option, there is a display for adding ingredients to the inventory

User Story: as a staff member I want to maintain the inventory in order to update ingredient amounts in storage in order to have enough resources to make beverages

- Acceptance Test: given that a staff member has logged in and selected the 'edit inventory' option, there is a display for updating the ingredient amounts in the inventory

## Non-Functional Requirements: 
(Any requirements that are not related to system functionality, like performance)

All front end pages respond within one second of input

Each class has 70% statement coverage

Each user type (Staff and Customer) has near identical system performance.

## Constraints: 
(Constraints on development from the customer)

Front end written in Agular/JS

Back end written in Java

Database uses SQL

Security features must be implemented using Spring Security 


# Use Cases

## Use Case #1: Login Menu

### Preconditions 
- User has started the program
- Optional: Username and Password information for a user 
### Main Flow
- A user enters a username and password 
- A user submits username and password and is logged into the system 
### Subflows
- [Customer Login] The username and password match an existing customer and the user is brought to the customer index page 
- [Staff Login] The username and password match an existing staff member and the user is brought to the staff index page
### Alternative Flows
- [Invalid Fields] If the username does not match an existing username or a password does not match for an existing username, the user is not logged into the system and an error message is displayed. 
- [Already Logged In] If the user is already logged in with another browser, the user is not logged into the system and an error message is displayed 

## Use Case #2: User Options

### Preconditions 
[UC1] User has successfully logged in as a customer
### Main Flow
- Main menu for Users displays
- User views a recipe list of available recipes 
### Subflows
- [Customer Login] The username and password match an existing customer and the user is brought to the customer index page 
- [Staff Login] The username and password match an existing staff member and the user is brought to the staff index page
### Alternative Flows
- [Invalid Fields] If the username does not match an existing username or a password does not match for an existing username, the user is not logged into the system and an error message is displayed. 
- [Already Logged In] If the user is already logged in 

## Use Case #3: View and Fulfill Beverage Orders

### Preconditions
- A user has started the program
- A user logs in as a staff member and can view the main staff menu
- One or more separate users logged in as customers have successfully created beverage orders using the ordering functionality
### Main Flow
1. A user clicks on the “View Beverage Orders” 
2. A view is brought up containing a list of orders that customers have made. Each order has: 
- The username/name of the customer 
- The recipe associated with the order
3. A user clicks a “Complete” button associated with an order and the order is cleared off the screen
4. User returns to the staff home screen
### Subflows
- [No Orders] If no orders have been made, no orders will show up on the View Beverage Orders page
### Alternative Flows
- [Completed Order] If a user tries to fulfill an order that has already been completed by another staff member, an error message is displayed 

## Use Case #4: Customer Order Pickup

### Preconditions 
- A user has started the program
- A user logs in as a customer and can view the main customer menu
- Customer uses the ordering functionality to create a new order and returns to the main menu
- Staff member has completed the order using the View and Fulfill Beverage Orders functionality 
### Main Flow
1. User clicks on “View Orders” 
2. A view is brought up containing any orders that have been made. The orders have (at least) the following elements: 
- The beverage associated with the order 
- The status of the order (whether or not it is completed)
3. User clicks on the “Pick-Up” button associated with an order with the “Completed” status
4. The completed order disappears from the view
5. The user returns to the customer home screen
### Subflows
- [No Orders] If no orders have been made, no orders will show up in the View Orders menu
### Alternative Flows
- [Incomplete] If an order does not have “Completed” status and the user attempts to pick it up, the order will not be cleared and an error message will be displayed 
- [Picked-Up] If an order has already been picked up by the same user signed into another tab and the user attempts to click the Pick-Up button again, an error message will be displayed


