These are the methods/requirements that the UI needs:
* Get Menu(s) (returns List\<Menu\> or Menu)
* Get Days in Menu (List\<Day\> or List\<Day\> attribute of Menu)
    * Each day has to have some form of Label attribute (Day Name / Date?)
* Get Day (returns Day)
    * Has list of recipes 
* Create Day (ideal situation would be:)
    ```c#
    Day example = new Day() { Name = ..., Recipes = ...};
    example.Save(); // save method will handle all DB related stuff
    ````
* Randomize Recipes (returns list of random recipes)
* Create Recipe
    ```c#
    Recipe example = new Recipe() { Name = ..., Ingredients = ..., ...};
    example.Save(); // save method will handle all DB related stuff
    ````