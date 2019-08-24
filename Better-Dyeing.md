# Better Dyeing
### 1 Base Item + 1 Dye --> 1 Dyed Item

## Recipes
### Glass
![better_dyeing_glass_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Dyeing/better_dyeing_glass.gif)
### Glass Pane
![better_dyeing_glass_pane_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Dyeing/better_dyeing_glass_pane.gif)
### Terracotta
![better_dyeing_terracotta_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Dyeing/better_dyeing_terracotta.gif)
## Dyes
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
BETTER_DYEING:
  ENABLE: true
  RESULTS: ["BLACK_", "WHITE_", "RED_",
            "GREEN_", "BROWN_", "BLUE_",
            "PURPLE_", "CYAN_", "LIGHT_GRAY_",
            "GRAY_", "PINK_", "LIME_",
            "YELLOW_", "LIGHT_BLUE_", "MAGENTA_",
            "ORANGE_"]
  AMOUNT: 1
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
```
The dyes and the results are paired based on their position in their lists. In this case, `INK_SAC` has the same position in the list as `BLACK_`, so the material that is crafted with `INK_SAC` will be the black colour of that material.