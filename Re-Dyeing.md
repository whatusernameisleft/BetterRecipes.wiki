# Re-Dyeing
### 1 Dyed Item + 1 Dye --> 1 Re-Dyed Item

## Recipes
### Glass
![re-dyeing_glass_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Re-Dyeing/re-dyeing_glass.gif)
### Glass Pane
![re-dyeing_glass_pane_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Re-Dyeing/re-dyeing_glass_pane.gif)
### Terracotta
![re-dyeing_terracotta_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Re-Dyeing/re-dyeing_terracotta.gif)
### Wool
![re-dyeing_wool_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Re-Dyeing/re-dyeing_wool.gif)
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
# Dyes
- INK_SAC
- BONE_MEAL
- ROSE_RED
- CACTUS_GREEN
- COCOA_BEANS
- LAPIS_LAZULI
- PURPLE_DYE
- CYAN_DYE
- LIGHT_GRAY_DYE
- GRAY_DYE
- PINK_DYE
- LIME_DYE
- DANDELION_YELLOW
- LIGHT_BLUE_DYE
- MAGENTA_DYE
- ORANGE_DYE

## Configuration in recipes.yml
```yaml
RE_DYEING:
  ENABLE: true
  RESULTS: ["BLACK_", "WHITE_", "RED_",
            "GREEN_", "BROWN_", "BLUE_",
            "PURPLE_", "CYAN_", "LIGHT_GRAY_",
            "GRAY_", "PINK_", "LIME_",
            "YELLOW_", "LIGHT_BLUE_", "MAGENTA_",
            "ORANGE_"]
  AMOUNT: 1
  COLOURS: ["BLACK_", "WHITE_", "RED_",
            "GREEN_", "BROWN_", "BLUE_",
            "PURPLE_", "CYAN_", "LIGHT_GRAY_",
            "GRAY_", "PINK_", "LIME_",
            "YELLOW_", "LIGHT_BLUE_", "MAGENTA_",
            "ORANGE_"]
  DYES: ["INK_SAC", "BONE_MEAL", "ROSE_RED",
         "CACTUS_GREEN", "COCOA_BEANS", "LAPIS_LAZULI",
         "PURPLE_DYE", "CYAN_DYE", "LIGHT_GRAY_DYE",
         "GRAY_DYE", "PINK_DYE", "LIME_DYE",
         "DANDELION_YELLOW", "LIGHT_BLUE_DYE", "MAGENTA_DYE",
         "ORANGE_DYE"]
  MATERIALS:
    GLASS: "STAINED_GLASS"
    GLASS_PANE: "STAINED_GLASS_PANE"
    TERRACOTTA: "TERRACOTTA"
    WOOL: "WOOL"
```
The plugin will generate all combinations for the coloured materials and dyes.