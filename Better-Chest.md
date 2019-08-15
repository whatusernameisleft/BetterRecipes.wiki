# Better Chest
## 8 Logs --> 4 Chests
### Recipes
![better_chest_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Chest/better_chest.gif)

### Logs
- ACACIA_LOG
- BIRCH_LOG
- DARK_OAK_LOG
- JUNGLE_LOG
- OAK_LOG
- SPRUCE_LOG

### Configuration in recipes.yml
```yaml
BETTER_CHEST:
    ENABLE: true
    RECIPE:
      RESULT: "CHEST"
      AMOUNT: 4
      TOP: "lll"
      MID: "l l"
      BOT: "lll"
      CHARACTERS:
        l: "LOGS"
    MATERIALS:
      LOGS: ["ACACIA_LOG", "BIRCH_LOG", "DARK_OAK_LOG",
             "JUNGLE_LOG", "OAK_LOG", "SPRUCE_LOG"]
```