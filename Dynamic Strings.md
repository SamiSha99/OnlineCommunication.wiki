# Localization Referencing

To avoid repetition of the same text, you can reference keys that are already defined using:
```
@{>FILENAME>SECTION>LOCALIZATION_KEY}
```
  
For example the Mafia Boss NPC comes in his human and jar form (`Hat_NPC_MafiaBoss` and `Hat_NPC_MafiaBossJar`), you can set a localization key to a localization reference, by doing the following:

```
Hat_NPC_MafiaBossJar = @{>pings>default>Hat_NPC_MafiaBoss}
```

If that Localization reference is not defined anywhere, it won't input into the chat.
# Colors

Causes parts of the text to use the colors are set in the user's own settings, when those are changed in the config menu, those text will consider the new color type. 

>[!NOTE]
>It is highly recommend to use these when adding mod support as they can highlight content more clearly that is completely personalized based on the user's own set up, while being much easier to manage than using the coloring tags mentioned above.

| Type      | Command                | Note                                                                                                                                      |
| --------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Personal  | @{~PC\|Hat Kid}        | Personal Color, you don't have to use this `[owner]` and `[other]` are hardcoded to get personal color too!                               |
| Enemy     | @{~EC\|Mafia Boss}     | Dangerous enemies, bosses or hazards.                                                                                                     |
| NPC       | @{~NPC\|The Conductor} | None-Playable Characters or those you deem to be talk worthy enough!                                                                      |
| Object    | @{~OC\|Beach Ball}     | Beachball, ice hat panel, breaking crates, looking at birds, touching grass, or casual fluff, etc. They are usually not important at all. |
| Important | @{~IC\|Time Piece}     | Collectibles or objectives (usually) deemed to be too important to ignore.                                                                |
| Location  | @{~LC\|Subcon Forest}  | A location somewhere in time and space.                                                                                                   |
>[!IMPORTANT]
> Usually its better to use `[owner]`/`[other]` instead of the Personal color dynamic variable as it already formats to the instigator's name and **personal color**.