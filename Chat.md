The chat is a key element of this mod, whenever an action occurs, it gets added into the chat as text/icons to communicate that to others. Whether its an emote, a ping or an announcement.

> [!IMPORTANT]
> All chat messages are localization keys, you cannot input into the chat without one, no exceptions, no key = no communication.

Two important files:
1) `pings.int` - Contains all ping related localizations, pings keys are specified by a Class of an "Actor" that can be found in the world.
2) `announcements.int` - Contains all announcement related localizations, these happen when some criteria is met such as grabbing a Time Piece or beating a contract (main or full clear).

Because each player has a set of different amount of mods installed, some messages will not be printed, this will be prominent with ping related communication if they ping a class that their key isn't defined in "ping.int".
# Owner

Is a hardcoded key that represents the player during interactions, Owner is responsible for the action that occurred and they can be you, your local partner or an online user. 

`[owner]` is the equivalent of `@{#STEAMID_SUBID}` which is used by mod to be swapped with a readable and colorful name. If you want to add the player into the message, this is the key. It's easy and handles everything for you.

In the code there's also `[other]` which works similarly to `[owner]` but this represents a bystander of this interaction, it's very little used but its something to keep in mind, for example when someone emotes "BOOP!" close to another player, this gets sent to everyone:
```
[owner] to [other$:] BOOP!
// Example
Hat Kid to Bow Kid: BOOP!
```

`SUBID` is either `0` or `1`, when its `1` then the name inputted will show `(2)` next to it show that this is a Co-Op partner's action.

You can also append additional text using `$` and `@` where the latter adds a space, this is exclusive to `[owner]` and `[other]` and is mostly to improve formatting:
```
[owner$:] => SamiSha:
[owner@the Creator] => SamiSha the Creator
```
# Coloring

You can color your text! Here's the most essential ones:

