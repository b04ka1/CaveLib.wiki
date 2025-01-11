## **Now generation is little bit unstable, because Alex marked current generation as `@Deprecated`**. 
And currently its unconfigurable and it have default Alex's Caves settings. But despite this you still can use this generation.
> You can use ReplaceBiomeEvent for custom generation(More info soon)

Add your biome to Expanded Biomes
```java
public static void init(){
   ExpandedBiomes.addExpandedBiome(TEST, LevelStem.OVERWORLD);
}
```

Create new BiomeGenerationNoiseCondition or you can use built in from Alex's Caves

example:
```java
public static final BiomeGenerationNoiseCondition TEST_CAVES_CONDITION = new BiomeGenerationNoiseCondition.Builder()
        .dimensions(LevelStem.OVERWORLD.location().toString()).distanceFromSpawn(400).continentalness(0.6F, 1F).depth(0.2F, 1F).build();
```
Add condition to your biome

```java
public static void init(){
   BiomeGenerationConfig.addBiome(TEST, BiomeGenerationConfig.PRIMORDIAL_CAVES_CONDITION);
}
```

And add your biome to `cave_biomes.json` in `resources\data\cavelib\tags\worldgen\biome`

```json
{
  "replace": false,
  "values": [
    "yourmodid:test"
  ]
}
```

Here you are:

![image](https://github.com/user-attachments/assets/08991bb3-3fa6-4c6f-a689-c129b76d47bf)
