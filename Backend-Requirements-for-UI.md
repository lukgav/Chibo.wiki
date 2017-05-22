These are the methods/requirements that the UI needs:
* Get Menu(s) (returns List\<Menu\> or Menu)
  - Backend: Menu is a public class so once it is created you can get it.
* Get Days in Menu (List\<Day\> or List\<Day\> attribute of Menu)
    * Each day has to have some form of Label attribute (Day Name / Date?)
 - Backend: This has been implemented. Label of day
* Get Day (returns Day)
    * Has list of recipes 
* Create Day (ideal situation would be:)
    ```c#
    Day example = new Day() { Name = ..., Recipes = ...};
    example.Save(); // save method will handle all DB related stuff
    ```` 
- Backend: Day can be created with multiple constructors. The day can be identified by a string name or and int ID.
The Save() method still needs to be filled with the Database stuff
*Randomize Recipes (returns list of random recipes)
- Backend: This has been implemented. 
* Create Recipe
    ```c#
    Recipe example = new Recipe() { Name = ..., Ingredients = ..., ...};
    example.Save(); // save method will handle all DB related stuff
    ````
- Backend: Day can be created with multiple constructors. The day can be identified by a string name or and int ID.
The Save() method still needs to be filled with the Database stuff