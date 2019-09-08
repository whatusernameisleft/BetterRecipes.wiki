# Better Dyeing
### 1 Base Item + 1 Dye --> 1 Dyed Item

## Recipes
### Glass
![better_dyeing_glass_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Dyeing/better_dyeing_glass.gif)
### Glass Pane
![better_dyeing_glass_pane_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Dyeing/better_dyeing_glass_pane.gif)
### Terracotta
![better_dyeing_terracotta_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Dyeing/better_dyeing_terracotta.gif)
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
BETTER_DYEING_GLASS:
    ENABLE: true
    RESULTS: ["BLACK_STAINED_GLASS", "WHITE_STAINED_GLASS", "RED_STAINED_GLASS",
              "GREEN_STAINED_GLASS", "BROWN_STAINED_GLASS", "BLUE_STAINED_GLASS",
              "PURPLE_STAINED_GLASS", "CYAN_STAINED_GLASS", "LIGHT_GRAY_STAINED_GLASS",
              "GRAY_STAINED_GLASS", "PINK_STAINED_GLASS", "LIME_STAINED_GLASS",
              "YELLOW_STAINED_GLASS", "LIGHT_BLUE_STAINED_GLASS", "MAGENTA_STAINED_GLASS",
              "ORANGE_STAINED_GLASS"]
    AMOUNT: 1
    MATERIALS:
      GLASS: [["GLASS", 1]]
      ABSOLUTE_DYES: [["INK_SAC", 1], ["BONE_MEAL", 1], ["ROSE_RED", 1],
                      ["CACTUS_GREEN", 1], ["COCOA_BEANS", 1], ["LAPIS_LAZULI", 1],
                      ["PURPLE_DYE", 1], ["CYAN_DYE", 1], ["LIGHT_GRAY_DYE", 1],
                      ["GRAY_DYE", 1], ["PINK_DYE", 1], ["LIME_DYE", 1],
                      ["DANDELION_YELLOW", 1], ["LIGHT_BLUE_DYE", 1], ["MAGENTA_DYE", 1],
                      ["ORANGE_DYE", 1]]

BETTER_DYEING_GLASS_PANE:
    ENABLE: true
    RESULTS: ["BLACK_STAINED_GLASS_PANE", "WHITE_STAINED_GLASS_PANE", "RED_STAINED_GLASS_PANE",
              "GREEN_STAINED_GLASS_PANE", "BROWN_STAINED_GLASS_PANE", "BLUE_STAINED_GLASS_PANE",
              "PURPLE_STAINED_GLASS_PANE", "CYAN_STAINED_GLASS_PANE", "LIGHT_GRAY_STAINED_GLASS_PANE",
              "GRAY_STAINED_GLASS_PANE", "PINK_STAINED_GLASS_PANE", "LIME_STAINED_GLASS_PANE",
              "YELLOW_STAINED_GLASS_PANE", "LIGHT_BLUE_STAINED_GLASS_PANE", "MAGENTA_STAINED_GLASS_PANE",
              "ORANGE_STAINED_GLASS_PANE"]
    AMOUNT: 1
    MATERIALS:
      GLASS_PANE: [["GLASS_PANE", 1]]
      ABSOLUTE_DYES: [["INK_SAC", 1], ["BONE_MEAL", 1], ["ROSE_RED", 1],
                      ["CACTUS_GREEN", 1], ["COCOA_BEANS", 1], ["LAPIS_LAZULI", 1],
                      ["PURPLE_DYE", 1], ["CYAN_DYE", 1], ["LIGHT_GRAY_DYE", 1],
                      ["GRAY_DYE", 1], ["PINK_DYE", 1], ["LIME_DYE", 1],
                      ["DANDELION_YELLOW", 1], ["LIGHT_BLUE_DYE", 1], ["MAGENTA_DYE", 1],
                      ["ORANGE_DYE", 1]]

BETTER_DYEING_TERRACOTTA:
    ENABLE: true
    RESULTS: ["BLACK_TERRACOTTA", "WHITE_TERRACOTTA", "RED_TERRACOTTA",
              "GREEN_TERRACOTTA", "BROWN_TERRACOTTA", "BLUE_TERRACOTTA",
              "PURPLE_TERRACOTTA", "CYAN_TERRACOTTA", "LIGHT_GRAY_TERRACOTTA",
              "GRAY_TERRACOTTA", "PINK_TERRACOTTA", "LIME_TERRACOTTA",
              "YELLOW_TERRACOTTA", "LIGHT_BLUE_TERRACOTTA", "MAGENTA_TERRACOTTA",
              "ORANGE_TERRACOTTA"]
    AMOUNT: 1
    MATERIALS:
      TERRACOTTA: [["TERRACOTTA", 1]]
      ABSOLUTE_DYES: [["INK_SAC", 1], ["BONE_MEAL", 1], ["ROSE_RED", 1],
                      ["CACTUS_GREEN", 1], ["COCOA_BEANS", 1], ["LAPIS_LAZULI", 1],
                      ["PURPLE_DYE", 1], ["CYAN_DYE", 1], ["LIGHT_GRAY_DYE", 1],
                      ["GRAY_DYE", 1], ["PINK_DYE", 1], ["LIME_DYE", 1],
                      ["DANDELION_YELLOW", 1], ["LIGHT_BLUE_DYE", 1], ["MAGENTA_DYE", 1],
                      ["ORANGE_DYE", 1]]
```
The dyes and the results are paired based on their position in their lists. In this case, `INK_SAC` has the same position in the list as `BLACK_`, so the material that is crafted with `INK_SAC` will be the black colour of that material.