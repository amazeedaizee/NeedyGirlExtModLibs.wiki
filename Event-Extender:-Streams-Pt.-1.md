# Introduction

So you saw all of the streams the game has to offer and you now want to make your own huh? Well, you've come to the right place! The **Event Extender: Streams** section of the wiki focuses on how to make your own streams using superclasses like `ExtStream/ExtActionStream`, and how to apply them to the game by using methods from `StreamExtender.`

This page specifically focuses on what ExtStream and ExtActionStream is. 

# Ext Stream
```cs
    public abstract class ExtStream
```

### Public Properties, Methods, etc.

|Modifier |Type       | Name        | Description |
|-----------|-----------| ----------- | ----------- |
|abstract| string | StreamTitle | The custom stream's title. |
|virtual| string | StartingAnim |The starting animation of a stream. (Default is null)|
|abstract | List\<Playing\> | NowPlaying |The list that sets up the script of your stream, derived from `Playing` structs.|
|abstract | bool | SetCondition() |The function that sets up the conditions of when your stream should play.|
|abstract | void | SetStreamSettings() |A function that sets up any relevant attributes to the stream before it starts (music, effects, etc).|
|abstract | UniTask | AfterStream() |What happens after the stream script (NowPlaying) ends.|

When creating a custom stream using a class, inheriting from `ExtStream` is important, as this is essentially the backbone of your custom streams. 

**StreamTitle**<br/>
When setting the `StreamTitle`, its important to take the other languages in the game into account. Therefore, it's recommended to use `NgoEx.TenTalk(stringId, LanguageType)`, where the `TenCommentMaster.Param's` Id and the `LanguageType` is used to set the title data,
`LanguageType` being `SingletonMonoBehaviour<Settings>.Instance.CurrentLanguage.Value.`

**StartingAnim**<br/>
`StartingAnim` is used to load the name of the specified animation to a cache, especially recommended if KAngel is the first one to talk in a stream. Even though adding this to a stream is optional, including it is highly recommended.

**NowPlaying**<br/>
Think of `NowPlaying` as a screenplay being read out loud to you in the game. In here this is where all the dialogue, sound effects, border effects, and more go in a stream, represented by objects derived from `Playing`. More information regarding how do this is in the **PlayingList** section of this page.

**SetCondition()**<br/>
Basically works the same way as in `NgoExtEvent.` If the condition returns true when read in some methods from `StreamExtender`, the stream would play. `SetCondition()` will not be read in the `StartCustomStream()` method.

**SetStreamSettings()**<br/>
A method where you can set attributes like any music or effects that would play before the stream starts. <br/>
You can also set attributes by accessing the Live class through using Singletons, and by using methods from the `StreamSettings` class inside `SetStreamSettings().`

**AfterStream()**<br/>
What happens after the stream script ends. (when the last `Playing` object has been called in `NowPlaying`)
The stream window doesn't close automatically, so you would have to place `EndCustomStream()` in `AfterStream()`, if you want the stream window to close automatically.

### Example 

I want to make a custom stream that has 

# Ext Action Stream
```cs
    public abstract class ExtActionStream : ExtStream
```

### **Public Properties, Methods, etc.**

|Modifier |Type       | Name        | Description |
|-----------|-----------| ----------- | ----------- |
|abstract| string | Id | The custom action stream's Id, for adding the stream to the Action History. |
|abstract |AlphaTypeToData| LabelData|Label information about the stream including the action to get the stream idea.|
|abstract| TweetType | TweetResult |The Tweet that will show up at the end of the stream.|
|virtual |EgosaMaster.Param| SearchResult |The search result that shows up related to this stream when doing Vanity Search (default is null)|
|virtual | CmdMaster.Param | CommandResult  |The stat changes that happen after the stream is finished (default is null)|

**Also inherits properties, methods, etc, from ExtStream.**

> Note: ExtActionStream is experimental. Some more testing has to be done regarding how it works in the game.

While this plugin doesn't support adding in new stream topics, it does support adding in variations to existing ones. Enter in `ExtActionStream`, the class that deals with replacing said streams. (and by streams, I mean the normal streams you can choose to watch every night, not streams related to events.)<br/>

Just have your class inherit from `ExtActionStream`, if you want to replace one of the normal streams with your own. `ExtActionStream` inherits from `ExtStream`, which means that you also have to add the required properties and methods from `ExtStream` as well.<br/>

**Id**<br/>
The `Id` in `ExtActionStream` is just an easy reference for the game to add it into the game's Action History, a list that the game uses for things like knowing what last search result to show during Vanity Search.<br/>
<br/>
_Okay but why does Id exist if StreamTitle is a thing?_<br/>
<br/>
`StreamTitle` is literally just the title of the stream, where it's possible for the stream title to change based on the current set language (if `NgoEx.TenTalk(stringId, LanguageType)` is set for `StreamTitle`). `Id` is meant to log the stream into the Action History, so the `Id` can't change. Therefore using a set string for `Id` is strongly recommended.<br/>

**HintData**<br/>
This shows information about a stream (the topic, level, and title), and also shows which action in the game would give you the stream idea. It doesn't look like it at first, but this is the main data you would use to replace a normal stream.<br/>
<br/>
To first understand `HintData` we must first understand how `AlphaTypeToData` works. Here is a general outline of the class:
|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|string|NetaGenreJP|The main topic of the stream in Japanese.|
|string|NetaNameJP|The name of the stream in Japanese.|
|string|NetaGenreEN|The main topic of the stream in English.|
|string|NetaNameEN|The name of the stream in English.|
|string|NetaGenreCN|The main topic of the stream in Simplified Chinese.|
|string|NetaNameCN|The name of the stream in Simplified Chinese.|
|string|NetaGenreKO|The main topic of the stream in Korean.|
|string|NetaNameKO|The name of the stream in Korean.|
|string|NetaGenreTW|The main topic of the stream in Traditional Chinese.|
|string|NetaNameTW|The name of the stream in Traditional Chinese.|
|ActionType|getJouken|The action that will give you the stream idea.|
|AlphaType|NetaType|The main topic of the stream.|
|int|level|The current stream level. (1 = Normal, 2 = Bronze, 3 = Silver, 4 = Gold, 5 = Rainbow)|

Most of what makes up the class is just the name of the topic and the name of the stream itself in different languages. However, there are three fields that are really important here: <br/>

`getJouken` is the main action that gives you the idea of a stream. You know that little exclamation mark on Play Game where, if you do that action, the game gives you the Lets Play 1 stream if you haven't unlocked it yet? That's what `getJouken` is.<br/>

`NetaType` and `level` relates to the type of stream that's unlocked with that same topic and level. With these fields, you would specify what kind of stream you want to replace. For instance, if you want to replace Conspiracy Theories 1 with your own version of it, in `HintData`, your NetaType should be `AlphaType.Imbouron`, and your level should be 1.<br/>

**TweetResult**<br/>
This is basically the tweet KAngel tweets out after she streams. If you also have the TextExtender plugin, you can place your own tweet by using `ExtTextExtender.GetUniqueIdNum<TweetType>(yourTweetId).`

Though KAngel sometimes tweets out more than once after a stream, you can unfortunately only do it once in this plugin (for now at least).

**SearchResult**<br/>
The search result that appears if your custom normal stream is the last stream you did when doing Vanity Search. This property is set to virtual in case you already have a specific search result set to your stream using the TextExtender plugin with your list of `EgosaMaster.Param's`. If this property is not filled, the search result will appear empty when doing Vanity Search.<br/>

