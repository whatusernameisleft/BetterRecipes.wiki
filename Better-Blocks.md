# Better Blocks
### 2 Slabs --> 1 Block
## Recipes
![better_blocks_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Blocks/better_blocks.gif)

This is for slabs that don't have a recipe with this configuration. For slabs that already have a recipe with this configuration, head to [Better Blocks (Special)](https://github.com/whatusernameisleft/BetterRecipes/wiki/Better-Blocks-(Special)#better-blocks-special).

## Slabs
- COBBLESTONE_SLAB --> COBBLESTONE
- ACACIA_SLAB --> ACACIA_PLANKS
- BIRCH_SLAB --> BIRCH_PLANKS
- DARK_OAK_SLAB --> DARK_OAK_PLANKS
- JUNGLE_SLAB --> JUNGLE_PLANKS
- OAK_SLAB --> OAK_PLANKS
- SPRUCE_SLAB --> SPRUCE_PLANKS
- STONE_SLAB --> STONE
- BRICK_SLAB --> BRICKS
- NETHER_BRICK_SLAB --> NETHER_BRICKS
- PRISMARINE_SLAB --> PRISMARINE
- PRISMARINE_BRICK_SLAB --> PRISMARINE_BRICKS
- DARK_PRISMARINE_SLAB --> DARK_PRISMARINE

## Configuration in recipes.yml
```yaml
BETTER_BLOCKS:
    ENABLE: true
    RECIPE:
      RESULTS: ["COBBLESTONE", "ACACIA_PLANKS", "BIRCH_PLANKS",
                "DARK_OAK_PLANKS", "JUNGLE_PLANKS", "OAK_PLANKS",
                "SPRUCE_PLANKS", "STONE", "BRICKS",
                "NETHER_BRICKS", "PRISMARINE", "PRISMARINE_BRICKS",
                "DARK_PRISMARINE"]
      AMOUNT: 1
      TOP: "s"
      MID: "s"
      CHARACTERS:
        s: "ABSOLUTE_SLABS"
    MATERIALS:
      ABSOLUTE_SLABS: ["COBBLESTONE_SLAB", "ACACIA_SLAB", "BIRCH_SLAB",
                       "DARK_OAK_SLAB", "JUNGLE_SLAB", "OAK_SLAB",
                       "SPRUCE_SLAB", "STONE_SLAB", "BRICK_SLAB",
                       "NETHER_BRICK_SLAB", "PRISMARINE_SLAB", "PRISMARINE_BRICK_SLAB",
                       "DARK_PRISMARINE_SLAB"]
```
The materials and results are paired based on their position in their lists. In this case, `COBBLESTONE_SLAB` has the same position in the list as `COBBLESTONE`, so `COBBLESTONE_SLAB` will be crafted into `COBBLESTONE`.