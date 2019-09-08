# Better Slabs
### 3 Logs --> 24 Slabs
## Recipes
![better_slabs_recipes](https://raw.githubusercontent.com/whatusernameisleft/BetterRecipes/master/assets/Better%20Series/Better%20Slabs/better_slabs.gif)

## Logs
- ACACIA_LOG --> ACACIA_SLAB
- BIRCH_LOG --> BIRCH_SLAB
- DARK_OAK_LOG --> DARK_OAK_SLAB
- JUNGLE_LOG --> JUNGLE_SLAB
- OAK_LOG --> OAK_SLAB
- SPRUCE_LOG --> SPRUCE_SLAB

## Configuration in recipes.yml
```yaml
BETTER_SLABS:
    ENABLE: true
    RECIPE:
      RESULTS: ["ACACIA_SLAB", "BIRCH_SLAB", "DARK_OAK_SLAB",
                "JUNGLE_SLAB", "OAK_SLAB", "SPRUCE_SLAB"]
      AMOUNT: 24
      TOP: "lll"
      CHARACTERS:
        l: "ABSOLUTE_LOGS"
    MATERIALS:
      ABSOLUTE_LOGS: ["ACACIA_LOG", "BIRCH_LOG", "DARK_OAK_LOG",
                      "JUNGLE_LOG", "OAK_LOG", "SPRUCE_LOG"]
```
The materials and results are paired based on their position in their lists. In this case, `ACACIA_LOG` has the same position in the list as `ACACIA_SLAB`, so `ACACIA_LOG` will be crafted into `ACACIA_SLAB`.