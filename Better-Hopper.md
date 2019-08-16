# Better Hopper
### 5 Iron Ingots + 2 Logs --> 1 Hopper

## Recipes
![better_hopper_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Hopper/better_hopper.gif)

## Logs
- ACACIA_LOG
- BIRCH_LOG
- DARK_OAK_LOG
- JUNGLE_LOG
- OAK_LOG
- SPRUCE_LOG

## Configuration in recipes.yml
```yaml
BETTER_HOPPER:
    ENABLE: true
    RECIPE:
      RESULT: "HOPPER"
      AMOUNT: 1
      TOP: "ili"
      MID: "ili"
      BOT: " i "
      CHARACTERS:
        i: "IRON"
        l: "LOGS"
    MATERIALS:
      IRON: ["IRON_INGOT"]
      LOGS: ["ACACIA_LOG", "BIRCH_LOG", "DARK_OAK_LOG",
             "JUNGLE_LOG", "OAK_LOG", "SPRUCE_LOG"]
```