To create your surface rule create a new method

```java
public static SurfaceRules.RuleSource createTestRules() {
    SurfaceRules.RuleSource singleBlock = SurfaceRules.state(Blocks.SANDSTONE.defaultBlockState());
    return SurfaceRules.sequence(CaveSufraceRules.bedrock(), singleBlock);
}
```

To register your surface rule use `addRule(ResourceKey<Biome> biome, SurfaceRules.RuleSource rule)` in your _`init()`_ method
```java
public static void init(){
   CaveSufraceRules.addRule(TEST, createTestRules());
}
```

result:

![image](https://github.com/user-attachments/assets/b04c7e2e-1fbb-42a8-9698-1205200d8b3c)

here are examples from Alex's Caves

### Magnetic Caves

```java
public static SurfaceRules.RuleSource createMagneticCavesRules() {
    //create RuleSources
    SurfaceRules.RuleSource galena = SurfaceRules.state(ACBlockRegistry.GALENA.get().defaultBlockState());
    SurfaceRules.RuleSource scarlet = SurfaceRules.state(ACBlockRegistry.ENERGIZED_GALENA_SCARLET.get().defaultBlockState());
    SurfaceRules.RuleSource azure = SurfaceRules.state(ACBlockRegistry.ENERGIZED_GALENA_AZURE.get().defaultBlockState());
    SurfaceRules.RuleSource neutral = SurfaceRules.state(ACBlockRegistry.ENERGIZED_GALENA_NEUTRAL.get().defaultBlockState());
    //create noise conditions(this condition is in the SurfaceRuleConditionRegistry class)
    SurfaceRules.ConditionSource azureCondition = ACSurfaceRuleConditionRegistry.simplexCondition(-0.025F, 0.025F, 90, 1F, 0);
    SurfaceRules.ConditionSource scarletCondition = ACSurfaceRuleConditionRegistry.simplexCondition(-0.025F, 0.025F, 90, 1F, 1);
    //apply conditions to RuleSources and return(bedrock method is in the CaveSurfaceRules class) 
    return SurfaceRules.sequence(bedrock(), SurfaceRules.ifTrue(azureCondition, SurfaceRules.ifTrue(scarletCondition, neutral)), SurfaceRules.ifTrue(scarletCondition, scarlet), SurfaceRules.ifTrue(azureCondition, azure), galena);
    }
```
result:
![image](https://github.com/user-attachments/assets/4f2c5b0d-e99f-49b3-b93f-51e536535b78)

### Primordial Caves

```java
public static SurfaceRules.RuleSource createPrimordialCavesRules() {
   //create RuleSources
   SurfaceRules.RuleSource limestone = SurfaceRules.state(ACBlockRegistry.LIMESTONE.get().defaultBlockState());
   SurfaceRules.RuleSource grass = SurfaceRules.state(Blocks.GRASS_BLOCK.defaultBlockState());
   SurfaceRules.RuleSource dirt = SurfaceRules.state(Blocks.DIRT.defaultBlockState());
   SurfaceRules.RuleSource packedMud = SurfaceRules.state(Blocks.PACKED_MUD.defaultBlockState());
   //noise condition
   SurfaceRules.RuleSource dirtOrPackedMud = SurfaceRules.sequence(SurfaceRules.ifTrue(SurfaceRules.noiseCondition(Noises.GRAVEL, -0.12D, 0.2D), packedMud), dirt);
   //check if is underwater
   SurfaceRules.ConditionSource isUnderwater = SurfaceRules.waterBlockCheck(0, 0);
   //apply underwater condition
   SurfaceRules.RuleSource grassWaterChecked = SurfaceRules.sequence(SurfaceRules.ifTrue(isUnderwater, grass), dirtOrPackedMud);
   //check if is on or under floor for grass or dirt
   SurfaceRules.RuleSource floorRules = SurfaceRules.sequence(SurfaceRules.ifTrue(SurfaceRules.ON_FLOOR, grassWaterChecked), SurfaceRules.ifTrue(SurfaceRules.UNDER_FLOOR, dirtOrPackedMud));
   //return(bedrock method is in the CaveSurfaceRules class)
   return SurfaceRules.sequence(bedrock(), floorRules, createSandstoneBands(15, 1, 20), limestone);
}

private static SurfaceRules.RuleSource createSandstoneBands(int layers, int layerThickness, int layerDistance) {
    //creates layer of sandstone
    SurfaceRules.RuleSource sandstone = SurfaceRules.state(Blocks.SANDSTONE.defaultBlockState());
    SurfaceRules.RuleSource[] ruleSources = new SurfaceRules.RuleSource[layers];
    for (int i = 1; i <= layers; i++) {
        int yDown = i * layerDistance;
        int extra = i % 3 == 0 ? 1 : 0;
        SurfaceRules.ConditionSource layer1 = SurfaceRules.yBlockCheck(VerticalAnchor.absolute(62 - yDown), -1);
        SurfaceRules.ConditionSource layer2 = SurfaceRules.yBlockCheck(VerticalAnchor.absolute(62 + extra + layerThickness - yDown), 0);
        ruleSources[i - 1] = SurfaceRules.ifTrue(layer1, SurfaceRules.ifTrue(SurfaceRules.not(layer2), SurfaceRules.ifTrue(SurfaceRules.noiseCondition(Noises.ICE, -0.7D, 0.8D), sandstone)));
    }
    return SurfaceRules.sequence(ruleSources);
}
```

result:

![image](https://github.com/user-attachments/assets/e3c9d1b9-9a9a-49c1-aa00-e3b64315fe2d)

### Forlorn Hollows

```java
public static SurfaceRules.RuleSource createForlornHollowsRules() {
   //create RuleSources
   SurfaceRules.RuleSource mud = SurfaceRules.state(Blocks.PACKED_MUD.defaultBlockState());
   SurfaceRules.RuleSource guanostone = SurfaceRules.state(ACBlockRegistry.GUANOSTONE.get().defaultBlockState());
   SurfaceRules.RuleSource corpolith = SurfaceRules.state(ACBlockRegistry.COPROLITH.get().defaultBlockState());
   //create noise conditions(this condition is in the SurfaceRuleConditionRegistry class)
   SurfaceRules.ConditionSource corpolithCondition = ACSurfaceRuleConditionRegistry.simplexCondition(-0.2F, 0.4F, 40, 6F, 3);
   //returns mud if is on floor(bedrock method is in the CaveSurfaceRules class)
   return SurfaceRules.sequence(bedrock(), SurfaceRules.ifTrue(SurfaceRules.ON_FLOOR, mud), SurfaceRules.ifTrue(corpolithCondition, corpolith), guanostone);
}
```

result:

![image](https://github.com/user-attachments/assets/fa939221-0ed4-4565-abce-fb51d4d543f9)
