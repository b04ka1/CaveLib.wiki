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

Finally, set your biome in the constructor, fill in the size and center parameters, create a codec.

```java
    public static class DinoBowlStructure extends AbstractCaveGenerationStructure {

        private static final int BOWL_WIDTH_RADIUS = 100;
        private static final int BOWL_HEIGHT_RADIUS = 80;

        public static final int BOWL_Y_CENTER = -1;

        public static final MapCodec<DinoBowlStructure> CODEC = simpleCodec((settings) -> new DinoBowlStructure(settings));

        public DinoBowlStructure(StructureSettings settings) {
            super(settings, TestBiome.TEST);
        }

        @Override
        protected StructurePiece createPiece(BlockPos offset, BlockPos center, int heightBlocks, int widthBlocks, RandomState randomState) {
            return new BowlStructurePiece(offset, center, heightBlocks, widthBlocks, TestBiome.TEST,  Blocks.ACACIA_LOG, Blocks.NETHER_BRICKS, Blocks.LIGHT_BLUE_WOOL);
        }

        @Override
        public int getGenerateYHeight(WorldgenRandom random, int x, int y) {
            return BOWL_Y_CENTER;
        }

        @Override
        public int getWidthRadius(WorldgenRandom random) {
            return BOWL_WIDTH_RADIUS;
        }

        @Override
        public int getHeightRadius(WorldgenRandom random, int seaLevel) {
            return BOWL_HEIGHT_RADIUS;
        }

        @Override
        public StructureType<?> type() {
            return BOWL.get();
        }
    }
```

Register the structure

```java
    public static final DeferredRegister<StructureType<?>> DEFERRED_REGISTER = DeferredRegister.create(Registries.STRUCTURE_TYPE, ExampleMod.MODID);

    public static final Supplier<StructureType<DinoBowlStructure>> BOWL = DEFERRED_REGISTER.register("bowl", ()-> ()-> DinoBowlStructure.CODEC);
```

And set the generation parameters in `resources\data\yourmodid\worldgen\structure` and `resources\data\yourmodid\worldgen\structure_set`

Example(generation like in Primordial Caves):

[bowl.json](https://github.com/user-attachments/files/17249091/bowl.json)

[bowl_set.json](https://github.com/user-attachments/files/17249107/bowl.json)

