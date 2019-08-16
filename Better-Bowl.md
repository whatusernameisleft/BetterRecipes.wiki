# Better Bowl
### 3 Logs --> 16 Bowls

## Recipes
![better_bowl_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Bowl/better_bowl.gif)

## Logs
- ACACIA_LOG
- BIRCH_LOG
- DARK_OAK_LOG
- JUNGLE_LOG
- OAK_LOG
- SPRUCE_LOG

## Configuration in recipes.yml
```yaml
BETTER_BOWL:
    ENABLE: true
    RECIPE:
      RESULT: "BOWL"
      AMOUNT: 16
      TOP: "l l"
      MID: " l "
      CHARACTERS:
        l: "LOGS"
    MATERIALS:
      LOGS: ["ACACIA_LOG", "BIRCH_LOG", "DARK_OAK_LOG",
             "JUNGLE_LOG", "OAK_LOG", "SPRUCE_LOG"]
```