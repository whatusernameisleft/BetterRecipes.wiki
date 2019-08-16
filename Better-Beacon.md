# Better Beacon
### Adds Stained Glass to Beacon's recipe

## Recipes
![better_beacon_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Beacon/better_beacon.gif)

## Stained Glass
- BLACK_STAINED_GLASS
- WHITE_STAINED_GLASS
- RED_STAINED_GLASS
- GREEN_STAINED_GLASS
- BROWN_STAINED_GLASS
- BLUE_STAINED_GLASS
- PURPLE_STAINED_GLASS
- CYAN_STAINED_GLASS
- LIGHT_GRAY_STAINED_GLASS
- GRAY_STAINED_GLASS
- PINK_STAINED_GLASS
- LIME_STAINED_GLASS
- YELLOW_STAINED_GLASS
- LIGHT_BLUE_STAINED_GLASS
- MAGENTA_STAINED_GLASS
- ORANGE_STAINED_GLASS

## Configuration in recipes.yml
```yaml
BETTER_BEACON:
    ENABLE: true
    RECIPE:
      RESULT: "BEACON"
      AMOUNT: 1
      TOP: "ggg"
      MID: "gsg"
      BOT: "ooo"
      CHARACTERS:
        g: "STAINED_GLASS"
        s: "NETHER_STAR"
        o: "OBSIDIAN"
    MATERIALS:
      STAINED_GLASS: ["BLACK_STAINED_GLASS", "WHITE_STAINED_GLASS", "RED_STAINED_GLASS",
                      "GREEN_STAINED_GLASS", "BROWN_STAINED_GLASS", "BLUE_STAINED_GLASS",
                      "PURPLE_STAINED_GLASS", "CYAN_STAINED_GLASS", "LIGHT_GRAY_STAINED_GLASS",
                      "GRAY_STAINED_GLASS", "PINK_STAINED_GLASS", "LIME_STAINED_GLASS",
                      "YELLOW_STAINED_GLASS", "LIGHT_BLUE_STAINED_GLASS", "MAGENTA_STAINED_GLASS",
                      "ORANGE_STAINED_GLASS"]
      NETHER_STAR: ["NETHER_STAR"]
      OBSIDIAN: ["OBSIDIAN"]
```