# List of Test Cases

| ID  | Name                                 | Description                                                                     | Requirement ID |
| :-: | ------------------------------------ | ------------------------------------------------------------------------------- | :------------: |
|  1  | CoffeeMaker                          |                                                                                 |                |
| 1-A | testInitialCoffeeMaker()             | Test recipeBook and inventory of new CoffeeMaker                                |                |
| 1-B | testAddRecipe()                      | Test adding a recipe to CoffeeMaker recipe book                                 |       2        |
| 1-C | testDeleteRecipe()                   | Test deleting a recipe from CoffeeMaker recipe book                             |       3        |
| 1-D | testEditRecipe()                     | Test editing recipe in CoffeeMaker recipe book                                  |       4        |
| 1-E | testAddInventory()                   | Test adding ingredients to CoffeeMaker inventory                                |       5        |
| 1-F | testCheckInventory()                 | Test if checkInventory() return correct string                                  |       6        |
| 1-G | testMakeCoffee()                     | Test purchasing beverage with enough money and ingredients                      |       7        |
| 1-H | testMakeEmptyRecipeCoffee()          | Test purchasing an empty recipe beverage                                        |       7        |
| 1-I | testMakeNotEnoughIngredientsCoffee() | Test purchasing beverage with not enough ingredients in the inventory           |       7        |
| 1-J | testMakeNotEnoughMoneyCoffee()       | Test purchasing beverage with money less than the price of the drink            |       7        |
|     |                                      |                                                                                 |                |
|  2  | RecipeBook                           |                                                                                 |                |
| 2-A | testAddFourthRecipe()                | Test adding the 4th recipe                                                      |       2        |
| 2-B | testAddSameRecipeName()              | Test adding recipe with the existing name                                       |       2        |
| 2-C | testDeleteRecipeStep()               | Test deleting recipe swing steps                                                |       3        |
| 2-D | testDeleteOutOfBoundRecipe()         | Test deleting recipe with number that is out of bounds of the number of recipes |       3        |
| 2-E | testDeleteEmptyRecipe()              | Test deleting an empty recipe                                                   |       3        |
| 2-F | testEditOutOfBoundRecipe()           | Test editing recipe with number that is out of bounds of the number of recipes  |       4        |
| 2-G | testEditEmptyRecipe()                | Test editing an empty recipe                                                    |       4        |
|     |                                      |                                                                                 |                |
|  3  | Recipe                               |                                                                                 |                |
| 3-A | testSetInvalidPriceRecipe()          | Test setting a recipe with invalid price                                        |       4        |
| 3-B | testSetInvalidCoffeeRecipe()         | Test setting a recipe with invalid unit of coffee                               |       4        |
| 3-C | testSetInvalidSugarRecipe()          | Test setting a recipe with invalid unit of sugar                                |       4        |
| 3-D | testSetInvalidMilkRecipe()           | Test setting a recipe with invalid unit of milk                                 |       4        |
| 3-E | testSetInvalidChocolateRecipe()      | Test setting a recipe with invalid unit of chocolate                            |       4        |
|     |                                      |                                                                                 |                |
|  4  | Inventory                            |                                                                                 |                |
| 4-A | testAddInvalidCoffeeInventory()      | Test adding inventory with invalid unit of coffee                               |       5        |
| 4-B | testAddInvalidSugarInventory()       | Test adding inventory with invalid unit of sugar                                |       5        |
| 4-C | testAddInvalidMilkInventory()        | Test adding inventory with invalid unit of milk                                 |       5        |
| 4-D | testAddInvalidChocolateInventory()   | Test adding inventory with invalid unit of chocolate                            |       5        |
| 4-E | testUseIngredients()                 | Test using ingredients from a recipe                                            |       7        |
