
# NgoExtEvent

```cs
public abstract class NgoExtEvent : NgoEvent
```

**Public Properties, Methods, etc.**

|Modifier |Type       | Name        | Description |
|-----------|-----------| ----------- | ----------- |
|virtual | string | Id | The name of the custom event. |
|abstract | bool | SetCondition() | A function that sets the condition of the event, runs if returns true. |


When creating custom events, this is the class you'd mostly use (to make other subclasses that inherits from this one). `NgoExtEvent` inherits from `NgoEvent`, so it has access to all of its methods like `startEvent`, which is where your custom event will be written.

The `Id` string is optional; however it is required for the `Id` to not be null if your event is for a Random Day Event.

`SetCondition` is useful if you want your event to only happen if your condition returns true. Some methods however don't read from `SetCondition`, so keep that in mind (well... actually it's only one method, but still).

# Event Extender

This manager focuses on custom events created using classes that inherit from NgoExtEvent. 

## StartCustomEvent()

**StartCustomEvent\<T\>()**

```cs
public static void StartCustomEvent<T>()
```


 | Name     | Description |
| ----------- | ----------- |
| T (NgoEvent)     | The event to start. |

This method automatically starts a custom event. (well... technically any event can run since the argument accepts a regular NgoEvent type.) NgoExtEvents you have can also be used here since that class inherits from NgoEvent, so `SetConditions` aren't read when using this method.

### More Overloads

**StartCustomEvent(NgoEvent ngoEvent)**

```cs
public static void StartCustomEvent(NgoEvent ngoEvent)
```

**Type Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|NgoEvent| replacement | The event to start. |

## HijackOriginalEvent()

**HijackOriginalEvent\<T, ExT\>()**

```cs
public static void HijackOriginalEvent<T, ExT>()

```
**Type Parameters**
    
| Name     | Description |
| ----------- | ----------- |
| T (NgoEvent)     | The event to replace. |
| ExT (NgoExtEvent)  | The event that will be loaded instead. |


Probably one of the more powerful methods in this class. The method allows you to replace a queued original event from the game with your own. It's especially useful if you want to do things like creating alternate versions of endings, or even replace an ending with your own.

### Example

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

### More Overloads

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


***

**HijackOriginalEvent(NgoEvent original, NgoExtEvent replacement)**
```cs
public static void HijackOriginalEvent(NgoEvent original, NgoExtEvent replacement)
```

**Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|NgoEvent  | original | The event to replace. |
|NgoExtEvent| replacement | The event that will be loaded instead. |


***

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


***


**HijackOriginalEvent(NgoEvent original, List\<NgoExtEvent\> replacements)**
```cs
public static void HijackOriginalEvent(NgoEvent original, List<NgoExtEvent> replacements)
```
**Parameters**

|Type       | Name        | Description |
|-----------| ----------- | ----------- |
|NgoEvent| original | The event to replace. |
|List\<NgoExtEvent\>| replacements | The events that will be loaded instead. |

## SetRandomDayExtEvent()

**SetRandomDayExtEvents(List<NgoExtEvent> extEventList)**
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


## SetSpecial(Time)ExtEvent()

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

This method adds custom special events to the game. When these events happen depends on what version of the method you use, and your `SetCondition`. Other fixed/milestone events take priority over yours, so this method is more for events with very unique conditions. If you want to replace a specific event, use `HijackOriginalEvent` instead.

# Ending Extender

This manager focuses on custom endings.



***

