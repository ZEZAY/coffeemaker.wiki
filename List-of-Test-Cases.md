| ID  | Name                                 | Description                                                                     | Requirement ID |
| :-: | ------------------------------------ | ------------------------------------------------------------------------------- | :------------: |
| A1  | testInitialCoffeeMaker()             | Test recipeBook and inventory of new CoffeeMaker                                |                |
| A2  | testAddRecipe()                      | Test adding a recipe to CoffeeMaker recipe book                                 |       2        |
| A3  | testDeleteRecipe()                   | Test deleting a recipe from CoffeeMaker recipe book                             |       3        |
| A4  | testEditRecipe()                     | Test editing recipe in CoffeeMaker recipe book                                  |       4        |
| A5  | testAddInventory()                   | Test adding ingredients to CoffeeMaker inventory                                |       5        |
| A6  | testCheckInventory()                 | Test if checkInventory() return correct string                                  |       6        |
| A7  | testMakeCoffee()                     | Test purchasing beverage with enough money and ingredients                      |       7        |
| A8  | testMakeEmptyRecipeCoffee()          | Test purchasing an empty recipe beverage                                        |       7        |
| A9  | testMakeNotEnoughIngredientsCoffee() | Test purchasing beverage with not enough ingredients in the inventory           |       7        |
| A10 | testMakeNotEnoughMoneyCoffee()       | Test purchasing beverage with money less than the price of the drink            |       7        |
| B1  | testAddFourthRecipe()                | Test adding the 4th recipe                                                      |       2        |
| B2  | testAddSameRecipeName()              | Test adding recipe with the existing name                                       |       2        |
| B3  | testDeleteRecipeStep()               | Test deleting recipe swing steps                                                |       3        |
| B4  | testDeleteOutOfBoundRecipe()         | Test deleting recipe with number that is out of bounds of the number of recipes |       3        |
| B5  | testDeleteEmptyRecipe()              | Test deleting an empty recipe                                                   |       3        |
| B6  | testEditOutOfBoundRecipe()           | Test editing recipe with number that is out of bounds of the number of recipes  |       4        |
| B7  | testEditEmptyRecipe()                | Test editing an empty recipe                                                    |       4        |
| C1  | testSetInvalidPriceRecipe()          | Test setting a recipe with invalid price                                        |       4        |
| C2  | testSetInvalidCoffeeRecipe()         | Test setting a recipe with invalid unit of coffee                               |       4        |
| C3  | testSetInvalidSugarRecipe()          | Test setting a recipe with invalid unit of sugar                                |       4        |
| C4  | testSetInvalidMilkRecipe()           | Test setting a recipe with invalid unit of milk                                 |       4        |
| C5  | testSetInvalidChocolateRecipe()      | Test setting a recipe with invalid unit of chocolate                            |       4        |
| D1  | testAddInvalidCoffeeInventory()      | Test adding inventory with invalid unit of coffee                               |       5        |
| D2  | testAddInvalidSugarInventory()       | Test adding inventory with invalid unit of sugar                                |       5        |
| D3  | testAddInvalidMilkInventory()        | Test adding inventory with invalid unit of milk                                 |       5        |
| D4  | testAddInvalidChocolateInventory()   | Test adding inventory with invalid unit of chocolate                            |       5        |
| D5  | testUseIngredients()                 | Test using ingredients from a recipe                                            |       7        |
| D6  | testCheckEnoughIngredients()         | Test setting inventory's ingredients                                            |       7        |

Test Case IDs are related to where they should be.

- A -> CoffeeMakerTest
- B -> RecipeBookTest
- C -> RecipeTest
- D -> InventoryTest