| Type        | Example                                     | Note                                                                                           |
| ----------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Color Names | [color=Red]This is red![/color]             | Looks up the color in a 32~ color definitions (mostly flat colors with some unique ones)       |
| Hex Code    | [Color=#FF0000]Red but in hex code![/color] | This is more recommended than the previous one as it supports all the 16777216 possible colors |
## Dynamic Colors

*See: [[Dynamic Strings#Colors]].*

Using [[Dynamic Strings|dynamic variables]] which causes parts of the text to use the colors are set in the user's own settings, when those are changed in the config menu, those text will consider the new color type. 

>[!NOTE]
>It is highly recommend to use these when adding mod support as they can highlight content more clearly that is completely personalized based on the user's own set up, while being much easier to manage than using the coloring tags mentioned above.

| Type      | Command                | Note                                                                                                                                      |
| --------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Personal  | @{~PC\|Hat Kid}        | Personal Color, `[owner]` and `[other]` are hardcoded to get personal color too!                                                          |
| Enemy     | @{~EC\|Mafia Boss}     | Dangerous enemies, bosses or hazards.                                                                                                     |
| NPC       | @{~NPC\|The Conductor} | None-Playable Characters or those you deem to be talk worthy enough!                                                                      |
| Object    | @{~OC\|Beach Ball}     | Beachball, ice hat panel, breaking crates, looking at birds, touching grass, or casual fluff, etc. They are usually not important at all. |
| Important | @{~IC\|Time Piece}     | Collectibles or objectives (usually) deemed to be too important to ignore.                                                                |
| Location  | @{~LC\|Subcon Forest}  | A location somewhere in time and space.                                                                                                   |
>[!IMPORTANT]
> Usually its better to use `[owner]`/`[other]` instead of the Personal color dynamic variable as it already formats to the instigator's name and **personal color**.
# Icons

You can add textures/materials/surfaces as icons to render with the text.
Formula:
```
[icon=TimePiece]
```

Each icon can have a small description, it is recommended to make the description short, at least 2 words. This is similar to the "friends" counter found on some emotes.

```
[icon=coin|Tokens: 20]
```

## List of Predefined Icons

All of these icons are loaded by default and have a shortcut for them.

| Index | Name                         | Command                    | Note              |
| ----- | ---------------------------- | -------------------------- | ----------------- |
| 0     | Time Piece                   | `[icon=timepiece]`         | `-`               |
| 1     | Rift Ball                    | `[icon=ticket_gold]`       | `-`               |
| 2     | Ticket Gold                  | `[icon=ticket_gold]`       | `-`               |
| 3     | Ticket Red                   | `[icon=ticket_red]`        | `-`               |
| 4     | Ticket Green                 | `[icon=ticket_green]`      | `-`               |
| 5     | Ticket Blue                  | `[icon=ticket_blue]`       | `-`               |
| 6     | Fire                         | `[icon=fire]`              | `-`               |
| 7     | Water                        | `[icon=water]`             | `-`               |
| 8     | The Conductor Token          | `[icon=token_conductor]`   | `-`               |
| 9     | DJ Groves Token              | `[icon=token_dj]`          | `-`               |
| 10    | Key                          | `[icon=key]`               | `-`               |
| 11    | Roulette Token               | `[icon=coin]`              | `-`               |
| 12    | Cannon                       | `[icon=cannon]`            | `-`               |
| 13    | Yarn                         | `[icon=yarn]`              | Default Yarn      |
| 14    | Yarn Sprint                  | `[icon=yarn_sprint]`       | `-`               |
| 15    | Yarn Brew                    | `[icon=yarn_brew]`         | `-`               |
| 16    | Yarn Ice                     | `[icon=yarn_ice]`          | `-`               |
| 17    | Yarn Dweller                 | `[icon=yarn_dweller]`      | `-`               |
| 18    | Yarn Timestop                | `[icon=yarn_timestop]`     | `-`               |
| 19    | Pon                          | `[icon=pon]`               | `-`               |
| 20    | Treasure Pon                 | `[icon=treasure_pon]`      | `-`               |
| 21    | Health Pon                   | `[icon=health_pon]`        | `-`               |
| 22    | Power Pon                    | `[icon=power_pon]`         | `-`               |
| 23    | Heart                        | `[icon=heart]`             | A simple heart.   |
| 24    | Connection Failed            | `[icon=connection_failed]` | ???               |
| 25    | Death Wish                   | `[icon=dw]`                | `-`               |
| 26    | Death Wish Full Clear        | `[icon=dw_gold]`           | `-`               |
| 27    | Death Wish Locked            | `[icon=dw_empty]`          | `-`               |
| 28    | Death Wish Candle            | `[icon=dw_passive]`        | `-`               |
| 29    | Death Wish Candle Full Clear | `[icon=dw_passive_gold]`   | `-`               |
| 30    | Crown                        | `[icon=crown]`             | Vanessa's Curse   |
| 31    | Soul                         | `[icon=soul]`              | Vanessa's Curse   |
| 32    | Metro Card Yellow            | `[icon=metro_yellow]`      | `-`               |
| 33    | Metro Card Green             | `[icon=metro_green]`       | `-`               |
| 34    | Metro Card Blue              | `[icon=metro_blue]`        | `-`               |
| 35    | Metro Card Pink              | `[icon=metro_pink]`        | `-`               |
| 36    | Timepiece Shard              | `[icon=shard]`             | `-`               |
| 37    | Storybooks                   | `[icon=storybook]`         | From Purple Rifts |

## Loading Icons by Package Path

***See: [[Loading Custom Content]]***

Loading icons are used for chats, this type of thing is done by references the pathway to the icon you want to load into the message.

They accept Texture2D, Surfaces and Materials as reference.

Format:
```
[icon=CONTENT_PACKAGE_NAME.CONTENT_NAME]
```

On in case of the content being involved in grouping:
```
[icon=CONTENT_PACKAGE_NAME.GROUP_NAME.CONTENT_NAME]
; Example
[icon=Vanessa_Tag_Content.Textures.crown]
```
  
