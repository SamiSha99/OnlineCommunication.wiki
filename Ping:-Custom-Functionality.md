A [[Ping|Ping]] on the surface are quite simple but sometimes they need to be adjusted depending on their type, how they look or if they should even be considered as a target. 
# Why?

Because not all pings are the same, for example when you ping an NPC you ping their location but when you ping a `StaticMeshActor` it is way better to use the "hit location" (where ping collided with this mesh), rather than the location of that `StaticMeshActor` we pinged.

Because meshes comes in different shapes, sizes and offset that sometimes they can be as big as the entire map itself which causes pings to be set in locations that are way off than what the player intended.

Normally this is not necessary to support but if you are a Modder using custom classes that contain quite large meshes or colliders or very unrealistic with the default functionality, then these setting adjustments will be super helpful.
# Setup

>[!IMPORTANT]
>Although it uses localization as the functionality of the modding support.
> \>>> **DO NOT TRANSLATE THIS FILE** <<<
> Make sure to keep it as `pings_options.int` format and nothing else.

Create a localization file called `pings_option.int`, this file can have many different types of checks that you can alternate (listed down below), you do not need to specify the section but the key needs to be underneath it if you want to modify how it behaves.
## Mesh

Any classes defined under this section will be considered as a **Mesh** and instead will use the "Hit Location" instead of the location of the target that was pinged. This is recommended for terrains, large (usually super flat like planes) objects, 

```
[Mesh]
StaticMeshActor = StaticMeshActor
Terrain = Terrain
Hat_Rope = Hat_Rope
```
## Ignore

Any classes defined under this section will be **Ignored** during ping checks, these will NEVER be pinged in any circumstances ever.

```
[Ignore]
Hat_TimePieceSphere = Hat_TimePieceSphere
FluidSurfaceActor = FluidSurfaceActor
; Used in "The Illness has Spread"
Hat_FireLightingStrike = Hat_FireLightingStrike
```

You can also ignore just some components of the class, this type of options is very recommended if you have characters with large colliders which is pretty prominent with `NPCs` who speak when you get close.

**Format:**

`YourClass = YourClass->Component0`

`YourClass = YourClass->Component0,Component1,Component2` (etcetera)

```
[Ignore]
Hat_NPC_MoonPenguin_Moon = Hat_NPC_MoonPenguin_Moon->TouchCylinder0
Hat_NPC = Hat_NPC->TouchCylinderComponent0
```
## Don't Attach

Any classes defined under this section will cause the Ping to **not Attach**, usually this is done to avoid some online party bugs, when attaching a ping this causes it to call the Attach event for that target we pinged, which if there's anything that isn't ignoring pings in particular it may cause unexpected interactions.

Usually this is mostly done for official Actors in the game, but if you are making a custom one, you should probably use something like `IsA` to filter out what calls that attachment functions.

```
[DontAttach]
Hat_Platform_Base = Hat_Platform_Base
```
## Strict Map Context

Any map name defined under this section will cause pings to only be inputted in the chat if such thing exist on your end. This is used for space ships where each space ship is personalized based on the player's mods, mostly the players playables scattered around.

```
[StrictMapContext]
hub_spaceship = hub_spaceship
; Some Hub Swapper maps
hubexmap_mcu8_spaceshipex = hubexmap_mcu8_spaceshipex
hubexmap_SpookySpaceship = hubexmap_SpookySpaceship
hubexmap_CamSystem = hubexmap_CamSystem
hubexmap_HolidayHub = hubexmap_HolidayHub
hubexmap_ballparadise_public = hubexmap_ballparadise_public
```

# Setting Keys to None

You only do this if you have a child that is being affected by an already defined parent key in any of the lists, the rule as follows:

When set to none its restoring the original effect of the functionality, e.g a key set to none under **Ignore** means "**DON'T Ignore**", a key set to none under **Mesh** will use **Location** instead of **Hit Location** and so on.

For example `Hat_Platform_Base` is a parent of `Hat_SpringBased` and `Hat_DiveBoard` and we want to maintain the attachment features despite `Hat_Platform_Base` being flagged as "**Don't Attach**", then we simply set the key to these children to "none".

```
[DontAttach]
Hat_Platform_Base = Hat_Platform_Base
Hat_SpringBased = none
Hat_DiveBoard = none
```

By setting those two to none and since they are a child of a "Don't Attach" class which is the `Hat_Platform_Base` the system will realize that its set to `none` therefore it will make sure the ping will attach to those specifically and nothing else.