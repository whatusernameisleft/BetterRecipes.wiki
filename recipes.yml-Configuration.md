# recipes.yml Configuration
## General
```yaml
ENABLE : enables the recipe, replace with false to disable
RESULT/RESULTS : result item/items*
AMOUNT : result item amount
TOP, MID, BOT : top row of crafting table, middle row of crafting table, bottom row of crafting table
CHARACTERS : left side for the character used in the recipe, right side for the name of the type of materials ***The characters cannot repeat***
MATERIALS : left side for the name of the type of materials, right side for the list of materials for the character
*The material and results are categorised based on their position in the list, for a specific material to be crafted into a specific item they have to be in the same position in the list
*Multiple results are currently only available for preset recipes, multiple results for custom recipes will be added in the future.

Crafting Grid : 
  TOP: "mlm"      3 characters for the 3 columns in the crafting grid
  MID: "mlm"      space for empty slot in crafting grid
  BOT: " m "      ***ONLY use A-Z, a-z, 0-9 for recipe names***
                  ***The recipe grids MUST always be rectangular***     ✓ TOP: "ll"    ✕ TOP: "ll"
CHARACTERS:                                                               MID: "l "       MID: "l"
  m: "METAL"
  l: "LOGS"
```

## Custom Recipes
When creating a child object, make sure there are no spaces at the end, after the colon, `:`, or else the file won't load
### Creating Shaped Non-Mirrored Recipes
```yaml
-All 3 rows and columns must be present
-Different material category has its own list of materials
-Example:
  LOGS: ["ACACIA_LOG", "BIRCH_LOG"]
  METAL: ["IRON_INGOT"]
```
### Creating Shaped Mirrored Recipes
```yaml
-If the recipe only uses 1 row, use TOP
-If the recipe only uses 2 rows , use TOP and MID
-If the recipe only uses 2 columns, leave out the third column
-If the recipe only uses 1 column, leave out the second and third columns
Examples: 
  -TOP: ["lll"]

  -TOP: ["l l"]
   MID: [" l "]

  -TOP: ["ll"]
   MID: ["ll"]
   BOT: ["ll"]

  -TOP: ["l"]
   MID: ["l"]
```
### Creating Shapeless Recipes
```yaml
-Does not need a recipe
-Materials have a list of lists
 Example:
   FISH: [["COD", 1], ["SALMON", 1]]
   DYE:  [["ORANGE_DYE", 1]]
-For each list for example, ["COD", 1], the first value is the material's name, the second value is the amount of the material in the recipe
-Materials under the same category can have different amount
 Example:
   FISH: [["COD", 1], ["SALMON", 2]]
   DYE: [["ORANGE_DYE", 1]]
```