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