More info on `EgosaMaster.Param` is in the `TextExtender: Search Results` page. Though to summarize, to set an EgosaMaster.Param to your custom normal stream, your `Type` in the param should be `haisin`, and your `Jouken` should be `_` + your `ExtActionStream Id`.

**CommandResult**<br/>
The stat changes that are applied to the Task Manager and to any streaming bonuses when your stream ends. If this is left empty, the game will just apply any default stat changes based on your stream topic and level.

To understand CommandResult, we must also understand how CmdMaster.Param works. Here is the general outline of the class:

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|string|ParentAct|The main parent of the current action.|
|string|Id|The Id of the current action.|
|string|LabelJp|The name of the current action in Japanese.|
|string|LabelEn|The name of the current action in English.|
|string|LabelCn|The name of the current action in Simplified Chinese.|
|string|LabelKo|The name of the current action in Korean.|
|string|LabelTw|The name of the current action in Traditional Chinese.|
|string|DescJp|The description of the current action in Japanese.|
|string|DescEn|The description of the current action in English.|
|string|DescCn|The description of the current action in Simplified Chinese.|
|string|DescKo|The description of the current action in Korean|
|string|DescTw|The description of the current action in Traditional Chinese.|
|int|PassingTime|How much time has passed after an action happens (i.e, if 2, time passes from Noon to Night, if 1, Noon to Dusk, etc)|
|int|FollowerDelta|The base follower multiplier associated with the current action.|
|int|StressDelta|How much Stress is added after the current action.|
|int|YamiDelta|How much Mental Darkness is added after the current action.|
|int|FavorDelta|How much Affection is added after the current action.|
|int|OkusuriCount|How much Impact is added after the current action.|
|int|OirokeCount|How much Experience is added after the current action.|
|int|SNS|How much Pre-Stream Alert is added after the current action.|
|int|GameCount|How much Gamer Girl is added after the current action.|
|int|CinePhillCount|How much Cinephile is added after the current action.|
|int|ShabekuriCount|How much Communication is added after the current action.|
|int|Harumagedo|How much Rabbit Hole is added after the current action.|

_There's also some other public fields such as AttentionDelta, but those aren't used in the game at all so let's not worry about them for now._

As you can see, there's a lot to uncover. 

With `ParentAct`, it should always be "Haishin", since the action being done is a stream. This also helps when applying Internet Angel 5's effect of zero stress on streaming.<br/>
<br/>
With the `Id` (different for the `ExtActionStream's` `Id`), the game determines what stream bonuses should be applied when calculating new followers, based on the name of the CmdMaster.Param's Id. For instance, the Id for the ASMR 5 stream is, literally, `ASMR_5`, so the game knows that this specific stream should apply the Experience bonus when calculating new followers.<br/>
Luckily in `ExtActionStream`, you don't have to name your `Id` to something specific. Even better, you aren't limited to just one stream bonus! You can also add additional symbols (or only symbols, doesn't matter where) to the `CmdMaster.Param's` `Id`, each one representing a specific stream bonus:

|Symbol     | Stream Bonus | 
|-----------| ----------- | 
|`!`|Impact | 
|`@`|Gamer Girl | 
|`#`|Cinephile | 
|`$`|Experience | 

Just... make sure not to put too much bonuses on one stream (this is to avoid cluttering in too much info when you hover over a stream label. Same goes for changing too many stats at once in one stream, and etc.)



