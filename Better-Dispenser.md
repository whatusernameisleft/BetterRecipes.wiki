# Better Dispenser
### 1 Dropper + Bow Recipe --> 1 Dispenser

## Recipes
![better_dispenser_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Dispenser/better_dispenser.gif)

## Configurations in recipes.yml
```yaml
BETTER_DISPENSER_RIGHT:
    ENABLE: true
    RECIPE:
      RESULT: "DISPENSER"
      AMOUNT: 1
      TOP: "st "
      MID: "sdt"
      BOT: "st "
      CHARACTERS:
        s: "STRING"
        t: "STICK"
        d: "DROPPER"
    MATERIALS:
      STRING: ["STRING"]
      STICK: ["STICK"]
      DROPPER: ["DROPPER"]

BETTER_DISPENSER_LEFT:
    ENABLE: true
    RECIPE:
      RESULT: "DISPENSER"
      AMOUNT: 1
      TOP: " ts"
      MID: "tds"
      BOT: " ts"
      CHARACTERS:
        s: "STRING"
        t: "STICK"
        d: "DROPPER"
    MATERIALS:
      STRING: ["STRING"]
      STICK: ["STICK"]
      DROPPER: ["DROPPER"]
```