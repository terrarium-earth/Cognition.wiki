As of v2.4.5, filling, emptying and infecting recipes are data-driven alongside Metamorpher recipes, and custom recipes may be added via datapacks. This page provides a guide on recipe formatting for datapack makers.

# Metamorphosis

A standard Metamorpher recipe looks like this:

```
{
  "type": "cognition:molecular_metamorphosis",
  "ingredient1": {
    "item": "cognition:astute_assembly"
  },
  "count1": 1,
  "ingredient2": {
    "tag": "minecraft:saplings"
  },
  "count2": 1,
  "ingredient3": {
    "item": "minecraft:gold_ingot"
  },
  "count3": 1,
  "result": {
    "id": "cognition:primordial_assembly",
    "count": 1
  },
  "cost": 315,
  "processTime": 100,
  "id": "cognition:primordial_assembly"
}
```

Each of the `ingredient` fields accept either a singular item or an item tag representing a set of valid items. For instance, this recipe would accept any vanilla or modded item tagged with `minecraft:saplings`. Each of the `count` fields represent the number of each ingredient required in each input slots for the recipe to be initiated. The result of the recipe goes in the `result` field, where additional data may be added to the result item using [data components](https://minecraft.wiki/w/Data_component_format). Lastly, the `cost` field describes the cost of the recipe in experience points, while the `processTime` field describes the number of ticks it takes for the Metamorpher to process it.  

Should your recipe only require one or two out of the three total input slots, one or more of the ingredients may be left blank by passing in an empty array `[]` as follows:

```
{
  "type": "cognition:molecular_metamorphosis",
  "ingredient1": {
    "item": "minecraft:copper_ingot"
  },
  "count1": 1,
  "ingredient2": {
    "item": "cognition:cognitive_flux"
  },
  "count2": 2,
  "ingredient3": [],
  "count3": 0,
  "result": {
    "id": "cognition:cognitive_alloy",
    "count": 1
  },
  "cost": 16,
  "processTime": 20,
  "id": "cognition:cognitive_alloy_metamorphosis"
}
```

### Note for Datapack Makers

As of v2.4.5, infecting recipes are data-driven, and custom recipes may be added via datapacks. However, do note that the `infectionCount` field exists only for convenience purposes and *does not do anything in-game*. The property of being infected more than once for conversion is intrinsic to the Fluorescent Agar block entity, and counts greater than 1 will be ignored for any other block.