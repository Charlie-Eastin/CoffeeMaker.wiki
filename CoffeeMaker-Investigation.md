## Initial Stage: Narrowing It Down

The first step that we took in determining which CoffeeMaker project to move forward with was eliminating those which still had known outstanding bugs. If a team member was outright against using their codebase for this reason, we elected to not even consider theirs. This only left two remaining projects which were then tested. We then started the system tests, and very quickly found one of the projects to be clearer, easier to use, and less prone to slight hiccups than the other. We tentatively decided to move forward with that project, but before deciding this for sure, we needed to more thoroughly test and examine it. The following testing stages will be examining this project to determine whether it will be a good starting point for the team project. 

# Testing Stage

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



### REST API Review



### Backend Review



### User Roles 