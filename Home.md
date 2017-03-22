Meeting 1:(All meetings from this point on will be put on Quip)(link will be made)

Program: Food ordering 
Core: Decides meals(from a random selection) for a period of time. Therefore gets what food is needed for the week.
Pros:
* Expandable: Very expandable.
* Different from other ideas

IDE: 
* Xamarin

Platform: 
* C# (logic behaviour)
* XAML (UI)

Operating Systems:
* Windows
* iOS
* Android

Other Software: 
* Quip
* XAML: Interpreted in Xamarin used for UI. 

Team Composition
***
**Product Owner/StakeHolder**
  Jay Kas
**TeamLead(Varies)**
   Jed Sharman

**Team Members(These just can vary to each week)**
1. Mitch Williamson
2. Luke Gavin

Decisions:
* Daily Meeting
  * Daily update on Slack
**Questions**
1. How will we store our data.(On a server, locally etc...)

**To Dos**
* Make a timetable of availabilities(for meet ups and documentation) - Jed
* Research competitors, menus and these types of food programs. What are the pros/cons of this program - Jay
* Find out what audience is best to target for this program - Jay (Should make UML diagrams)
* Code the basic functionality of program
  1. Recipe, Menu, App: Jed 
  2. Save Formatting: Mitch
  3. ListIngredients & Ingredients: Luke Deadline: Friday (Should make UML diagrams)
*Make Quip Folder for everyone to add their documentation - Luke(Added after meeting finished)


**Classes**

App: static class
***

IHasIngredient: Interface that allows a class to have an ingredient class

Ingredients: An class that gives details of each type of ingredient(description, name, average mass, average calrories/gram)


ListIngredients:
Merge() -> Add two lists together

Recipe: 
List Ingredient ListofIngredients;
AddIngredient();

Menu:
CompileIngredients(): Creates a list of all ingredients in all recipes made in Menu
AddRecipe()


Instructions: DO not need to be an object. Just make them as strings. Allw the user to edit the string and number of ingredients needed for that instruction









