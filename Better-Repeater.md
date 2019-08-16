# Better Repeater
### Adds more types of stone and Redstone Torch Recipe to Redstone Repeater's Recipe

## Recipes
![better_repeater_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Repeater/better_repeater.gif)

## Stones
- COBBLESTONE
- ANDESITE
- POLISHED_ANDESITE
- DIORITE
- POLISHED_DIORITE
- GRANITE
- POLISHED_GRANITE
- STONE
- SMOOTH_STONE

## Configuration in recipes.yml
```yaml
BETTER_REPEATER:
    ENABLE: true
    RECIPE:
      RESULT: "REPEATER"
      AMOUNT: 1
      TOP: "r r"
      MID: "srs"
      BOT: "SSS"
      CHARACTERS:
        r: "REDSTONE"
        s: "STICK"
        S: "STONES"
    MATERIALS:
      REDSTONE: ["REDSTONE"]
      STICK: ["STICK"]
      STONES: ["COBBLESTONE", "ANDESITE", "POLISHED_ANDESITE",
               "DIORITE", "POLISHED_DIORITE", "GRANITE",
               "POLISHED_GRANITE", "STONE", "SMOOTH_STONE"]
```