# Overarching Requirements for the ZeroWaste Project
* The Software must function as an inventory tracking system that alerts its users when items they have inventories that they will soon turn to waste
* The Software must create a platform in which restaurants have the opportunity to donate the excess & make it easy
* The Software must have an algorithm for expiration & product usage tracking
* The Software must be able to use the data it is collecting and present the user with analytics on that data to help them not only with business decisions but ethical ones as well

## Specific Requirements for ZeroWaste Development
### Backend:
* Software must be able to log into different accounts.
* Software must be able to display user information based on what account is currently logged in
* Restaurant databases must have recipes (all ingredients required to make the item) and number of ingredients stored.
* Restaurant databases must be able to automatically remove the number of ingredients used to make a recipe item.
* Software must be able to notify Restaurant users when items are near depletion or near expiry.
* Software must be able to give benefactory the ability to claim surplus items from any restaurant. 
* Software must accurately track which benefactory claimed items from any given restaurant. 
* Our database solution must be persistent, so there are no data loss issues.
* Software shall be able to countdown for all ingredients currently not used. (shelf-life)
* Software shall track food items/surplus expired or not donated.
* Software must be able to allow users to update, edit recipes, items, and their numbers.
* The backend must be able to keep track of how many times a user has donated to specific shelters 
* Software shall be able to estimate the value of the food donated . (fuck the IRS)
* Software shall be able to reveal which recipes are leading to the most waste.
* Software shall be able to estimate how many people helped based on food donated. 


### Frontend
* Front page must be able to display a live inventory of what the account holder has in their library 
* Front page must display the 10 items that are going to expire the soonest
* * This element must show 4-5 on the screen at a time 
* User must be able to search their inventory for an item
* User must be able to add an item to their inventory
* When adding a item to inventory the user must be able to make the choice of whether or not they add an expiration date or not. (This will trigger backend functionality) 
* When user is first brought to the website they should be brought to the login page and given the option to login or create account 
* On the items that will expire soon the user should be able to click a donate button that will bring them to the donation page
* On the donation page the user should be able to see a list of the food to expire soon (w/ an option to select other food from inventory 
* On the donation page the user should be able to see the list of shelters nearby within a determined radius 
* On the donation page the user should be able to which foods are already claimed amongst the expired list,
* On the donation page - under each shelter , the user should be able to see how many times they have donated to that shelter 
* When a user selects a shelter to donate, the application should send an email to that organization about the opportunity - this is for if food is left unclaimed by the shelter side of the application to be developed in the future 
* On the donation page, the user should be able to see what shelters have claimed expiring food & when they will pick it up 
* On the donation page the user should be able to see a map 
* On the recipe page the user should be able to see a list of existing recipes they have entered
* With each recipe the user should be able to add the estimated price they sell the dish for 
* Next to each recipe the user should have the option to edit or delete the recipe
* Under each recipe the page should display how many of that recipe the user makes each day. 
* When the edit button is clicked, the user should be able to change both the recipe and the amount made per day. 
* The user should be able to add new recipes 
* When the user clicks to add a new recipe, they should be presented with the add new recipe page that allows them to add ingredients
* When adding a new ingredient to a recipe, the user should be able to specify what the ingredient is, how much of each ingredient is used in ONE completion of the recipe. 
* The user should be able to edit the recipe while adding it
* When the user clicks save, that recipe should be saved to the users account
* On the analytics page the user should be able to see How much food has been wasted (day, week, year, all time)
* On the analytics page the user should be able to see How much food has been donated (day, week, year, all time)
* On the analytics page the user should be able to see Estimated value of food donated (for tax purposes LOL) 
* On the analytics page the user should be able to see Trends on waste throughout the year to see peak seasons of waste
* On the analytics page the user should be able to see which foods they waste the most of
* On the analytics page the user should be able to able to select a food, see how much you typically order, versus how much you typically use 
* On the analytics page the user should be able to see How many people helped based on food donated. 
* On the analytics page the user should be able to see which recipes are leading to the most waste


## 5 Milestones
* Getting the inventory feature working (front & Backend features) *Home Page & Login
   * Add items, 
   * Displaying items added on the screen  
   * Login System → User accounts  
* Recipe Page & Features
   * Adding recipes
   * Recipe daily calculation 
   * Low inventory alerts 
   * Expiration Date Functionality 
   * Displaying what is going to expire first, 
   * Notifications of waste 
* Donate Page & features (also on home page) 
  * Send emails to places with what food has been selected with the predetermined email
* Analytics Page 
   * Use all of the data we are collecting and put the analysis of it in a digestible format for the user 
