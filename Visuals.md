### To make your biome more beautiful use `CaveBiomeVisulals`

![image](https://github.com/user-attachments/assets/da7d3799-2dbc-45a4-9578-e5134d8a2be1)

> Result at the end

Create a builder variable
```java
public class TestBiome {
  public static final ResourceKey<Biome> TEST = ResourceKey.create(Registries.BIOME, ResourceLocation.fromNamespaceAndPath(ExampleMod.MODID, "test"));
  public static CaveBiomeVisulals.Builder builder = new CaveBiomeVisulals.Builder();
  public static void init(){
  }
}
```
> Note: same builder can be used for several biomes

And add biome and properties to the builder in _`init()`_

```java
public class TestBiome {
  public static final ResourceKey<Biome> TEST = ResourceKey.create(Registries.BIOME, ResourceLocation.fromNamespaceAndPath(ExampleMod.MODID, "test"));
  public static CaveBiomeVisulals.Builder builder = new CaveBiomeVisulals.Builder();
  public static void init(){
     builder.setBiome(TEST).build();
  }
}
```

### All biome properties:
- `ambientLight`

Increases brightness in the biome
```java
builder.setBiome(TEST).setAmbientLight(0.1F).build();
```
result:

![image](https://github.com/user-attachments/assets/d2a4cd0f-4483-4eb7-b578-353de2522f7e)

***
- `fogNearness` and `waterFogFarness`

Increases the smoothness and closeness of the fog
```java
builder.setBiome(TEST).setFogNearness(0.5F).build();
```
result:

![image](https://github.com/user-attachments/assets/b970debd-a7cd-4659-abe6-22f412bd2207)

***

- `skyOverride`

Makes the sky in the biome independent of day and night and removes celestial bodies
```java
builder.setBiome(TEST).setSkyOverride(1F).build();
```
> Note: Highly recommend always leave here 1F if you don't have specific changes related to rendering time of day or celestial bodies in your biome

***

- `lightColorOverride`

Changes the color of everything in your biome (I know it sounds stupid)

To set your color you need to put rgb divided by 100 to Vec3

Example:

![image](https://github.com/user-attachments/assets/8c5151e6-4c1b-4652-a999-52d66fe57d24)

```java
private static final Vec3 GREEN_LIGHT_COLOR = new Vec3(0.5, 1.5, 0.5);
```
and then put this variable in builder

```java
builder.setLightColorOverride(GREEN_LIGHT_COLOR).setSkyOverride(1F).build();
```

result:

![image](https://github.com/user-attachments/assets/f8eb34d3-65df-4548-9f8f-123624846ccd)

***

### Final result:
```java
builder.setBiome(TEST2).setAmbientLight(0.1F).setFogNearness(0.5F).setSkyOverride(1F).setLightColorOverride(GREEN_LIGHT_COLOR).build();
```

![image](https://github.com/user-attachments/assets/16ef656b-b660-4e64-a062-566af8e66ae2)
