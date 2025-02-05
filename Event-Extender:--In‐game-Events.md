In-game events in Needy Girl Overdose / Needy Streamer Overload are essentially what makes up most of the gameplay. That moment when Ame forces you to Go Out? That ending where she spams "I love you!" in your messages and on the screen? Those are what events are.

If you're focused on creating endings, this is the page where you'd learn how to create your own custom event for that ending. However, this section does not focus on ending names, ending flags, etc. If you haven't already, head to the **Event Extender: Endings** page for some info regarding finalizing your custom endings after creating your ending event (if you haven't already).


# NgoEvent

```cs
	public class NgoEvent
```

`NgoEvent` is what all event objects inherit from in the game.

There are two functions/methods to specifically focus on here:

| Accessor | Modifiers     | Type    | Name                                                      | Description                                                                           |
| -------- | ------------- | ------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| public   | virtual async | UniTask | startEvent(CancellationToken cancellationToken = default) | The event itself. base.startEvent(cancellationToken) signifies the start of an event. |
| public   | n/a           | void    | endEvent()                                                | Signifies the end of an event.                                                        |

### Important Functions

#### startEvent(CancellationToken cancellationToken = default)

```cs
public override async UniTask startEvent(CancellationToken cancellationToken = default)
```

**Parameters**

| Type       | Name        | Description |
|-----------| ----------- | ----------- |
| CancellationToken  | cancellationToken | The event's CancellationToken. (default is the default CancellationToken) |

`startEvent(cancellationToken)` is *the* most important method in your `NgoExtEvent`. You **_have_** to place this in, otherwise your event will not work.

In addition, before you place anything in your `startEvent(cancellationToken)` , you have to call the base method first, like so:

```cs
public override async UniTask startEvent(CancellationToken cancellationToken = default)
{
	base.startEvent(cancellationToken);
	// the rest
}
```

After that, you can edit your event however you want, though when you're done...

#### endEvent()

```cs
public void endEvent()
```

...you should use `endEvent()` to let the game know that the event has ended. After you place whatever methods or fields you want in `startEvent(cancellationToken)` , place `endEvent()`... at the end of your `startEvent(cancellationToken)` method:

```cs
public override async UniTask startEvent(CancellationToken cancellationToken = default)
{
	base.startEvent(cancellationToken);
	// your event things and other stuff
	endEvent();
}
```

### Other Functions in NgoEvent

`startEvent(cancellationToken)` and `endEvent()` are the two methods you have to use when creating your event, though luckily, there are other methods (and a field), that you can use in addition to your event. I won't go into too much detail regarding them since including them is optional, though they are handy regardless:

|Accessor |Modifiers |Type       | Name        | Description |
|---------|-----------|-----------| ----------- | ----------- |
|public|static async | UniTask | DelaySkippable(int delay_ms)| Starts a timer in milliseconds that delays the next method in the event until it ends: when either the timer runs out or when the mouse is clicked at any point. |
|protected|async | UniTask | GoOut()| Starts a small event where Ame leaves the Webcam view, with the train animation playing after. |
|protected|async | UniTask | NadeNade(Action eventAfter) | Starts a prompt where Ame wants you to headpat her. |
|public|N/A | CompositeDisposable | compositeDisposable | A CompositeDisposable used to dispose subscribed events. |

#### DelaySkippable(int delay_ms)

```cs
public static async UniTask DelaySkippable(int delay_ms)
```

**Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|int  | delay_ms | The number of milliseconds the next method in the event is delayed for.  |

Sometimes there's a point in your custom event where you don't want anything to happen after some time, or when the game detects player input (specifically a mouse click). This method offers you the option to do exactly that. Make sure to `await` the method.

If you don't want to input just numbers, you can use some fields from the `Constants` class: `Constants.SLOW`, `Constants.MIDDLE`, and `Constants.FAST`, as arguments for **delay_ms**. 

#### GoOut()

```cs
protected async UniTask GoOut()
```

If you want to do a custom event where Ame goes out somewhere like in the MV event where she records the music video, you can use `GoOut()`. Note that this is different from Ame forcing you to choose a location to Go Out to. `GoOut()` just plays Ame leaving her webcam view, while the train animation plays after. For extra immersion, make sure to place `AddTimePassingNotifier(2)` method from the game's `NotificationManager` class before the event ends.

#### NadeNade(Action eventAfter)

