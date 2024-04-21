# Static Design

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/160a3d04a2872b57d727a659f33f62a804242d84/CoffeeMaker-Individual/images/UserRolesStatic.png)
Created by Jeremiah and Charlie

For our static design, we added a roles package that includes the customer and staff roles. These roles have some things in common, inherited from User like name and password, but also have differences. Namely, the customer has a set amount of money (which may or may not be used), and staff have a set of orders. Orders is a static list of orders shared between all staff members, stored in the database. This should allow synchronous updates via two or more staff members, while also not having to pass around and object.

We added a corresponding APIController class for handling users in the repository, which we also added, as well as the corresponding UserService class. User information will need to be retrieved using this class' methods. 

Additionally, in the CoffeeMaker package, two classes were added for use with Spring Security. They will handle the configuration of valid users as well as which pages need security protection.

Also, note that the User class contains a field "Type". This will be a variable representing the type or role of the user, so that they can be differentiated between each other on the frontend.

## Design Changes
We ended up deviating from this original design quite a bit. We didn't end up using a String stored password, or having the list of orders be in the Staff class. Instead of we had the list of orders in the Customer class. Additionally, we changes the User Service to just be a Customer Service since we didn't need a staff Service. 

# Dynamic Design

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/160a3d04a2872b57d727a659f33f62a804242d84/CoffeeMaker-Individual/images/UserRolesSequence.png)
Created by Jeremiah

This sequence shows the route that the program should take when logging in a user. Much of this implementation will happen through the frontend, so the backend is mostly used for authenticating and retrieving necessary information. At the beginning, the "authenticate" method is called. This is a vague term. Essentially this is where Spring will use our configuration to confirm that the username and password is valid. Afterwards, the username will be available to the frontend via a global variable. In other words, the authentication returns a name if valid. 

Then, using that name, the GET endpoint for users will be used. The repository will be scanned for the user using the UserService, and the User object will be retrieved for the corresponding name. Names must be unique. The user is already logged in at this point, so password is not matched. 

At this point, it should be impossible for the username to not be found, since it has already been authenticated. But in the event it is not, it will still return a ResponseEntity, but with a null value and an error code. 

In the event that the user is already logged in, Spring Security _should_ not allow them to log in, at least not from the same computer. This has not been confirmed. If not, we may need to alter the design in the future.

## Design Changes
The only design change is that the frontend also checks the role using another endpoint we created. 


# Endpoints:

**GET**

Name of Function: getUser()

Relative URL: /api/v1/users/{username}

Description: REST API method to gain access to a specific (already authenticated) user.

JSON Data for a customer user:
```
[
     {
         "name": "customer"
         "password": "secretWord"
         "type": "Customer"
         "money": 10
     {
]
```
JSON Data for a staff user with no orders:
```
[
     {
         "name": "staffMember"
         "password": "secretWord"
         "type": "Staff"
         "orders": {}
     {
]
```

Return a status of 200/OK if the user exists (and has been authenticated). Return a status of 404 if user is not found.

## Design Changes
The only endpoint design change was that we added two new endpoints, api/v1/username and api/v1/role. These API endpoints have no JSON data besides the return value, which is a string that says "CUSTOMER", "STAFF", or the username of the logged-in user.



