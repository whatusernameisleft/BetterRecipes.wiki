# Better Dropper
### Adds different types of stone to Dropper's Recipe

## Recipes
![better_dropper_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Dropper/better_dropper.gif)

## Stones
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
BETTER_DROPPER:
    ENABLE: true
    RECIPE:
      RESULT: "DROPPER"
      AMOUNT: 1
      TOP: "sss"
      MID: "s s"
      BOT: "srs"
      CHARACTERS:
        s: "STONES"
        r: "REDSTONE"
    MATERIALS:
      STONES: ["ANDESITE", "POLISHED_ANDESITE", "DIORITE",
               "POLISHED_DIORITE", "GRANITE", "POLISHED_GRANITE",
               "STONE", "SMOOTH_STONE"]
      REDSTONE: ["REDSTONE"]
```