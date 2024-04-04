# Task Flows

**Scenario One**: User successfully logs in as a staff member / customer

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|User is able to easily identify that they are supposed to log into the system |Label for the login screen |Label should be clear and should direct the users attention to the username and password fields. Keeping all of the fields of this page in the middle of the screen would be ideal, as it follows the typical design for a login screen |
|User is able to enter a username |Input box for the username |Either a label accompanying the input box or default text saying "Username" or both |
|User is able to enter a password |Input box for the password |Either a label accompanying the input box or default text saying "Password" or both |
|User is able to confirm their username and password |Button to confirm username and password |Button should be grouped in the same area as the username and password |
|User is able to see the menu for staff actions / menu for customer actions after logging in |The button click action needs to be able to change the page to the staff actions menu / customer actions menu on the condition that the username and password are verified for a staff member / customer |N/A |


**Scenario Two**: User unsuccessfully attempts to log in with an invalid username/password

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|User is able to easily identify that they are supposed to log into the system | | |
|User is able to enter a username | | |
|User is able to enter a password | | |
|User is able to confirm their username and password | | |
|User is able to see that their login attempt failed because of an invalid username/password |Label or popup message indicating a failed login because of invalid username/password |The message should be straightforward and grouped near the username/password entry or the button used to submit |


**Scenario Three**: User attempts to log in while already logged in elsewhere 

|User| System | _Considerations for design_ |
|----|--------|----------------------------|
|User is able to easily identify that they are supposed to log into the system | | |
|User is able to enter a username | | |
|User is able to enter a password | | |
|User is able to confirm their username and password | | |
|User is able to see that their login attempt failed because they are already logged in |Label or popup message indicating a failed login because they are already logged in |The message should be straightforward and grouped near the username/password entry or the button used to submit |

# Wireframes

## Login Wireframe and flow 
The buttons and prompts to enter the password must be clear to the user. I choose to implement a typical looking login page for ease of use. There must also be clear error messages in the event of the user login failing, due to multiple reasons.

![Login Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/2/user_roles-frontend-report/CoffeeMaker-Individual/images/WireframeUR1.png)


## Customer Home Page
The customer only maintains one functionality, and that is to make an order from the given recipes. The wireframe shows how the user may access the make order screen. The make order screen is a reworked make coffee page as they carry mostly the same functionality.

![Customer Home Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/2/user_roles-frontend-report/CoffeeMaker-Individual/images/WireframeCustomer.png)


## Staff Home Page 
The staff home page is filled with a lot more options, all of which are already implemented in the base CoffeeMaker project. The staff has the ability to select any of these and make changes to the database. At one point, fulfill order will be added to these options.

![Staff Home Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/2/user_roles-frontend-report/CoffeeMaker-Individual/images/WireframeStaff.png)


# Design Alterations 

When designing our login and index pages we had originally intended to have two different pages for the customer and the staff options, instead we decided to always go to the index page but read the users role and only display those options. We also decided against the use of pop-ups in our login page to indicate errors.

