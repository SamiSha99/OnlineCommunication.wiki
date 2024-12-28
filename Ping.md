Focuses on pinging point of interest and communicate that to others. Pings are very complex and contain many possible localizations that can be capitalized upon in different scenarios. They represent a simple way to make it easier for players to communicate what they want others to focus upon, without themselves saying it through a message.

Want to beat bad guys? Collect a time piece? Go somewhere? Grab a beach ball? The possibilities are endless, by default a huge majority of the content is localized in the sense that the one who is pinging ***want*** to do such task, but sometimes ***not*** always the case, for example Hazards aren't something to ***want*** but to ***warn*** so pings are the ***instigator's desire***, how people react to is up to them, but what people know is what the pinger wants to do.
# Making a Ping

Create `pings.int` inside a folder path of `Localization\INT` where `INT` is also the language support of this, see [[Translation Support]].

Inside it you need to add the key of a class Actor you want to localize, without a key there's no localization. Say in this example we have an actor called `SS_MyAwesomeActor` then it would look like this:
```
[default]
SS_MyAwesomeActor = [owner] wants to use My Awesome Actor!
```

Whenever we ping this actor it will print this message, `[owner]` is the instigator and so it will be replaced with the player's name turning the message into `YOUR_NAME wants to use My Awesome Actor!`. 
# Identifying a Ping

The most powerful part of Pings is the usage of **hierarchy** where they check the class that was pinged as the **base key** and then continue with each consecutive **parent** until **Actor** is reached. Meaning you can support multiple classes at once if they all inherit the same key parent.

This is used for example by official mod to localize `Hat_Enemy` which results that if a new custom enemy is made and is not defined it will use a localization based on the fact its a parent of this class.
```
Hat_Enemy = [owner] wants to attack the @{~EC|Enemy}!
```

But if say we have an enemy class called `SS_MyAwesomeEnemy` and localize it will use that localization first instead of their parent.
```
SS_MyAwesomeEnemy = [owner] wants to attack the @{~EC|Awesome Enemy I made}!
```

Normally you don't have to worry about defining parents as long as you aren't making complex mods, but if say you are fighting against `AlwaysLoaded` which is holy almighty bane of any A Hat in Time Modder, then yes you should be concerned, a lot, you know what they say:

> *“Crashes and bugs may be pain, but it’s **Alwaysloaded** that will drive you insane„*
> *-Modding Community*

Overall, this hierarchy type of identification is powerful and automatic and can make localizing entities much easier without concerns of writing code.
# Sections and How to Use Them

Part of localizations is `Sections`, normally in A Hat in Time its used to make localization much more ordered, but in this mod, we are using with a function, sections are instead game states depending on options the player has enabled, from death wish contracts, current map, to even current act.

Normally if you want to use the general support, specifying sections as `[default]` is all that is necessary, but if you want to change the text based on the act or map you are in, then please continue reading below about their priorities .

Pings are ordered into sections using `[section_name]`, sections have priorities depending on the current state of the game:

> [!Note]
> The sections below are ordered in how they are prioritized, with Deathwish Candle Class being the highest to Default being the lowest.

| Section Types          | Example                                          |
| ---------------------- | ------------------------------------------------ |
| Deathwish Candle Class | `[Hat_SnatcherContract_DeathWish_KillEverybody]` |
| Deathwish Class        | `[Hat_SnatcherContract_DeathWish_PonFrenzy]`     |
| Map_Act                | `[themoon_5]`                                    |
| Map                    | `[themoon]`                                      |
| Default                | `[default]`                                      |
If none of these are defined, then the key will never be printed and cannot be used, no key = no localization = no text.

Say we have these two keys in two separate sections.
```
[themoon_5]
Hat_TimeObject_Base = [owner] wants to collect the @{~IC|Parade Surprise}!

[default]
Hat_TimeObject_Base = [owner] wants to collect the @{~IC|Time Piece}!
```

The section `[themoon_5]` is a `[Map_Act]` section type which will only run in Act 5 of Dead Bird Studio "The Big Parade" but if this criteria isn't met, then it will use the `[default]`.

# Keys with ID

> [!Caution]
> Although a nice thing to add it's really not recommended if the class type is something that can be spawned frequently, like a pon or health pon that spawns from enemies. Keep this to things that are relevant on the map.

Keys can also be defined with an ID next to them, this makes it that if this target you pinged have that number specifically, it will use such key instead of the class key.

As an example, this key targets the main chair in the spaceship lobby which its ID is 3.
```
[hub_spaceship]
Hat_Bench_SpaceshipChair_3 = [owner] wants to drive the @{~IC|spaceship} and return @{~LC|home}!
```

If not, it will check the class key, which hopefully its specified.

In mods, this ID shifts a lot, sometimes it might change entirely but after being cooked, this ID number remains the same and it never changes in any circumstances.

# [DISABLED] Argument

Setting a localization key such as the following:
```
[my_map_file_name]
my_key = [DISABLED]
```

Will avoid this key from being printed into the chat, this is useful when are faced with things that doesn't make sense to be written or used differently in the following map, I heavily discourage using this in `[default]` section though!