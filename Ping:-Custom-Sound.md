>[!IMPORTANT]
*See also: [[Loading Custom Content]].*

Similar to [[Ping: Custom Functionality]], this focuses on customizing sounds for a pinged target.

Create a file called `pings_sound.int` inside `Localization/INT`.

Inside the same rules for [[Ping]] apply here, including section rules and ID. The only exception is that you are required to at least specify `_l1` into the key, if you don't it won't override the current notification sound with this custom one:

```
[hub_spaceship]

; Let's go gambling!
StaticMeshActor_901_l1 = SoundCue'SS_PingSystem_Content.gambling_cue'
StaticMeshActor_1495_l1 = SoundCue'SS_PingSystem_Content.gambling_cue'
```

These two meshes are the slot machine in the spaceship where players can use tokens to get random loot. When pinged they will play the specified sound above "Let's go gambling!".

# Desperation Levels

You can specify different sounds to play depending on the desperation level, this happens when players excessively spam. By default everyone starts at Level 1 and caps at Level 3. The key differentiators are `_l1`, `_l2` and `_l3`.

```
[hub_spaceship]

; Let's go gambling!
StaticMeshActor_901_l1 = SoundCue'SS_PingSystem_Content.gambling_cue'
StaticMeshActor_1495_l1 = SoundCue'SS_PingSystem_Content.gambling_cue'

; Ah dang it!
StaticMeshActor_901_l2 = SoundCue'SS_PingSystem_Content.ah_dang_it_cue'
StaticMeshActor_1495_l2 = SoundCue'SS_PingSystem_Content.ah_dang_it_cue'
StaticMeshActor_901_l3 = SoundCue'SS_PingSystem_Content.ah_dang_it_cue'
StaticMeshActor_1495_l3 = SoundCue'SS_PingSystem_Content.ah_dang_it_cue'
```