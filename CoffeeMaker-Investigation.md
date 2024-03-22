## Initial Stage: Narrowing It Down

The first step that we took in determining which CoffeeMaker project to move forward with was eliminating those which still had known outstanding bugs. If a team member was outright against using their codebase for this reason, we elected to not even consider theirs. This only left two remaining projects which were then tested. We then started the system tests, and very quickly found one of the projects to be clearer, easier to use, and less prone to slight hiccups than the other. We tentatively decided to move forward with that project, but before deciding this for sure, we needed to more thoroughly test and examine it. The following testing stages will be examining this project to determine whether it will be a good starting point for the team project. 

# Testing & Review Stage

### System Tests & Current Functionality 

Use Case 1: Not all menu options are there, as "Add Ingredient" has been consolidated into "Update Inventory", however for the purposes of overall requirements, this still works 

Use Case 2: Fields for name, price, and ingredients can be entered. Once an ingredient has been added, it can be removed. The submit button cannot be pressed until there is a valid name, price, and at least one valid ingredient. Ingredients can be added ad nauseam. An error is given if you try to add more than 3 recipes. An error is given if you try to add a recipe with a name that already exists. The interface is clean and easy to use. 

One issue is that the user can enter 0 for price and ingredient amount. This is a simple fix. Another potential issue is that the ingredient fields for the recipes are entered by the user and do not have to first be contained in the inventory. This opens up the possibility of user error, and has potential to lead to complications when testing. 

Use Case 3: Delete functionality works without complication. [Cannot Delete] alternative flow works as expected. 

Use Case 4: Users can select a recipe to edit, the price and ingredients in the recipe are shown when the recipe is selected. Price and associated ingredients are updated when user submits them. Error checking is done via unclickable submit button. 

Same issue with 0 minimum as with Add Recipe. Again, this is an easy fix. 

Use Case 5 & 7: When the Update Inventory option is selected, the contents of the inventory are shown. The user can update the amount of each ingredient by entering an amount (updates to amount - does not add amount to the inventory). When amounts are added, negative amounts are detected and if the user tries to submit an ingredient with a negative amount, it will not update and an error message will appear. On this same page, ingredients can be easily added and amounts can be set. The ingredients and amounts will automatically be updated in the inventory display. Duplicate ingredients are detected. 

One drawback in terms of sticking to the requirements is the deviation from adding an amount to each ingredient in the inventory. In a real world scenario this could become a hassle, as you would have to calculate the total amount of inventory by hand and enter it rather than just adding an amount that was ordered. Another contradiction with the requirements is the ability to have 0 amount of an ingredient, but this is an easy fix. 

Use Case 6: The order beverage functionality works as given. However, one interesting case does not behave as expected: If you have a recipe with 0 for the price, the order will fail, but if you have a recipe with an amount 0 for an ingredient, the order will go through. Fixing the minimum price will solve this. 



### Frontend Review

With the issues listed above, it would be wise to refactor anywhere in the frontend code where a min field for an input is set to 0. In terms of using this code for the newer implementation, it's hard to say exactly which elements might get used without a design to go off of. But just from looking at the requirements here are some observations: 
- The ability for the user to input text, having it be saved, and sending it to a database will be crucial for the user authentication requirement
- The ability to move between webpages via some user action
- The ability to load in objects from a database, list them out, and have the user select one for some purpose. This functionality is demonstrated via the radiobutton selection for editing a recipe. This will be important for the View and Fulfill Beverage Orders requirement, as well as the Customer Order Pickup functionality

### REST API Review

The existing functionality shouldn't need any refactorization to fit the new requirements. There isn't much overlap between what currently happens and what will need to happen. Of course, additions will need to be made to the MappingController class and more API Controllers might need to be made, but that's a given. In terms of using the current implementations for the new requirements, here are some observations: 
- The ability to post objects will be important for establishing new users and their roles
- Depending on the design, it might be important to be able to update the recipes that are associated with a particular user's orders. Re-using some of the code used for updating ingredients associated with a recipe could work. 
- The ability to retrieve lists of objects will be important for the View and Fulfill Beverage Orders requirement

### Backend Review

Again, very little will have to be refactored in the backend in order to meet the main requirements of the upcoming iterations. The classes as they are serve to meet the current requirements, and should be enough to build off of. In terms of using the current implementations for the new requirements, here are some observations: 
- One possibility for the design is having a Customer class with one-to-many Order objects associated with it - each order object containing a recipe (and possibly other information). Each order might also keep track of the customer that is associated with it. This type of relationship is similar to the relationship of Recipes with Ingredients. Using the current Recipe and Ingredient models as a basis for the Customer and Order models might be ideal. 

### User Roles 

Here are the main index pages that will be associated with each type of user: 

Staff: 
- Index-Staff 
- Update Inventory
- Update Recipe
- Edit Recipe
- Delete Recipe
- Make Coffee (Tentative, may remove)
- Fulfill Order (Tentative, depends on design)
- Sign Up Staff Member (Tentative, REALLY depends on design)

Customer:
- Index-Customer
- Order Beverage (Tentative)
- Sign Up (Tentative, would be accessed before login and depends on design)

### Misc Notes

- Some work will need to be done on documentation to get it up to agreed upon standards