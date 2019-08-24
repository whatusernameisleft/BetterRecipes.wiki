# Dye Clearing
### 1 Dyed Item --> 1 Base Item

## Recipes
### Glass
![dye_clearing_glass_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Dye%20Clearing/dye_clearing_glass.gif)
### Glass Pane
![dye_clearing_glass_pane_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Dye%20Clearing/dye_clearing_glass_pane.gif)
### Terracotta
![dye_clearing_terracotta_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Dye%20Clearing/dye_clearing_terracotta.gif)
## Colours
- BLACK_
- WHITE_
- RED_
- GREEN_
- BROWN_
- BLUE_
- PURPLE_
- CYAN_
- LIGHT_GRAY_
- GRAY_
- PINK_
- LIME_
- YELLOW_
- LIGHT_BLUE_
- MAGENTA_
- ORANGE_

## Configuration in recipes.yml
```yaml
DYE_CLEARING:
  ENABLE: true
  RESULTS: ["GLASS", "GLASS_PANE", "TERRACOTTA"]
  AMOUNT: 1
  COLOURS: ["BLACK_", "WHITE_", "RED_",
            "GREEN_", "BROWN_", "BLUE_",
            "PURPLE_", "CYAN_", "LIGHT_GRAY_",
            "GRAY_", "PINK_", "LIME_",
            "YELLOW_", "LIGHT_BLUE_", "MAGENTA_",
            "ORANGE_"]
  MATERIALS:
    GLASS: "STAINED_GLASS"
    GLASS_PANE: "STAINED_GLASS_PANE"
    TERRACOTTA: "TERRACOTTA"
```