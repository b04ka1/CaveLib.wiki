You can set shape of your cave using structures

Create new class that extends `AbstractCaveGenerationStructure`

```java
public class TestStructure extends AbstractCaveGenerationStructure {
    protected TestStructure(StructureSettings settings, ResourceKey<Biome> matchingBiome) {
        super(settings, matchingBiome);
    }

    @Override
    protected StructurePiece createPiece(BlockPos offset, BlockPos center, int heightBlocks, int widthBlocks, RandomState randomState) {
        return null;
    }

    @Override
    public int getGenerateYHeight(WorldgenRandom random, int x, int y) {
        return 0;
    }

    @Override
    public int getWidthRadius(WorldgenRandom random) {
        return 0;
    }

    @Override
    public int getHeightRadius(WorldgenRandom random, int seaLevel) {
        return 0;
    }

    @Override
    public StructureType<?> type() {
        return null;
    }
}
```

In the _`createPiece(...)`_ method you need to return a new piece of the cave structure that defines the shape of the cave.

There are currently 3 shapes of the cave:
* Bowl

Generation like in Primordial Caves

Requires your biome and block that will be surround corner of liquid. Optional (if you dont need this leave blank) you can make a floor from single block or from top and bottom blocks (if you need single leave blank `floorBelow`)
```java
@Override
protected StructurePiece createPiece(BlockPos offset, BlockPos center, int heightBlocks, int widthBlocks, RandomState randomState) {
          return new BowlStructurePiece(offset, center, heightBlocks, widthBlocks, TestBiome.TEST(your biome),  
          Blocks.ACACIA_LOG(surrounds corner of liquid), Blocks.NETHER_BRICKS(floor top, optional), Blocks.LIGHT_BLUE_WOOL(floor below, optional));
}
```

result:

![image](https://github.com/user-attachments/assets/5e6399ac-49e0-4f8b-a34e-9ef2b01cbf71)

* Canyon

Generation like in Forlorn Hollows

Requires block that will be surround corner of liquid. Optional (if you dont need this leave blank) you can make a floor from single block or from top and bottom blocks (if you need single leave blank `floorBelow`)

```java
@Override
protected StructurePiece createPiece(BlockPos offset, BlockPos center, int heightBlocks, int widthBlocks, RandomState randomState) {
          return new CanyonStructurePiece(offset, center, heightBlocks, widthBlocks,  
          Blocks.ACACIA_LOG(surrounds corner of liquid), Blocks.NETHER_BRICKS(floor top, optional), Blocks.LIGHT_BLUE_WOOL(floor below, optional));
}
```
result:

![image](https://github.com/user-attachments/assets/076390ae-3e88-431b-b288-7bb12bc6670d)


* Cavern

Generation like in Magnetic Caves

Requires block that will be surround corner of liquid. 

> For now here is no floor option. Probably i'll make it soon.

```java
@Override
protected StructurePiece createPiece(BlockPos offset, BlockPos center, int heightBlocks, int widthBlocks, RandomState randomState) {
          return new CavernStructurePiece(offset, center, heightBlocks, widthBlocks, Blocks.ACACIA_LOG(surrounds corner of liquid));
}
```

result:

![image](https://github.com/user-attachments/assets/66a98cf3-8007-4c1e-afb8-a4e0fc69a1af)

