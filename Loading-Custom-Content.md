You can load content using a package path, this is useful for more different things, currently the only two supported loads are for [[Custom Notification Sounds]] and [Custom Icons](https://github.com/SamiSha99/OnlineCommunication/wiki/Chat#loading-icons-by-package-path).
# Understanding AlwaysLoaded

AlwaysLoaded is a curse but also a blessing, you see A Hat in Time is a very big game and has a lot of content, but most of the content being always ready is bad for the memory and would cause the game to take more time to load, instead the game loads content when its necessary.

For example, in **Subcon Forest** Snatcher is a reoccurring character, so in this chapter whenever the map loaded the game will request to load snatcher as an NPC to be ready, but when you go to Mafia Town or a map where this NPC isn't placed, he gets unloaded from the memory.
## So what does this mean for mods? 

For mods the compiler considers all referenced content as **AlwaysLoaded**, ready to be used when needed which allows us to be able to load those content using a package path.

In this page we will utilize this using a simple trick where files are loaded and ready to be used for whatever reason you want.
# Setup

>[!NOTE]
>This section assumes you have somewhat of an understanding of the Modding tools and Unreal Scripting.

Create an `UC` type file extending `GameMod` and add the following inside it.

```
Class YOUR_FILE_NAME_HERE extends GameMod;

var Array<Surface> Icons;
var Array<SoundCue> Sounds;

defaultproperties
{

}
```

The array `Icons` and `Sounds` will hold all content paths we want to load.

When you add a Texture2D to your content package or make a custom material or a sound, you can right click and then click `copy content path` then in `defaultproperties` we are going to add it as a reference inside Icons if its an icon or Sounds if it is a sound.

```
defaultproperties
{
	Icons.Add(Texture2D'Vanessa_Tag_Content.Textures.crown');
	Sounds.Add(SoundCue'SSExamplePath.ExampleSound');
}
```

And then compile the scripts of the file and done! These files will be alwaysloaded and ready to be used for all your **Online Communication** Modding support needs!