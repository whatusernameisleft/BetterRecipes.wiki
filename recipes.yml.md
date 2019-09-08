# recipes.yml
```yaml
# ENABLE : enables the recipe, replace with false to disable
# RESULT/RESULTS : result item/items
# AMOUNT : result item amount
# TOP, MID, BOT : top row of crafting table, middle row of crafting table, bottom row of crafting table
# CHARACTERS : left side for the character used in the recipe, right side for the name of the category of materials. add ABSOLUTE_ to the front of the type name to make it position locked
#  ***The characters cannot repeat***
# MATERIALS : left side for the name of the category of materials, right side for the list of materials for the character. add ABSOLUTE_ to the front of the type name to make it position locked
# *The materials and results are categorised based on their position in the list, for a specific material to be crafted into a specific item they have to be in the same position in the list
#
# RESULTS only works with at least one ABSOLUTE_ material category
# RESULT works with and without ABSOLUTE_ material categories
#
# Crafting Grid : TOP: "mlm"      3 characters for the 3 columns in the crafting grid
#                 MID: "mlm"      space for empty slot in crafting grid
#                 BOT: " m "      ***ONLY use A-Z, a-z, 0-9 for recipe names***
# CHARACTERS:                     ***The recipe grids MUST always be rectangular***  ✓ TOP: "ll"    ✕ TOP: "ll"
#   m: "METAL"                                                                         MID: "l "       MID: "l"
#   l: "LOGS"
#
# Creating Shaped Non-Mirrored Recipes: -All 3 rows and columns must be present
#                                       -Different material category has its own list of materials
#                                       -Example: LOGS: ["ACACIA_LOG", "BIRCH_LOG"]
#                                                 METAL: ["IRON_INGOT"]
#
# Creating Shaped Mirrored Recipes: -If the recipe only uses 1 row, use TOP
#                                   -If the recipe only uses 2 rows , use TOP and MID
#                                   -If the recipe only uses 2 columns, leave out the third column
#                                   -If the recipe only uses 1 column, leave out the second and third columns
#                                    Examples: -TOP: ["lll"]       -TOP: ["l l"]
#                                                                   MID: [" l "]
#
#                                              -TOP: ["ll"]        -TOP: ["l"]
#                                               MID: ["ll"]         MID: ["l"]
#                                               BOT: ["ll"]
#
# Creating Shapeless Recipes: -Does not need a recipe
#                             -Materials have a list of lists
#                              Example: FISH: [["COD", 1], ["SALMON", 1]]
#                                       DYE:  [["ORANGE_DYE", 1]]
#                             -For each list for example, ["COD", 1], the first value is the material's name, the second value is the amount of the material in the recipe
#                             -Materials under the same category can have different amount
#                              Example: FISH: [["COD", 1], ["SALMON", 2]]
#                                       DYE: [["ORANGE_DYE", 1]]
#
# ***When creating a child object, make sure there are no spaces at the end, after the colon, :, or else the file won't load***
# If you have any questions, suggestions, or have found any bugs, you can head over to Better Recipes' Discord Support Server: https://discord.gg/NXPH455

# Better Shaped Recipes
BETTER_SERIES:

  # 2 Slabs --> 1 Block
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

  # 4 slabs --> 2 block
  BETTER_BLOCKS_SPECIAL:
    ENABLE: true
    RECIPE:
      RESULTS: ["SANDSTONE", "STONE_BRICKS", "QUARTZ_BLOCK",
                "RED_SANDSTONE", "PURPUR_BLOCK"]
      AMOUNT: 2
      TOP: "ss"
      MID: "ss"
      CHARACTERS:
        s: "ABSOLUTE_SLABS"
    MATERIALS:
      ABSOLUTE_SLABS: ["SANDSTONE_SLAB", "STONE_BRICK_SLAB", "QUARTZ_SLAB",
                       "RED_SANDSTONE_SLAB", "PURPUR_SLAB"]

  # 3 Logs --> 24 Slabs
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

  # 8 Logs --> 4 Chests
  BETTER_CHEST:
    ENABLE: true
    RECIPE:
      RESULT: "CHEST"
      AMOUNT: 4
      TOP: "lll"
      MID: "l l"
      BOT: "lll"
      CHARACTERS:
        l: "LOGS"
    MATERIALS:
      LOGS: ["ACACIA_LOG", "BIRCH_LOG", "DARK_OAK_LOG",
             "JUNGLE_LOG", "OAK_LOG", "SPRUCE_LOG"]

  # Dropper With Other Stone (Andesite, Diorite, Granite, Stone)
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

  # 1 Dropper + Bow Recipe --> 1 Dispenser
  BETTER_DISPENSER:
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

  # Redstone + Redstone Torch Recipe + Stone --> 1 Redstone Repeater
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

  # 5 Iron Ingots + 2 Logs --> 1 Hopper
  BETTER_HOPPER:
    ENABLE: true
    RECIPE:
      RESULT: "HOPPER"
      AMOUNT: 1
      TOP: "ili"
      MID: "ili"
      BOT: " i "
      CHARACTERS:
        i: "IRON"
        l: "LOGS"
    MATERIALS:
      IRON: ["IRON_INGOT"]
      LOGS: ["ACACIA_LOG", "BIRCH_LOG", "DARK_OAK_LOG",
             "JUNGLE_LOG", "OAK_LOG", "SPRUCE_LOG"]

  # Adds Stained Glass To Beacon Recipe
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

  # 3 Sugar Canes + 1 Leather --> 1 Book
  BETTER_BOOK:
    ENABLE: true
    RECIPE:
      RESULT: "BOOK"
      AMOUNT: 1
      TOP: "ss"
      MID: "sl"
      CHARACTERS:
        s: "SUGAR_CANE"
        l: "LEATHER"
    MATERIALS:
      SUGAR_CANE: ["SUGAR_CANE"]
      LEATHER: ["LEATHER"]

  # 2 Logs --> 16 Sticks
  BETTER_STICK:
    ENABLE: true
    RECIPE:
      RESULT: "STICK"
      AMOUNT: 16
      TOP: "l"
      MID: "l"
      CHARACTERS:
        l: "LOGS"
    MATERIALS:
      LOGS: ["ACACIA_LOG", "BIRCH_LOG", "DARK_OAK_LOG",
             "JUNGLE_LOG", "OAK_LOG", "SPRUCE_LOG"]

  # 3 Logs --> 16 Bowls
  BETTER_BOWL:
    ENABLE: true
    RECIPE:
      RESULT: "BOWL"
      AMOUNT: 16
      TOP: "l l"
      MID: " l "
      CHARACTERS:
        l: "LOGS"
    MATERIALS:
      LOGS: ["ACACIA_LOG", "BIRCH_LOG", "DARK_OAK_LOG",
             "JUNGLE_LOG", "OAK_LOG", "SPRUCE_LOG"]

  # 3 Iron Blocks --> 9 Buckets
  BETTER_BUCKET:
    ENABLE: true
    RECIPE:
      RESULT: "BUCKET"
      AMOUNT: 9
      TOP: "i i"
      MID: " i "
      CHARACTERS:
        i: "IRON_BLOCK"
    MATERIALS:
      IRON_BLOCK: ["IRON_BLOCK"]

  # 3 Gravel --> 1 Flint
  BETTER_FLINT:
    ENABLE: true
    RECIPE:
      RESULT: "FLINT"
      AMOUNT: 1
      TOP: "gg"
      MID: "g "
      CHARACTERS:
        g: "GRAVEL"
    MATERIALS:
      GRAVEL: ["GRAVEL"]

  # 8 Concrete Powder + 1 Water Bucket --> 8 Concrete
  BETTER_CONCRETE:
    ENABLE: true
    RECIPE:
      RESULTS: ["BLACK_CONCRETE", "WHITE_CONCRETE", "RED_CONCRETE",
                "GREEN_CONCRETE", "BROWN_CONCRETE", "BLUE_CONCRETE",
                "PURPLE_CONCRETE", "CYAN_CONCRETE", "LIGHT_GRAY_CONCRETE",
                "GRAY_CONCRETE", "PINK_CONCRETE", "LIME_CONCRETE",
                "YELLOW_CONCRETE", "LIGHT_BLUE_CONCRETE", "MAGENTA_CONCRETE",
                "ORANGE_CONCRETE"]
      AMOUNT: 8
      TOP: "ccc"
      MID: "cwc"
      BOT: "ccc"
      CHARACTERS:
        c: "ABSOLUTE_CONCRETE_POWDER"
        w: "WATER_BUCKET"
    MATERIALS:
      ABSOLUTE_CONCRETE_POWDER: ["BLACK_CONCRETE_POWDER", "WHITE_CONCRETE_POWDER", "RED_CONCRETE_POWDER",
                                 "GREEN_CONCRETE_POWDER", "BROWN_CONCRETE_POWDER", "BLUE_CONCRETE_POWDER",
                                 "PURPLE_CONCRETE_POWDER", "CYAN_CONCRETE_POWDER", "LIGHT_GRAY_CONCRETE_POWDER",
                                 "GRAY_CONCRETE_POWDER", "PINK_CONCRETE_POWDER", "LIME_CONCRETE_POWDER",
                                 "YELLOW_CONCRETE_POWDER", "LIGHT_BLUE_CONCRETE_POWDER", "MAGENTA_CONCRETE_POWDER",
                                 "ORANGE_CONCRETE_POWDER"]
      WATER_BUCKET: ["WATER_BUCKET"]

  # 1 Glowstone/Clay/Quartz Block --> 4 Glowstone Dusts/Clay Balls/Quartz
  BETTER_DUSTS:
    ENABLE: true
    RESULTS: ["GLOWSTONE_DUST", "CLAY_BALL", "QUARTZ"]
    AMOUNT: 4
    MATERIALS:
      ABSOLUTE_BLOCKS: [["GLOWSTONE", 1], ["CLAY", 1], ["QUARTZ_BLOCK", 1]]

  # 1 Glass + 1 Dye --> 1 Stained Glass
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

  # 1 Glass Pane + 1 Dye --> 1 Stained Glass Pane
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

    # 1 Terracotta + 1 Dye --> 1 Stained Terracotta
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

  # 1 Stained Glass --> 1 Glass
  BETTER_DYE_CLEARING_GLASS:
    ENABLE: true
    RESULT: "GLASS"
    AMOUNT: 1
    MATERIALS:
      STAINED_GLASS: [["BLACK_STAINED_GLASS", 1], ["WHITE_STAINED_GLASS", 1], ["RED_STAINED_GLASS", 1],
                      ["GREEN_STAINED_GLASS", 1], ["BROWN_STAINED_GLASS", 1], ["BLUE_STAINED_GLASS", 1],
                      ["PURPLE_STAINED_GLASS", 1], ["CYAN_STAINED_GLASS", 1], ["LIGHT_GRAY_STAINED_GLASS", 1],
                      ["GRAY_STAINED_GLASS", 1], ["PINK_STAINED_GLASS", 1], ["LIME_STAINED_GLASS", 1],
                      ["YELLOW_STAINED_GLASS", 1], ["LIGHT_BLUE_STAINED_GLASS", 1], ["MAGENTA_STAINED_GLASS", 1],
                      ["ORANGE_STAINED_GLASS", 1]]

  # 1 Stained Glass Pane --> 1 Glass Pane
  BETTER_DYE_CLEARING_GLASS_PANE:
    ENABLE: true
    RESULT: "GLASS_PANE"
    AMOUNT: 1
    MATERIALS:
      STAINED_GLASS_PANE: [["BLACK_STAINED_GLASS_PANE", 1], ["WHITE_STAINED_GLASS_PANE", 1], ["RED_STAINED_GLASS_PANE", 1],
                           ["GREEN_STAINED_GLASS_PANE", 1], ["BROWN_STAINED_GLASS_PANE", 1], ["BLUE_STAINED_GLASS_PANE", 1],
                           ["PURPLE_STAINED_GLASS_PANE", 1], ["CYAN_STAINED_GLASS_PANE", 1], ["LIGHT_GRAY_STAINED_GLASS_PANE", 1],
                           ["GRAY_STAINED_GLASS_PANE", 1], ["PINK_STAINED_GLASS_PANE", 1], ["LIME_STAINED_GLASS_PANE", 1],
                           ["YELLOW_STAINED_GLASS_PANE", 1], ["LIGHT_BLUE_STAINED_GLASS_PANE", 1], ["MAGENTA_STAINED_GLASS_PANE", 1],
                           ["ORANGE_STAINED_GLASS_PANE", 1]]

  # 1 Stained Terracotta --> 1 Terracotta
  BETTER_DYE_CLEARING_TERRACOTTA:
    ENABLE: true
    RESULT: "TERRACOTTA"
    AMOUNT: 1
    MATERIALS:
      TERRACOTTA: [["BLACK_TERRACOTTA", 1], ["WHITE_TERRACOTTA", 1], ["RED_TERRACOTTA", 1],
                   ["GREEN_TERRACOTTA", 1], ["BROWN_TERRACOTTA", 1], ["BLUE_TERRACOTTA", 1],
                   ["PURPLE_TERRACOTTA", 1], ["CYAN_TERRACOTTA", 1], ["LIGHT_GRAY_TERRACOTTA", 1],
                   ["GRAY_TERRACOTTA", 1], ["PINK_TERRACOTTA", 1], ["LIME_TERRACOTTA", 1],
                   ["YELLOW_TERRACOTTA", 1], ["LIGHT_BLUE_TERRACOTTA", 1], ["MAGENTA_TERRACOTTA", 1],
                   ["ORANGE_TERRACOTTA", 1]]

  # 1 Stained Glass + 1 Dye --> 1 Re-Dyed Glass
  BETTER_RE_DYEING_GLASS:
    ENABLE: true
    RESULTS: ["BLACK_STAINED_GLASS", "WHITE_STAINED_GLASS", "RED_STAINED_GLASS",
              "GREEN_STAINED_GLASS", "BROWN_STAINED_GLASS", "BLUE_STAINED_GLASS",
              "PURPLE_STAINED_GLASS", "CYAN_STAINED_GLASS", "LIGHT_GRAY_STAINED_GLASS",
              "GRAY_STAINED_GLASS", "PINK_STAINED_GLASS", "LIME_STAINED_GLASS",
              "YELLOW_STAINED_GLASS", "LIGHT_BLUE_STAINED_GLASS", "MAGENTA_STAINED_GLASS",
              "ORANGE_STAINED_GLASS"]
    AMOUNT: 1
    MATERIALS:
      STAINED_GLASS: [["BLACK_STAINED_GLASS", 1], ["WHITE_STAINED_GLASS", 1], ["RED_STAINED_GLASS", 1],
                      ["GREEN_STAINED_GLASS", 1], ["BROWN_STAINED_GLASS", 1], ["BLUE_STAINED_GLASS", 1],
                      ["PURPLE_STAINED_GLASS", 1], ["CYAN_STAINED_GLASS", 1], ["LIGHT_GRAY_STAINED_GLASS", 1],
                      ["GRAY_STAINED_GLASS", 1], ["PINK_STAINED_GLASS", 1], ["LIME_STAINED_GLASS", 1],
                      ["YELLOW_STAINED_GLASS", 1], ["LIGHT_BLUE_STAINED_GLASS", 1], ["MAGENTA_STAINED_GLASS", 1],
                      ["ORANGE_STAINED_GLASS", 1]]
      ABSOLUTE_DYES: [["INK_SAC", 1], ["BONE_MEAL", 1], ["ROSE_RED", 1],
                      ["CACTUS_GREEN", 1], ["COCOA_BEANS", 1], ["LAPIS_LAZULI", 1],
                      ["PURPLE_DYE", 1], ["CYAN_DYE", 1], ["LIGHT_GRAY_DYE", 1],
                      ["GRAY_DYE", 1], ["PINK_DYE", 1], ["LIME_DYE", 1],
                      ["DANDELION_YELLOW", 1], ["LIGHT_BLUE_DYE", 1], ["MAGENTA_DYE", 1],
                      ["ORANGE_DYE", 1]]

  # 1 Stained Glass Pane + 1 Dye --> 1 Re-Dyed Glass Pane
  BETTER_RE_DYEING_GLASS_PANE:
    ENABLE: true
    RESULTS: ["BLACK_STAINED_GLASS_PANE", "WHITE_STAINED_GLASS_PANE", "RED_STAINED_GLASS_PANE",
              "GREEN_STAINED_GLASS_PANE", "BROWN_STAINED_GLASS_PANE", "BLUE_STAINED_GLASS_PANE",
              "PURPLE_STAINED_GLASS_PANE", "CYAN_STAINED_GLASS_PANE", "LIGHT_GRAY_STAINED_GLASS_PANE",
              "GRAY_STAINED_GLASS_PANE", "PINK_STAINED_GLASS_PANE", "LIME_STAINED_GLASS_PANE",
              "YELLOW_STAINED_GLASS_PANE", "LIGHT_BLUE_STAINED_GLASS_PANE", "MAGENTA_STAINED_GLASS_PANE",
              "ORANGE_STAINED_GLASS_PANE"]
    AMOUNT: 1
    MATERIALS:
      STAINED_GLASS_PANE: [["BLACK_STAINED_GLASS_PANE", 1], ["WHITE_STAINED_GLASS_PANE", 1], ["RED_STAINED_GLASS_PANE", 1],
                           ["GREEN_STAINED_GLASS_PANE", 1], ["BROWN_STAINED_GLASS_PANE", 1], ["BLUE_STAINED_GLASS_PANE", 1],
                           ["PURPLE_STAINED_GLASS_PANE", 1], ["CYAN_STAINED_GLASS_PANE", 1], ["LIGHT_GRAY_STAINED_GLASS_PANE", 1],
                           ["GRAY_STAINED_GLASS_PANE", 1], ["PINK_STAINED_GLASS_PANE", 1], ["LIME_STAINED_GLASS_PANE", 1],
                           ["YELLOW_STAINED_GLASS_PANE", 1], ["LIGHT_BLUE_STAINED_GLASS_PANE", 1], ["MAGENTA_STAINED_GLASS_PANE", 1],
                           ["ORANGE_STAINED_GLASS_PANE", 1]]
      ABSOLUTE_DYES: [["INK_SAC", 1], ["BONE_MEAL", 1], ["ROSE_RED", 1],
                      ["CACTUS_GREEN", 1], ["COCOA_BEANS", 1], ["LAPIS_LAZULI", 1],
                      ["PURPLE_DYE", 1], ["CYAN_DYE", 1], ["LIGHT_GRAY_DYE", 1],
                      ["GRAY_DYE", 1], ["PINK_DYE", 1], ["LIME_DYE", 1],
                      ["DANDELION_YELLOW", 1], ["LIGHT_BLUE_DYE", 1], ["MAGENTA_DYE", 1],
                      ["ORANGE_DYE", 1]]

  # 1 Stained Terracotta + 1 Dye --> 1 Re-Dyed Terracotta
  BETTER_RE_DYEING_TERRACOTTA:
    ENABLE: true
    RESULTS: ["BLACK_TERRACOTTA", "WHITE_TERRACOTTA", "RED_TERRACOTTA",
              "GREEN_TERRACOTTA", "BROWN_TERRACOTTA", "BLUE_TERRACOTTA",
              "PURPLE_TERRACOTTA", "CYAN_TERRACOTTA", "LIGHT_GRAY_TERRACOTTA",
              "GRAY_TERRACOTTA", "PINK_TERRACOTTA", "LIME_TERRACOTTA",
              "YELLOW_TERRACOTTA", "LIGHT_BLUE_TERRACOTTA", "MAGENTA_TERRACOTTA",
              "ORANGE_TERRACOTTA"]
    AMOUNT: 1
    MATERIALS:
      TERRACOTTA: [["BLACK_TERRACOTTA", 1], ["WHITE_TERRACOTTA", 1], ["RED_TERRACOTTA", 1],
                   ["GREEN_TERRACOTTA", 1], ["BROWN_TERRACOTTA", 1], ["BLUE_TERRACOTTA", 1],
                   ["PURPLE_TERRACOTTA", 1], ["CYAN_TERRACOTTA", 1], ["LIGHT_GRAY_TERRACOTTA", 1],
                   ["GRAY_TERRACOTTA", 1], ["PINK_TERRACOTTA", 1], ["LIME_TERRACOTTA", 1],
                   ["YELLOW_TERRACOTTA", 1], ["LIGHT_BLUE_TERRACOTTA", 1], ["MAGENTA_TERRACOTTA", 1],
                   ["ORANGE_TERRACOTTA", 1]]
      ABSOLUTE_DYES: [["INK_SAC", 1], ["BONE_MEAL", 1], ["ROSE_RED", 1],
                      ["CACTUS_GREEN", 1], ["COCOA_BEANS", 1], ["LAPIS_LAZULI", 1],
                      ["PURPLE_DYE", 1], ["CYAN_DYE", 1], ["LIGHT_GRAY_DYE", 1],
                      ["GRAY_DYE", 1], ["PINK_DYE", 1], ["LIME_DYE", 1],
                      ["DANDELION_YELLOW", 1], ["LIGHT_BLUE_DYE", 1], ["MAGENTA_DYE", 1],
                      ["ORANGE_DYE", 1]]

  # 1 Stained Wool + 1 Dye --> 1 Re-Dyed Wool
  BETTER_RE_DYEING_WOOL:
    ENABLE: true
    RESULTS: ["BLACK_WOOL", "WHITE_WOOL", "RED_WOOL",
              "GREEN_WOOL", "BROWN_WOOL", "BLUE_WOOL",
              "PURPLE_WOOL", "CYAN_WOOL", "LIGHT_GRAY_WOOL",
              "GRAY_WOOL", "PINK_WOOL", "LIME_WOOL",
              "YELLOW_WOOL", "LIGHT_BLUE_WOOL", "MAGENTA_WOOL",
              "ORANGE_WOOL"]
    AMOUNT: 1
    MATERIALS:
      WOOL: [["BLACK_WOOL", 1], ["WHITE_WOOL", 1], ["RED_WOOL", 1],
             ["GREEN_WOOL", 1], ["BROWN_WOOL", 1], ["BLUE_WOOL", 1],
             ["PURPLE_WOOL", 1], ["CYAN_WOOL", 1], ["LIGHT_GRAY_WOOL", 1],
             ["GRAY_WOOL", 1], ["PINK_WOOL", 1], ["LIME_WOOL", 1],
             ["YELLOW_WOOL", 1], ["LIGHT_BLUE_WOOL", 1], ["MAGENTA_WOOL", 1],
             ["ORANGE_WOOL", 1]]
      ABSOLUTE_DYES: [["INK_SAC", 1], ["BONE_MEAL", 1], ["ROSE_RED", 1],
                      ["CACTUS_GREEN", 1], ["COCOA_BEANS", 1], ["LAPIS_LAZULI", 1],
                      ["PURPLE_DYE", 1], ["CYAN_DYE", 1], ["LIGHT_GRAY_DYE", 1],
                      ["GRAY_DYE", 1], ["PINK_DYE", 1], ["LIME_DYE", 1],
                      ["DANDELION_YELLOW", 1], ["LIGHT_BLUE_DYE", 1], ["MAGENTA_DYE", 1],
                      ["ORANGE_DYE", 1]]

# Custom Recipes
CUSTOM_RECIPES:
  EXAMPLE_SHAPED_RECIPE:
    RECIPE:
      RESULT: "BEACON"
      AMOUNT: 1
      TOP: "ooo"
      MID: "gsg"
      BOT: "ggg"
      CHARACTERS:
        g: "STAINED_GLASS"
        s: "NETHER_STAR"
        o: "OBSIDIAN"
    MATERIALS:
      STAINED_GLASS: ["GLASS", "BLACK_STAINED_GLASS", "WHITE_STAINED_GLASS",
                      "RED_STAINED_GLASS", "GREEN_STAINED_GLASS", "BROWN_STAINED_GLASS",
                      "BLUE_STAINED_GLASS", "PURPLE_STAINED_GLASS", "CYAN_STAINED_GLASS",
                      "LIGHT_GRAY_STAINED_GLASS", "GRAY_STAINED_GLASS", "PINK_STAINED_GLASS",
                      "LIME_STAINED_GLASS", "YELLOW_STAINED_GLASS", "LIGHT_BLUE_STAINED_GLASS",
                      "MAGENTA_STAINED_GLASS", "ORANGE_STAINED_GLASS"]
      NETHER_STAR: ["NETHER_STAR"]
      OBSIDIAN: ["OBSIDIAN"]

  EXAMPLE_MIRRORED_RECIPE:
    RECIPE:
      RESULT: "BLAZE_ROD"
      AMOUNT: 1
      TOP: "sp"
      MID: "p "
      CHARACTERS:
        s: "STICK"
        p: "BLAZE_POWDER"
    MATERIALS:
      STICK: ["STICK"]
      BLAZE_POWDER: ["BLAZE_POWDER"]

  EXAMPLE_SHAPELESS_RECIPE:
    RESULT: "TROPICAL_FISH"
    AMOUNT: 1
    MATERIALS:
      FISH: [["COD", 1], ["SALMON", 1]]
      ORANGE_DYE: [["ORANGE_DYE", 1]]
```