```cs
protected async UniTask NadeNade(Action eventAfter)
```

**Parameters**

| Type       | Name        | Description |
|-----------| ----------- | ----------- |
| Action | eventAfter | The delegate that happens after Ame's head is patted three times. |

If you want to do an event where Ame wants to be headpatted, this is the method for you. Just make sure to add the delegate method that happens after in the **eventAfter** argument.

#### compositeDisposable

```cs
public CompositeDisposable compositeDisposable;
```

The game sometimes utilizes Reactive Extensions (Rx) when doing events (specifically using Rx focused on Unity. Unity plugin can be found [here](https://github.com/neuecc/UniRx))

Here's an example of how the game uses this (based on my limited understanding of Rx, so I might get some things wrong! If so, sorry about that, still trying to learn stuff myself):

```cs
(from v in SingletonMonoBehaviour<StatusManager>.Instance.GetStatusObservable
(StatusType.DayPart)                
	where v == 3                
	select v).Subscribe(async delegate(int _)            
	{                
		AnEvent(); 
		           
	}).AddTo(compositeDisposable);
```

Basically what's happening here is that the game is getting a reference to the observable of the current time of day (`StatusType.DayPart`),  which is represented as a `ReactiveProperty<int>`, which itself inherits from `IObservable<T>` (and other things).  

The game then subscribes to an event that only happens when the observable sees the time of day change to Midnight (`v == 3`). After, it then adds the disposable associated with the subscription to the current event's `CompositeDisposable`. (so that it doesn't subscribe more than once if the same conditions are met in the future.) 

The `CompositeDisposable` clears itself every time an event ends.

As you can see, I'm not that much of an expert on this subject, so I'll just let this [page](https://github.com/neuecc/UniRx#observable-lifecycle-management) explain what to do with `compositeDisposable`, if you're familar with Rx.

# NgoExtEvent

```cs
public abstract class NgoExtEvent : NgoEvent
```


In case you want to make events with conditions, you have the `NgoExtEvent` class. `NgoExtEvent` inherits from `NgoEvent`, so it has access to all of its methods like `startEvent`, which is where your custom event will be written.

## Public Properties, Methods, etc.

|Modifier |Type       | Name        | Description |
|-----------|-----------| ----------- | ----------- |
|virtual | string | Id | The name of the custom event. |
|abstract | bool | SetCondition() | A function that sets the condition of the event, runs if returns true. |


The `Id` string is optional; however it is required for the `Id` to not be null if your event is for replacing a Random Day Event. (more info on that can be from in the **SetRandomDayExtEvent()** section of this page.)

`SetCondition` is useful if you want your event to only happen if your condition returns true. Some methods however don't read from `SetCondition`, so keep that in mind (well... actually it's only one method, but still).


## Example

stub

# Event Extender

This manager focuses on custom events created using classes that inherit from NgoExtEvent. 

## Important Public Methods

### StartCustomEvent()

This method automatically starts a custom event. (well... technically any event can run since the argument accepts a regular NgoEvent type.) NgoExtEvents you have can also be used here since that class inherits from NgoEvent, so `SetConditions` aren't read when using this method.

**StartCustomEvent\<T\>()**

```cs
public static void StartCustomEvent<T>()
```

| Type         | Name                | Description |
| ------------ | ------------------- | ----------- |
| T (NgoEvent) | The event to start. |             |


**StartCustomEvent(NgoEvent ngoEvent)**

```cs
public static void StartCustomEvent(NgoEvent ngoEvent)
```

**Type Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|NgoEvent| replacement | The event to start. |

### HijackOriginalEvent()

Probably one of the more powerful methods in this class. The method allows you to replace a queued original event from the game with your own. It's especially useful if you want to do things like creating alternate versions of endings, or even replace an ending with your own. Below are the various declarations the function has:

**HijackOriginalEvent\<T, ExT\>()**

```cs
public static void HijackOriginalEvent<T, ExT>()

```

**Type Parameters**
    
| Name     | Description |
| ----------- | ----------- |
| T (NgoEvent)     | The event to replace. |
| ExT (NgoExtEvent)  | The event that will be loaded instead. |


**HijackOriginalEvent\<T\>(NgoExtEvent replacement)**

```cs
public static void HijackOriginalEvent<T>(NgoExtEvent replacement)
```

**Type Parameters**

| Name        | Description |
| ----------- | ----------- |
| T (NgoEvent)| The event to replace. |

**Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|NgoExtEvent| replacement | The event that will be loaded instead. |


**HijackOriginalEvent(NgoEvent original, NgoExtEvent replacement)**
```cs
public static void HijackOriginalEvent(NgoEvent original, NgoExtEvent replacement)
```

**Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|NgoEvent  | original | The event to replace. |
|NgoExtEvent| replacement | The event that will be loaded instead. |


**HijackOriginalEvent\<T\>(List\<NgoExtEvent\> replacements)**

```cs
public static void HijackOriginalEvent<T>(List<NgoExtEvent> replacements)
```

**Type Parameters**

| Name        | Description |
| ----------- | ----------- |
| T (NgoEvent)| The event to replace. |


**Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|List\<NgoExtEvent\>| replacements | The events that will be loaded instead. |


**HijackOriginalEvent(NgoEvent original, List\<NgoExtEvent\> replacements)**

```cs
public static void HijackOriginalEvent(NgoEvent original, List<NgoExtEvent> replacements)
```

**Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|NgoEvent| original | The event to replace. |
|List\<NgoExtEvent\>| replacements | The events that will be loaded instead. |



##### Example

Let's say you wanted to replace a specific ending in the game with your own. For instance, Nerdy Girl Overload. You only want your ending to happen when you have 1 million followers or more. Here's how you would format your custom event:

```cs
    public class MyEnding : NgoExtEvent
    {
       public override bool SetCondition()
       {
             if (SingletonMonoBehaviour<StatusManager>.Instance.GetStatus(StatusType.Follower) >= 1000000)
             {
                 return true;
             }
             return false;
       };

       public override async UniTask startEvent()
       {
          //your event
       };
    }
```
...and here's how you would use `HijackOriginalEvent` to replace that ending with your own:
```cs
HijackOriginalEvent<Ending_Yarisute, MyEnding>();
```

Note: `Ending_Yarisute` is the class that represents Nerdy Girl Overload.

### SetRandomDayExtEvent()

**SetRandomDayExtEvents(List\<NgoExtEvent\> extEventList)**

```cs
public static void SetRandomDayExtEvents(List<NgoExtEvent> extEventList)
```

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|List\<NgoExtEvent\>| extEventList | The list of custom random day events to load. |

This method allows you to add custom Random Day Events to the game. (The events that happen at the start of day that's not fixed/milestone.) 
Make sure these events have `Id's` on them, as that is what the plugin uses to add them to the game's Event History.

If you want your custom random day event to have a chance to appear during a specific stat range, their `Id` has to end in specific characters:

|EndsWith   | Condition   |
|-----------| ----------- | 
|`_FH`      | 500k or more Followers |
|`_FL`      | Less than 100k Followers |
|`_DH`      | 60 or more Darkness |
|`_DL`      | Less than 40 Darkness |
|`_LH`      | 60 or more Affection |
|`_LL`      | Less than 20 Affection |
|`_SH`      | 60 or more Stress  |
|`_SL`      | Less than 20 Stress |
|None of the above      | none of the other conditions listed on the table has been met. (or if there's 4 or less events available from the listed conditions) |

In addition to the table, you can add extra conditions to your event by using `SetCondition`. Just make sure they fulfill the primary conditions first from the table listed. If you don't want to add any extra conditions to your event, you can just make your `SetCondition` always return true.


### SetSpecial(Time)ExtEvent()

These methods adds custom special events to the game. When these events happen depends on what version of the method you use, and your `SetCondition`. Other fixed/milestone events take priority over yours, so this method is more for events with very unique conditions. If you want to replace a specific event, use `HijackOriginalEvent` instead.

**SetSpecialDayExtEvent(List\<NgoExtEvent\> extEventList)**
```cs
public static void SetSpecialDayExtEvent(List<NgoExtEvent> extEventList)
```
**SetSpecialNightExtEvent(List\<NgoExtEvent\> extEventList)**
```cs
public static void SetSpecialDayExtEvent(List<NgoExtEvent> extEventList)
```
**SetSpecialMidnightExtEvent(List\<NgoExtEvent\> extEventList)**
```cs
public static void SetSpecialDayExtEvent(List<NgoExtEvent> extEventList)
```

**Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|List\<NgoExtEvent\>| extEventList | The list of custom special day events to load. |





***

