## Initial Stage: Narrowing It Down

The first step that we took in determining which CoffeeMaker project to move forward with was eliminating those which still had known outstanding bugs. If a team member was outright against using their codebase for this reason, we elected to not even consider theirs. This only left two remaining projects which were then tested. We then started the system tests, and very quickly found one of the projects to be clearer, easier to use, and less prone to slight hiccups than the other. We tentatively decided to move forward with that project, but before deciding this for sure, we needed to more thoroughly test and examine it. The following testing stages will be examining this project to determine whether it will be a good starting point for the team project. 

# Testing Stage

### System Tests & Current Functionality 

Use Case 1: Not all menu options are there, as "Add Ingredient" has been consolidated into "Update Inventory", however for the purposes of overall requirements, this still works 

Use Case 2: Fields for name, price, and ingredients can be entered. 

One issue is that the user can enter 0 for price and ingredient amount. This is a simple fix. Another potential issue is that the ingredient fields 

Use Case 3: 

Use Case 4: 

Use Case 5 & 7: When the Update Inventory option is selected, the contents of the inventory are shown. The user can update the amount of each ingredient by entering an amount (updates to amount - does not add amount to the inventory). When amounts are added, negative amounts are detected and if the user tries to submit an ingredient with a negative amount, it will not update and an error message will appear. On this same page, ingredients can be easily added and amounts can be set. The ingredients and amounts will automatically be updated in the inventory display. Duplicate ingredients are detected. 

One drawback in terms of sticking to the requirements is the deviation from adding an amount to each ingredient in the inventory. In a real world scenario this could become a hassle, as you would have to calculate the total amount of inventory by hand and enter it rather than just adding an amount that was ordered. Another contradiction with the requirements is the ability to have 0 amount of an ingredient, but this is an easy fix. 

Use Case 6: 


### Frontend Review



### REST API Review



### Backend Review



### User Roles 