# Slabs To Block (Special)
### 4 Slabs --> 1 Block
## Recipes
![slabs_to_block_special_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Slabs%20To%20Block%20Special/slabs_to_block_special.gif)

## Slabs
- SANDSTONE_SLAB --> SANDSTONE
- STONE_BRICK_SLAB --> STONE_BRICKS
- QUARTZ_SLAB --> QUARTZ_BLOCK
- RED_SANDSTONE_SLAB --> RED_SANDSTONE
- PURPUR_SLAB --> PURPUR_BLOCK

## Configuration in recipes.yml
```yaml
SLABS_TO_BLOCK_SPECIAL:
  ENABLE: true
  RECIPE:
    RESULTS: ["SANDSTONE", "STONE_BRICKS", "QUARTZ_BLOCK",
              "RED_SANDSTONE", "PURPUR_BLOCK"]
    AMOUNT: 1
    TOP: "ss"
    MID: "ss"
    CHARACTERS:
      s: "SLABS"
  MATERIALS:
    SLABS: ["SANDSTONE_SLAB", "STONE_BRICK_SLAB", "QUARTZ_SLAB",
            "RED_SANDSTONE_SLAB", "PURPUR_SLAB"]
```
The materials and results are paired based on their position in their lists. In this case, `SANDSTONE_SLAB` has the same position in the list as `SANDSTONE`, so `SANDSTONE_SLAB` will be crafted into `SANDSTONE`.