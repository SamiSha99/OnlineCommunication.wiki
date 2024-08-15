>[!NOTE]
>Translations are the responsibility of the Modder even if the main mod gets changes. This mod will try its best to document localization changes whenever it happens. See the commit page in the localization files for compares between changes that occured.

Localization in A Hat in Time is handled very well, when you load the game, all localization related are loaded and ready to be used whenever a request occurs, and when changing to a new language that language gets loaded too.

# Pro Tip

Enable Debug Mode will print the Localization string into the chat for you locally (no one can see it), either go to Config Menu Expanded Config Menu and go to the Help by clicking the `[?]` icon and then checkmark `Toggle Debugging`

This will be helpful in localizing faster, as it prints the string pathway of what the mod was trying to get the localize for.

Example:

![](https://i.imgur.com/zFITUdZ.png)

The former line is a failed localization while the latter line is a successful localization. Localization Error can be read as follows: 
```
?LANGUAGE_CODE?FILE.SECTION.KEY? 

// or rarely

?LANGUAGE_CODE?PATH_TO/FILE.SECTION.KEY?
```
Doing so, will help place the localization key in the correct place without going through a lot of hassle.

# Understanding Language Packs
In this mod there's multiple files that can be localized all of them can be found in [Localization/INT](https://github.com/SamiSha99/OnlineCommunication/tree/main/Localization/INT), all of the files in there except [pings_options.int](https://github.com/SamiSha99/OnlineCommunication/blob/main/Localization/INT/pings_options.int) can be translated to an official or a modded language.

INT is short term for International which is also English, it represents the default language of the game and fallback in case other languages aren't localized in some areas.

When it comes to other languages, they are represented by a different code name:

| Language Name | Language Code |
| ------------- | ------------- |
| English       | `INT`          |
| German        | `DEU`          |
| Spanish       | `ESN`          |
| French        | `FRA`          |
| Italian       | `ITA`          |
| Portuguese    | `PTB`          |
| Korean        | `KOR`          |
| Japanese      | `JPN`          |
| Chinese       | `CHN`          |

These Language Codes are the identifier that is used when localizing and they are important when it comes to the next section

# Creating a Language Pack

To create a language pack for a different language:

1) In your mod folder create a Folder named `Localization`
2) Make a folder in Localization named after the language's code, e.g. if you want to support Spanish you need to name the folder `ESN`.
3) Copy everything except [pings_options.int](https://github.com/SamiSha99/OnlineCommunication/blob/main/Localization/INT/pings_options.int)
4) Rename each file type `.int` to the language code you want to translate **in lowercase**, e.g. in Spanish, `.int` -> `.esn`

In the end, this is how it suppose to look like:

![](https://i.imgur.com/ogujY0H.png)

Now all you have to do is replace each key's text with the corresponding language you want to support such in this example, Spanish, see [[Chat]] and [[Dynamic Strings]] for some insight on some of the text inside those files and tricks.

# Fallbacks and Errors

Assuming the language is French, FRA folder but the key related to that is not added yet, in that case, if the English version is supported, A Hat in Time will always fallback to that, but if its not supported at all it would be a localization error, this will never print into the chat as its already handled with the exception where Debug Mode is enabled.