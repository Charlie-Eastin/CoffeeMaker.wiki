# Static Design

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/160a3d04a2872b57d727a659f33f62a804242d84/CoffeeMaker-Individual/images/UserRolesStatic.png)

For our static design, we added a roles package that includes the customer and staff roles. These roles have some things in common, inherited from User like name and password, but also have differences. Namely, the customer has a set amount of money (which may or may not be used), and staff have a set of orders. Orders is a static list of orders shared between all staff members, stored in the database. This should allow synchronous updates via two or more staff members, while also not having to pass around and object.

We added a corresponding APIController class for handling users in the repository, which we also added, as well as the corresponding UserService class. User information will need to be retrieved using this class' methods. 

Additionally, in the CoffeeMaker package, two classes were added for use with Spring Security. They will handle the configuration of valid users as well as which pages need security protection.

# Dynamic Design

![](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/blob/160a3d04a2872b57d727a659f33f62a804242d84/CoffeeMaker-Individual/images/UserRolesSequence.png)



